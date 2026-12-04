# AGENTS.md

本仓库是一个 DSH 插件。开工前先读仓库的 `README.md`；通用流程与检查项看中心仓的 [PROCESS.md](https://github.com/TLEWA/dsh-plugin-ci/blob/v1/PROCESS.md) 与 [docs/gates.md](https://github.com/TLEWA/dsh-plugin-ci/blob/v1/docs/gates.md)。本文件只强调本类仓库最容易出错的点。

## 插件的硬性约束

- `package.json` 必须有顶层 `engines.dsh`；写在 `dsh.engines.dsh` 会被忽略。
- `dsh.manifestVersion` 必须是 1，`dsh.bundle.patch` 必须指向真实存在的 `cordis.patch.yml`。
- `cordis.patch.yml` 里 `insert[].name` 必须等于包名；`id` 是用户可见的短名，不要随意改。
- `dsh.client.inject` 只允许 `@deepseek-ai/*`，裸模块名（如 `react`）不会被打包。
- 构建产物（`lib/`）要提交；改源码必须重新构建并一起提交，否则 `artifacts.fresh` 会红。
- `package.json` 的 `scripts.prepublishOnly` 必须调用 `dsh-ci-gate --prepublish`；它拦截本机 `npm publish`，不要删除或绕过。

## 本仓库专属

TypeScript 双半：`src/index.ts` 是宿主，`src/client/**` 是客户端；`lib/` 是构建产物，必须提交。

- 不要手改 `lib/*.js` / `lib/*.js.map`；改源码后跑 `npm run build`，把 js 与 map 一起提交。
- 客户端 bundle 必须是 `window.__ModuleLoader__` 信封的 CJS + sourcemap；平台模块
  （react / react-dom / cordis / zod / @tanstack/react-virtual / @deepseek-ai/dsh-client-*）
  保持 external，不要打进 bundle。
- `npm run typecheck` 是 strict + noEmit，PR 前必须过。`npm test` 只显式跑
  `test/answer.test.mjs`、`test/package.test.mjs`；新增测试要同步加到 `scripts.test`。
- 客户端挂在 `conversation.composer` priority -10；识别失败必须返回 null，让官方问题卡接管，
  不能抛错或吞掉卡片。
- 旁问是只读的：执行期 guard 拒绝一切工具，不写回父会话；fork seed 只含父会话最后一个已完成回合。
- `lib/client.js.map` 的 `sourcesContent` 必须是 LF；构建会把 CRLF 归一，重新构建后确认 map 变化合理。
- 已知限制要保留在 README/AGENTS：只接管通用选择题、旁问固定当前模型、回答非流式、
  无右键设备不可用补充框。

## 每次改动

1. 从最新 main 开 `feat/` 或 `fix/` 分支。
2. 改代码、测试、双语文档与 CHANGELOG（同一个 PR）。
3. 本地跑 gate，全绿再 push；不要复制 gate 脚本，CI 会通过 `.ci` 运行中心仓的版本。
4. 开 PR 并按模板勾选；必须由维护者对当前提交作真实审阅、批准；`ci / ci-ok` 与 `pr-guard / guard` 均通过且所需标签齐全后，默认由维护者合并。
   改 CI、AGENTS 或 PR 模板必须加 `ci-change`；`human-approved` 仍须体现维护者的真实批准。
   只有本仓在 `main` 生效的规则与当前采用的中心 `@v1` [流程](https://github.com/TLEWA/dsh-plugin-ci/blob/v1/PROCESS.md) 均允许，维护者才可就指定 PR、完整 head SHA 和具体操作分别授权代理代加指定标签或合并；代理不代作审阅或批准，不绕过任何检查。迁移本条规则的 PR 依提交前已生效的规则处理，仍由维护者亲自加所需标签并合并。

```bash
npx --yes --package=github:TLEWA/dsh-plugin-ci#v1 dsh-ci-gate
npm run build
npm run check
npm run typecheck
npm test
```

## 发布

默认由维护者打版本 tag 触发 `release.yml`。只有当前生效的中心流程与本仓规则均允许、且维护者在合并后另行明确授权指定仓库、版本、tag 和完整 `main` SHA 时，才可委托代理创建该 tag。模型不得执行 `npm publish`、不得改版本号（除非在 `release/` 分支上且被明确要求）。

<!-- dsh-review-policy:v1:start -->
## Code Review Rules

- 用中文报告可证明的严重缺陷，写清触发条件、实际影响和最小相关代码位置；避免风格建议及重复 CI 已完成的机械检查。未返回审阅结果不表示通过。
- 检查宿主兼容性与用户数据边界：插件不得意外改变非目标请求、消息、配置或持久化数据；判断影响时遵守本仓明确记录的兼容例外。
- 检查异常、取消、卸载与重复初始化路径：钩子、监听器和共享状态应正确清理；失败回退不得造成重复执行、数据丢失或泄漏敏感信息。
- 审阅只发表意见。不得自动修复、添加人工批准标签、合并、改版本或发布；保留现有 CI 与人工批准流程。
<!-- dsh-review-policy:v1:end -->

### 本仓审阅重点

- 旁问必须只读，不写回父会话且禁止工具执行；识别失败应交回官方卡片，保持平台模块 external 与生成产物一致。
