# AutoDroid Node Mobile 维护合同

本分支是 AutoDroid 项目控制的 Android Node 运行时发布线，不代表
`nodejs-mobile/nodejs-mobile` 或 `gmaclennan/nodejs-mobile` 的正式发行版。

## 当前受控基线

- 上游 Node tag：`v24.18.1`
- 上游 tag object：`e83c52d66f229f6119e8de04cc88f65f8b73c215`
- 上游 commit：`9623d9ad85d37d2f0610ec4a82b48182cf2c6061`
- 移动补丁 recipe 来源：`gmaclennan/nodejs-mobile@a01faac8af0250a07f30a5e06e5730feb8de874e`
- 可重建源树：`5cc2f4827de76aff03386b1958550f6be7ccaa9d`
- Node modules ABI：`137`
- 目标：Android `arm64-v8a`、API 24、16 KiB LOAD 对齐
- 工具链：Ubuntu 24.04、Android NDK `27.3.13750724`
- 维护分支：`codex/autodroid-node-v24.18.1-android`
- 发布系列：`v24.18.1-autodroid.N`

AutoDroid 对移动补丁 recipe 的使用是明确、可审计的来源导入；所有正式发布必须从
本仓库、本维护分支的冷构建工作流产生，不能直接消费外部仓库二进制。

## 维护责任

当前维护责任人为 AutoDroid 项目所有者 `@ChamHerry`，负责：

1. 审核 recipe、补丁、构建和发布权限的变更；
2. 每 30 天检查 Node、V8、OpenSSL、libuv 和移动补丁栈的上游变化；
3. Node 高危安全公告发布后 72 小时内完成影响评估；
4. 在安全基线落后、维护责任缺失或验证失败时撤销 runtime approval；
5. 保存冷构建、MuMu 装载、摘要、SBOM、provenance 和签名验证证据；
6. 维护责任变更时先更新本文，再变更发布权限；不得出现无人负责的受支持版本。

## 发布合同

唯一发布入口是 `.github/workflows/autodroid-release.yml`。工作流必须：

- 固定全部第三方 Action 到完整 commit SHA；
- 校验官方 Node tag object、commit、recipe 来源和重建树哈希；
- 不读取或写入任何共享编译缓存；
- 校验 NDK 精确 revision、Node 版本、modules ABI、AArch64 ELF、SONAME 和
  16 KiB LOAD 对齐；
- 生成确定性 ZIP、`SHA256SUMS`、SPDX SBOM、GitHub build provenance 和
  Sigstore keyless bundle；
- 在创建 GitHub Release 前立即验证签名；
- 发布失败时禁止手工上传同名替代二进制。
- 首次产物必须是 prerelease；只有消费方摘要/签名/provenance 校验和 AutoDroid
  MuMu 集成验收全部通过后才能提升为正式 release。

`.github/workflows/autodroid-verify.yml` 是维护分支的必需状态门。分支保护必须禁止
force-push、禁止删除、要求线性历史，并要求 `Verify controlled recipe` 成功。

消费方必须同时验证 SHA-256、Sigstore identity 和 GitHub provenance：

```bash
sha256sum -c SHA256SUMS
cosign verify-blob \
  --bundle nodejs-mobile-v24.18.1-autodroid.1-android-arm64.zip.sigstore.json \
  --certificate-identity-regexp '^https://github.com/ChamHerry/nodejs-mobile/.github/workflows/autodroid-release\.yml@refs/heads/codex/autodroid-node-v24\.18\.1-android$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  nodejs-mobile-v24.18.1-autodroid.1-android-arm64.zip
gh attestation verify \
  nodejs-mobile-v24.18.1-autodroid.1-android-arm64.zip \
  --repo ChamHerry/nodejs-mobile
```

## 退役条件

Node 24 离开上游支持窗口、维护责任缺失、签名或 provenance 无法验证、完整补丁
重建失败、MuMu 回归失败时，AutoDroid 必须 fail closed 并关闭三个
`projectDependencies` 功能门禁。任何例外都必须有新的受控版本和完整验证证据。
