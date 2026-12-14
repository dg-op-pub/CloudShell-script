# cloudfront获取用户真实ip建议使用CloudFront-Viewer-Address
- 值形如：
```
198.51.100.23:54321          # IPv4，带源端口
[2001:db8::1]:54321          # IPv6，方括号包起来
```
## 几个要点：

- 默认不发给源站，要在 Behavior 的 Origin request policy 里显式加上。注意它只能加到 origin request policy，不能加到 cache policy（CloudFront-Viewer-Address 和 CloudFront-Viewer-ASN 都属于这一类）。加进 origin request policy 不影响缓存命中率，因为不进 cache key。
- 客户端自己塞同名 header 没有意义，这个值是 CloudFront 生成的；但前提是请求真的经过了 CloudFront。
- 它是"逐请求"的值（端口会变），不要拿它做缓存键或限流键以外的持久标识。
- 如果因为某些原因不能用它，可以在 CloudFront Function 里用 event.viewer.ip 覆写一个自定义头（覆盖式写入，客户端塞的值会被冲掉），效果等价，且不需要 origin request policy。
## 三个容易踩的点
1. `Managed-AllViewer` 也不包含它。 这个名字很有欺骗性——AllViewer 转发的是"viewer 发来的所有 header"，但 CloudFront-* 是 CloudFront 自己生成的，不算 viewer 发的。所以 AWS 在 2022 年单独做了一个 `Managed-AllViewerAndCloudFrontHeaders-2022-06`，那个才是包含全部 CloudFront-* 头的。你要么用这个托管策略，要么自建策略单独勾上 CloudFront-Viewer-Address——推荐后者，因为 AllViewer 会把 Cookie、Authorization 全塞进源站请求，还可能把 Host 一起带过去导致 ALB 路由出错。

2. 加不进 cache policy。 CloudFront-Viewer-Address 和 CloudFront-Viewer-ASN 只允许放在 origin request policy 里，放到 cache policy 会被 API 直接拒绝。这其实是好事：origin request policy 不参与 cache key，所以加上它不会降低缓存命中率——这也是上一轮说"不影响缓存"的依据。
# 所以如下是用于批量修改 Origin request policy,从Managed-AllViewer改成Managed-AllViewerAndCloudFrontHeaders-2022-06的脚本

