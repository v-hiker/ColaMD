# Packaging Notes

本地打包操作规矩。打包配置契约（排除 `node_modules`、裁剪 `electronLanguages`、分架构打包、NSIS 命名无空格）写在 `electron-builder.yml` 注释中，并由 `scripts/check-invariants.mjs` 强制检查。

## 本地验证规矩

- 验证功能不必打包：`npm run build` 后用 `npx electron . --user-data-dir=/tmp/cola-test <文件>` 直接跑 `dist` 产物，只有验签名、公证、包体积或安装包时才跑 `electron-builder`。
- 本地只打单架构目录包：`CSC_IDENTITY_AUTO_DISCOVERY=false npx electron-builder --mac --dir --arm64`。跳过签名，本地包不发给用户；universal 与 dmg 压缩只在 CI 发版时做。
- 不要在软链 `node_modules` 的 `git worktree` 里打包：`electron-builder` 会解析失败并丢依赖，必须在真实 `node_modules` 目录下打。
- 引入运行期从 `node_modules` 加载的原生模块（`.node`）时，必须把它从 `electron-builder.yml` 的 `!node_modules/**/*` 中放行。判断方式：检查 `dist/main/index.js` 除了 Node 内置模块和 `electron` 外是否还有 `require('包名')`。
- Electron 42 起 `postinstall` 不下载二进制，本地首次运行用 `npx install-electron` 或直接 `npx electron .` 按需下载。
- 打包前确认没有 `/tmp` 测试实例占着 `release/` 里的 `ColaMD.app`（`pgrep -fl 'user-data-dir=/tmp'`），否则 `electron-builder` 会静默卡在 `packaging` 且 0% CPU；不要杀用户正在用的 `/Applications/ColaMD.app`。
- 干净状态下本地单架构 `--dir` 约 10 多秒，如果长期 0% CPU 卡在 `packaging` 且无残留实例，直接杀掉重跑。

## 自用 Windows 构建和发布

- 日常提交推送到 custom 分支。
- 试装时在 Actions 手动运行 custom-build，从 ColaMD-win64 工件下载 Windows x64 安装包。
- 发版时提高 package.json 和 package-lock.json 的版本，提交后推送与版本号一致的纯数字标签，例如 2.7.13。GitHub 构建并校验 Windows 产物，再将安装包、绿色版和更新清单一起发布到该标签的 Release。
- custom-sync 每天北京时间 01:37 检查官方最新正式版。合并进 custom 后，对尚未发布且高于已有正式版的版本调用 custom-build。构建和产物检查通过后，发布同版本号的 Windows 安装包、绿色版和更新清单。
- 遇到冲突时在 custom 分支手动合并。构建或上传失败后，可重跑 custom-sync。已发布的版本会跳过，自动创建的发布草稿可继续上传。

## 参考

- 发版流程与资产核对清单：`PRINCIPLES.md` 第 9 节
- CI 配置：`.github/workflows/release.yml`
- 打包配置：`electron-builder.yml`
