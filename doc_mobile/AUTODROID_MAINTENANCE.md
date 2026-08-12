# AutoDroid Node Mobile 维护策略

本分支是 AutoDroid 项目控制的 Node Mobile Android 运行时发布基线，不代表
`nodejs-mobile/nodejs-mobile` 上游正式发行版。

## 当前维护基线

- 上游候选基线：`c61126312acd1ceea22d4ec06aaa43f201719444`
- Node：`22.9.0`
- Node modules ABI：`127`
- 目标：Android `arm64-v8a`、API 24、16 KiB page alignment
- 工具链：Ubuntu 22.04、Android NDK `25.0.8775105`
- 维护分支：`codex/autodroid-node-v22.9.0-android`
- 发布系列：`v22.9.0-autodroid.N`

维护分支只允许修改 `.github/CODEOWNERS`、AutoDroid 专用发布工作流和本文。
Node/V8/libuv 等源码必须与固定候选基线完全一致；需要修改运行时源码时必须建立新的
维护分支、重新评审 patch stack，并提升发布系列。

## 维护责任

当前维护责任人是 AutoDroid 项目所有者 `@ChamHerry`，负责：

1. 审核维护分支与发布工作流变更；
2. 跟踪 Node、V8、OpenSSL、libuv 和 nodejs-mobile 的安全公告；
3. 每 30 天检查上游合并、正式 release 和 Node 支持窗口；
4. 高危运行时漏洞在 72 小时内评估，无法安全修复时撤销 approval 并保持功能门禁关闭；
5. 保留可重复构建、MuMu 装载、摘要、SBOM、provenance 和签名验证证据；
6. 在维护责任转移或终止时更新本文，并在 AutoDroid 方案中将 runtime 重新标记为
   `runtime_not_eligible`，不得静默继续 GA。

## 发布与验证合同

唯一发布入口是 `.github/workflows/autodroid-release.yml`。工作流必须：

- 固定所有第三方 Action 到 commit SHA；
- 校验维护分支相对候选基线只修改批准文件；
- 校验 NDK 精确 revision、Node 版本、modules ABI、AArch64 ELF、SONAME 和 16 KiB LOAD 对齐；
- 生成确定性 ZIP、`SHA256SUMS`、SPDX SBOM、GitHub build provenance 和 Sigstore
  keyless bundle；
- 在创建 GitHub Release 前立即验证 Sigstore bundle；
- 发布失败时不得手工上传同名替代二进制。

消费方必须同时验证 SHA-256 和 Sigstore/GitHub provenance。示例：

```bash
sha256sum -c SHA256SUMS
cosign verify-blob \
  --bundle nodejs-mobile-v22.9.0-autodroid.1-android-arm64.zip.sigstore.json \
  --certificate-identity-regexp '^https://github.com/ChamHerry/nodejs-mobile/.github/workflows/autodroid-release\.yml@refs/heads/codex/autodroid-node-v22\.9\.0-android$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  nodejs-mobile-v22.9.0-autodroid.1-android-arm64.zip
gh attestation verify \
  nodejs-mobile-v22.9.0-autodroid.1-android-arm64.zip \
  --repo ChamHerry/nodejs-mobile
```

## 支持与退役

本发布只服务 AutoDroid 当前 Android arm64 运行时，不承诺 iOS、armv7、x86_64、
native addon 或任意第三方应用兼容性。Node 22 离开上游支持窗口、维护责任缺失、签名或
provenance 无法验证、MuMu 回归失败时，AutoDroid 必须 fail closed 并关闭三个
`projectDependencies` 功能门禁。

