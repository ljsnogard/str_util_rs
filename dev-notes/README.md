# dev-notes

## 问题跟踪与设计讨论（issue-first，2026-12-16 起）

本项目管理约定与工作区 `old-cantare/AGENTS.md` §0/§11 一致：

- **所有新问题、缺口、待决设计细节**：先在 [GitHub Issues](https://github.com/ljsnogard/str_util_rs/issues)
  开 issue，并在 issue 内讨论、定稿；issue 是问题与设计决策的唯一事实来源。
- **dev-notes 只做三件事**：① 本文件维护的 issue 索引；② 本地想法/草稿讨论；
  ③ issue 定稿后的稳定结论摘要（标注 `定稿于 #N`）。
- **不得在本目录内定稿设计决策**；与 issue 或最新代码冲突时，以两者为准。
- 交接提示词只列「必读 dev-note + 必须跟进/关闭的 issue」，不内联易过时的方案细节。

### issue 索引

（新增 issue 时在此登记；关闭的保留编号并标注状态）

- [#1 matchit_route 是否接入 nouri：带 authority 的 request target 路由问题](https://github.com/ljsnogard/str_util_rs/issues/1)：
  已定稿（2026-12-16，用户确认按推荐方案；定稿于 #1；待文档收尾）。`matchit_route`
  保持纯 path router：不依赖 `nouri`、不改变 `at(&str)` 语义、不解析 RFC 3986
  request target，也不新增 target 入口。路由 pattern 不交给 `nouri`；`nouri` 只用于下游
  request-target 层的语法解析，不做规范化。canonical path 与 authority 语义由协议/请求入口
  定义并共享，协议选择见 [mptp_rpc#5](https://github.com/ljsnogard/mptp_rpc/issues/5)。
