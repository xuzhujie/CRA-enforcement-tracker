# 发布签核单

状态：技术门已通过；本地 `main` 已同步到 `origin/main`。Safety Gate 刷新 workflow、PR 检查和合并后的 `main` CI 均已成功验收；[刷新 PR #1](https://github.com/xuzhujie/CRA-enforcement-tracker/pull/1) 与[刷新 PR #2](https://github.com/xuzhujie/CRA-enforcement-tracker/pull/2) 均已通过检查并以 squash 方式合并，最新合并提交为 `7527bc4`（2026-11-29）。责任人和业务 / 法务签核待补。

## 技术门

- [x] 官方 Safety Gate 快照可离线构建
- [x] 快照更新失败时保留上一份已验证快照
- [x] CRA 与 Safety Gate 独立建模
- [x] `npm run data:check`
- [x] `npm test`
- [x] `npm run lint`
- [x] `npm run build`
- [x] Native 三模式、详情来源和键盘行选择已复核
- [x] 本地 Git `main` 基线已提交
- [x] GitHub Actions workflow 已进入目标仓库
- [x] GitHub 默认技术审阅已配置为 `@xuzhujie`
- [x] 本地 `build:live` 已抓取 4 份官方周报，120 条警报通过校验且快照未产生漂移
- [x] GitHub CI push run 已完成，`verify` job 与 `npm run release:check` 均成功
- [x] `Refresh Safety Gate snapshot` 已手动运行并确认 artifact / [刷新 PR #1](https://github.com/xuzhujie/CRA-enforcement-tracker/pull/1)
- [x] 刷新 PR 上的 CI workflow 已批准并成功完成
- [x] 刷新 PR #1 已在检查通过、无冲突后以 squash 方式合并；合并后的 `main` CI 也已成功完成
- [x] 刷新 PR #2 已在快照仅改动、检查通过、无冲突后以 squash 方式合并；合并后的 `main` CI #14 已成功完成
- [x] 自动刷新 workflow 已升级到 Node 24 运行时 Actions，手动 run #6 成功且无弃用警告

## 业务签核

| 签核项 | 负责人 | 状态 | 日期 |
| --- | --- | --- | --- |
| Safety Gate 数据质量 | 待指定 | 待签 | — |
| 产品安全分类 | 待指定 | 待签 | — |
| CRA 产品级证据 | 待指定 | 待签；当前无记录 | — |
| CRA / 法务合规边界 | 待指定 | 待签 | — |
| 外部发布范围 | 待指定 | 待签 | — |

## 发布决定

在责任人和业务 / 法务签核补齐前，只允许作为内部研究看板使用。签核完成后，发布负责人应在刷新 PR 中附上 `npm run release:check` 输出，并保留上一份快照的回滚路径。
