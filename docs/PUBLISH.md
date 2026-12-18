# 上架 / 分享：索引与自动发布

> **当前状态（2026-12-18）：** npm 账号级 2FA 尚未启用，Trusted Publisher 尚未在 npm 侧绑定；`publish.yml` 目前无法完成自动发布。绑定前请继续用本机 granular token 应急发布，不要推送 `v*` tag；等账号完成安全密钥/通行密钥 2FA 后再绑定。

DSH 的「插件市场 → 发现」页读的是**索引 URL**：一份 JSON（市场索引格式 1），
只给出版本从哪儿装（npm 包名，或 git 仓库 + 固定提交），不托管代码。
本仓库的 `publish/index.json` 由 `scripts/build-index.mjs` 生成，**不要手改**。

## 已发布状态（2026-12-18 更新，0.38.1）

| 项目 | 值 |
| --- | --- |
| 公开仓库 | https://github.com/Jiangshuaiye1203/dsh-reminder-notify |
| 索引地址（他人添加这个） | `https://jiangshuaiye1203.github.io/dsh-reminder-notify/publish/index.json` |
| 站点首页 | https://jiangshuaiye1203.github.io/dsh-reminder-notify/ |
| npm 包 | https://www.npmjs.com/package/dsh-reminder-notify |
| 当前版本 | **0.38.1**，装源为 **npm**（`dsh-reminder-notify@0.38.1`） |
| Pages | Deploy from a branch，`main` / `(root)` |
| 自动发布 | `.github/workflows/publish.yml`（待 npm 侧 Trusted Publisher 绑定后启用；当前用本机 token 应急发布，见下文） |

Trusted Publishing 绑定后，发版只推 tag，不在本机执行 `npm publish`：
升 `package.json` 版本 → 提交并推送 `main` → 推送 `vX.Y.Z` tag → GitHub Actions 发布并更新索引。

## 0. 结构

```
index.js  package.json  cordis.patch.yml  host/  assets/  locale/  docs/
.github/workflows/ci.yml       # 语法、逻辑、设置面板测试
.github/workflows/publish.yml  # Trusted Publishing 发布 + 更新索引
scripts/build-index.mjs        # 生成索引
publish/index.json             # 生成的索引（提交进仓库后，Pages 就能访问到它）
```

## 1. 自动发布：npm Trusted Publishing（OIDC）

`publish.yml` 通过 GitHub Actions 的 OIDC 身份向 npm 换取**短时**发布凭据：
仓库里不需要 `NPM_TOKEN`，也不需要把 token 放进 Secrets。

### 1.1 npm 侧一次性绑定

1. 登录 npm，打开 `dsh-reminder-notify` 的 **Settings → Trusted Publisher**；
2. 选择 **GitHub Actions**，填写：

   | 字段 | 值 |
   | --- | --- |
   | Organization or user | `Jiangshuaiye1203` |
   | Repository | `dsh-reminder-notify` |
   | Workflow filename | `publish.yml` |
   | Environment name | 留空（workflow 没使用 GitHub environment） |
   | Allowed actions | 勾选 **Allow npm publish**；不需要 dist-tag 时不勾它 |

3. 保存。npm 要求账号级 2FA；`bypass_2fa` 的 granular token 不能管理 Trusted Publisher。
4. **绑定后 2 天内必须用这个 workflow 完成第一次成功发布**，否则配置过期，只能删除重建。
   因此不要在没有待发版本、或 workflow 还没推到仓库时先绑定。
5. 第一次 OIDC 发布成功后，npm 会展示 provenance 标记；之后可把包的
   **Settings → Publishing access** 改成 **Require two-factor authentication and disallow tokens**，
   并撤销本机 `.npmrc` 中的发布 token、删除旧的 bypass-2FA token。
   改此项同样需要 npm 账号 2FA。改完本地 `npm publish` 会被拒绝，这是预期行为。