```bash
cat > /tmp/swap-allviewer-orp.sh <<'EOF'
#!/usr/bin/env bash
# 把 CloudFront 上所有使用 Managed-AllViewer 的 origin request policy
# 替换为 Managed-AllViewerAndCloudFrontHeaders-2022-06
#
#   DRY_RUN=1 bash /tmp/swap-allviewer-orp.sh   # 只预览（默认）
#   DRY_RUN=0 bash /tmp/swap-allviewer-orp.sh   # 实际执行

set -uo pipefail

DRY_RUN="${DRY_RUN:-1}"
SRC_NAME="Managed-AllViewer"
DST_NAME="Managed-AllViewerAndCloudFrontHeaders-2022-06"

command -v jq >/dev/null || { echo "缺少 jq"; exit 1; }

# ---------- 按名字查托管策略 ID（不硬编码，避免 ID 记错） ----------
policy_id_by_name() {
  local want="$1" marker="" out id
  while :; do
    if [ -z "$marker" ]; then
      out=$(aws cloudfront list-origin-request-policies --type managed \
              --no-cli-pager --output json) || return 1
    else
      out=$(aws cloudfront list-origin-request-policies --type managed \
              --marker "$marker" --no-cli-pager --output json) || return 1
    fi
    id=$(echo "$out" | jq -r --arg n "$want" '
      .OriginRequestPolicyList.Items[]?
      | select(.OriginRequestPolicy.OriginRequestPolicyConfig.Name == $n)
      | .OriginRequestPolicy.Id' | awk 'NR==1')
    [ -n "$id" ] && { printf '%s\n' "$id"; return 0; }
    marker=$(echo "$out" | jq -r '.OriginRequestPolicyList.NextMarker // empty')
    [ -z "$marker" ] && return 1
  done
}

# ---------- 列出所有 distribution ID ----------
all_dist_ids() {
  local marker="" out
  while :; do
    if [ -z "$marker" ]; then
      out=$(aws cloudfront list-distributions --no-cli-pager --output json) || return 1
    else
      out=$(aws cloudfront list-distributions --marker "$marker" \
              --no-cli-pager --output json) || return 1
    fi
    echo "$out" | jq -r '.DistributionList.Items[]?.Id'
    marker=$(echo "$out" | jq -r '.DistributionList.NextMarker // empty')
    [ -z "$marker" ] && break
  done
}

SRC_ID=$(policy_id_by_name "$SRC_NAME") || { echo "找不到策略 $SRC_NAME"; exit 1; }
DST_ID=$(policy_id_by_name "$DST_NAME") || { echo "找不到策略 $DST_NAME"; exit 1; }
echo "源策略   $SRC_NAME = $SRC_ID"
echo "目标策略 $DST_NAME = $DST_ID"
echo "模式: $([ "$DRY_RUN" = "0" ] && echo '实际执行' || echo 'DRY-RUN 预览')"
echo

RECAP=$(mktemp)
total=0; touched=0; failed=0

for id in $(all_dist_ids); do
  total=$((total+1))
  tmp=$(mktemp); newf=$(mktemp)

  if ! aws cloudfront get-distribution-config --id "$id" \
         --no-cli-pager > "$tmp" 2>/dev/null; then
    echo "[SKIP] $id 读取配置失败（权限或已删除）"
    rm -f "$tmp" "$newf"; continue
  fi

  etag=$(jq -r '.ETag' "$tmp")
  cfg=$(jq '.DistributionConfig' <<<"$(cat "$tmp")")

  # ---------- 备用域名：有 CNAME 用 CNAME，没有就回退到 cloudfront.net 域名 ----------
  aliases=$(jq -r '(.Aliases.Items? // []) | join(", ")' <<<"$cfg")
  cfdm=$(jq -r '.DomainName // "-"' <<<"$cfg")
  comment=$(jq -r '.Comment // ""' <<<"$cfg")
  enabled=$(jq -r 'if .Enabled then "" else " [已禁用]" end' <<<"$cfg")

  if [ -n "$aliases" ]; then
    label="$aliases"
  else
    label="$cfdm (无备用域名)"
  fi

  # ---------- 命中的 behavior：default + 各 cache behavior 的 PathPattern ----------
  hits=$(jq -r --arg src "$SRC_ID" '
    ( [ (if (.DefaultCacheBehavior.OriginRequestPolicyId? // "") == $src
            then "default(*)" else empty end) ]
      + [ (.CacheBehaviors.Items? // [])[]
          | select((.OriginRequestPolicyId? // "") == $src)
          | .PathPattern ] )
    | join(", ")' <<<"$cfg")

  if [ -z "$hits" ]; then
    rm -f "$tmp" "$newf"; continue
  fi

  touched=$((touched+1))
  suffix=""
  [ -n "$comment" ] && suffix="  ← 备注: $comment"

  if [ "$DRY_RUN" != "0" ]; then
    echo "[DRY ] $id$enabled  $label$suffix"
    echo "        behaviors: $hits"
    printf '  %s  %s\n' "$id" "$label" >> "$RECAP"
    rm -f "$tmp" "$newf"; continue
  fi

  # 只替换 OriginRequestPolicyId，其余配置一字不动
  jq --arg src "$SRC_ID" --arg dst "$DST_ID" '
    def swap: if (.OriginRequestPolicyId? // "") == $src
              then .OriginRequestPolicyId = $dst else . end;
    .DefaultCacheBehavior |= swap
    | if (.CacheBehaviors.Items // null) == null
      then . else .CacheBehaviors.Items |= map(swap) end
  ' <<<"$cfg" > "$newf"

  if aws cloudfront update-distribution --id "$id" --if-match "$etag" \
       --distribution-config "file://$newf" --no-cli-pager \
       --query 'Distribution.Id' --output text >/dev/null 2>&1; then
    echo "[OK  ] $id$enabled  $label$suffix"
    echo "        behaviors: $hits"
  else
    echo "[ERR ] $id$enabled  $label$suffix"
    echo "        behaviors: $hits"
    echo "        更新失败：ETag 冲突 / 正在部署中 / 权限不足"
    failed=$((failed+1))
  fi

  rm -f "$tmp" "$newf"
done

echo
echo "扫描 $total 个 distribution，命中 $touched 个，失败 $failed 个。"

if [ "$DRY_RUN" != "0" ] && [ "$touched" -gt 0 ]; then
  echo
  echo "===== 将被修改的 distribution / 备用域名 ====="
  cat "$RECAP"
  echo
  echo "确认无误后执行： DRY_RUN=0 bash /tmp/swap-allviewer-orp.sh"
fi

rm -f "$RECAP"
EOF

DRY_RUN=1 bash /tmp/swap-allviewer-orp.sh

```
