# Public AI Agent Skills

个人维护的通用公开 AI Agent Skills 仓库，主要服务于作者日常开发工作流，同时也经过整理与脱敏，方便公开分享与跨平台复用。仓库内所有 skill 均自包含，不依赖未公开的私有配置或外部内部仓库。

维护决策见 [`DECISIONS.md`](DECISIONS.md)，编写与设计规范见 [`docs/skill-design-guide.md`](docs/skill-design-guide.md)。

## 安装与使用

本仓库采用扁平目录结构，每个顶层 skill 目录均可独立使用。将需要的 skill 目录复制到你所使用的 AI 编程工具的技能路径即可（例如 `~/.config/opencode/skills/`、`.agents/skills/` 或项目级 skills 目录），重启或刷新会话后即可按需加载。

## 技能索引

### 分析与审查

| 技能 | 说明 |
|---|---|
| [lzy-review-work](lzy-review-work/) | 按改动风险动态选择最少充分审查维度，低成本优先、复用已有验证证据（保留 `lzy-` 前缀以避免与其他工具内置的 `review-work` 冲突） |
| [multi-agent-discussion](multi-agent-discussion/) | 正反方直接辩论、共同拟稿，每次共识后换新代理独立复核。主会话只组织和传递原文，结束后单列自己的建议 |
| [audit-loop](audit-loop/) | 逐项核实发现，按需另派代理核证。修复并验证后由原审查者复审，用户可选独立新会话复核 |

### 规划与交付

| 技能 | 说明 |
|---|---|
| [external-executor-plan](external-executor-plan/) | 将讨论与核查事实整理为脱离当前聊天上下文、与具体 AI 工具解耦的完整交接实施方案，修订时输出完整替代稿 |
| [multi-session-orchestration](multi-session-orchestration/) | 按业务方向组织独立会话，主会话统筹决策和验收，各业务会话按需派子代理。选读[后端分工、管理端漏改与验收案例](multi-session-orchestration/examples.md) |
| [linearize-commits](linearize-commits/) | 按最终意图重组原子提交，合并迭代修正、拆开独立改动。标题写变化，正文写原因和关键改动。只要求合并时不顺带整理历史 |
| [weekly-report-generator](weekly-report-generator/) | 从 git 历史只读取证生成中文书面周报（默认上周日到今天），按独立交付分条，规避代码注释腔、口语流水账与正文复述标题 |

### 工程规范（显式加载）

个人中后台/管理端前端工程习惯的系统整理。在团队协同或非本人主导的项目中，仅在明确要求时应用。

| 技能 | 说明 |
|---|---|
| [dev-standards](dev-standards/) | 框架中立的前端中后台工程规范，涵盖目录组织、请求与错误处理、界面优先呈现与布局稳定、表格/表单/通信约定及项目落地指南 |
| [vue-standards](vue-standards/) | 自包含的 Vue 3 + Element Plus + Pinia 中后台工程规范（目录、请求错误、表格表单弹窗图表封装、工程化配置），无需先加载 `dev-standards` |

## 技能间关系

- `multi-agent-discussion` 用于讨论方案和厘清分歧。完整流程需要多代理、代理间通信和独立的新会话。
- 「多会话协作」「安排业务会话，你负责统筹」使用 `multi-session-orchestration`。单说「swarm it」只在当前会话内组织子代理。两者可以组合，由各业务会话自行调度子代理。
- 需要专门辩论方案时可用 `multi-agent-discussion`，只需审查现有改动时用 `lzy-review-work`。
- `lzy-review-work` 按风险决定单轮审查的范围和深度。`audit-loop` 负责跟进修复与复审，允许保留非阻断建议。
- `dev-standards` 与 `vue-standards` 相互独立：`vue-standards` 完全自包含，不依赖先加载 `dev-standards`。