> npm 不校验绑定的字段，字段写错时要等到第一次发布才报错；workflow 文件名和大小写必须与
> `.github/workflows/publish.yml` 完全一致。trusted publishing 只用于发布，不用于安装依赖
> （参见 [npm 文档](https://docs.npmjs.com/trusted-publishers/)）。

### 1.2 workflow 做了什么

触发方式：

- 推送匹配 `v*` 的 **tag**（例如 `v0.38.2`）；
- 或 GitHub Actions 页面 **Publish → Run workflow**（手动发布当前 `main` 的版本）。

`publish` 任务：

1. tag 触发时校验 tag 名（去掉 `v`）与 `package.json.version` 一致；
2. 在 Ubuntu 上跑语法检查、逻辑测试、设置面板测试；
3. `npm view dsh-reminder-notify@<version> version`：已发布则跳过 publish，方便重跑；
4. `npm publish --access public --ignore-scripts`。OIDC 发布时 npm 自动生成 provenance，
   不需要 `--provenance` 或 token。

`update-index` 任务（在 publish 成功后）：

1. checkout 默认分支 `main`，并校验 tag 版本与 `main` 的版本一致；
2. 用 `node scripts/build-index.mjs --npm --repo <repo> --time <now> --publish` 重建并提交
   `publish/index.json`；
3. 用 `GITHUB_TOKEN` 把索引提交推回 `main`（需要 `contents: write`），Pages 随后刷新。

`publish` 任务只有 `contents: read` + `id-token: write`；`update-index` 只有 `contents: write`。
两个任务按 `publish-npm` 并发组串行，避免两次发布抢跑。`workflow_dispatch` 也走同一套流程，
所以手动触发时版本必须尚未发布过，否则 publish 会被跳过、只更新索引。

### 1.3 每次发版

1. 改代码、文档和 `package.json` 的 `version`（例如 `0.38.2`），提交并推送 `main`；
   等 `ci.yml` 在 Node 20/22、Ubuntu/Windows 上通过；
2. 确认版本没发布过（npm 版本号不能覆盖）；
3. 创建并推送 tag：

   ```bash
   git tag v0.38.2
   git push origin v0.38.2
   ```

4. 打开 `https://github.com/Jiangshuaiye1203/dsh-reminder-notify/actions` 看 **Publish**；
5. 发布成功后确认：
   - `https://registry.npmjs.org/dsh-reminder-notify/0.38.2` 返回 200；
   - `https://jiangshuaiye1203.github.io/dsh-reminder-notify/publish/index.json` 里出现该版本。

## 2. 生成和托管索引

`scripts/build-index.mjs` 从 `package.json` 取版本，`--npm` 时新版本节点的装源为
`{ "type": "npm" }`，`publishTimestamp` 由 workflow 传入当前 Unix 秒。索引格式 1 中：

```json
{ "version": "0.38.1", "publishTimestamp": 1795011057, "source": { "type": "npm" }, "engines": {} }
```

不使用 workflow 时也可手工重建（**先**确认 npm 已发布当前版本）：

```bash
node scripts/build-index.mjs --npm --repo https://github.com/Jiangshuaiye1203/dsh-reminder-notify --publish
git push
```

Git Pages 设置：仓库 **Settings → Pages → Source** 选 `deploy from a branch`，分支 `main`，目录 `/ (root)`。
索引地址就是 `https://jiangshuaiye1203.github.io/dsh-reminder-notify/publish/index.json`。
不想用 Pages 时，任何**直链 + 无鉴权**的 https 地址都可以托管这份 JSON。

## 3. 对方怎么装

在 DSH 里：插件页 →「插件源 / 添加索引 URL」→ 粘贴上面的索引地址 → 「发现」页会出现
「桌面提醒」→ 安装。等价命令行：

```bash
dsh plugin --profile desktop add dsh-reminder-notify@0.38.1
```

装好后在 DSH 里即可调用 `notify_user`。没有 npm 网络时，也可以从仓库的 git 固定提交源安装
（契约见 `build-index.mjs` 的 `source: { type: 'git', url, commit }`），但国内通常需要代理。

## 4. 旧流程与应急说明

这些文件保留作应急备份，**正常发版不要再使用**：

- `scripts/publish-npm.ps1` / `publish-npm.cmd`：本机 `pnpm login` + `pnpm publish`；
- `scripts/release.ps1`：本机 tests → `pnpm publish` → 等 registry → `build-index --publish`；
- 本机 `.npmrc` 中的 granular token（例如 `dsh-publish4`）只用于过渡；
- `scripts/github-push.ps1` 仍是旧的手工推送工具，其等待/推送逻辑依赖 git。

本地 token 发布还能用于紧急修复，但 npm 正在逐步停用 bypass-2FA token 的账号修改与直接发布；
Trusted Publishing 验证成功后应按 1.1 第 5 步关闭 token 发布。用本地 token 发布过的版本，
重跑 workflow 时 publish 会被跳过（版本已存在），索引仍会被更新。

## 5. 上架前值得知道的三件事

- **只有 Windows 能用**：插件 `os: ["win32"]`，卡片宿主是 PowerShell 5.1 + WinForms（系统自带）。
- **没有 exe，所以不触发 SmartScreen**：仓库里唯一的二进制是两个 wav，宿主
  `host/ReminderHost.ps1` 是可直接审计的文本。代价是每次弹卡片要起一个 PowerShell 进程
  （`Add-Type` 编译约 0.6 s），以及这台机器必须允许 PowerShell 执行本地脚本——脚本用
  `-ExecutionPolicy Bypass` 调起，不改系统策略。
- **音频版权**：两个 wav 是 TTS 合成，自己用没问题；公开分发前确认合成服务的商用条款。
