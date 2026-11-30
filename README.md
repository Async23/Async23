后端与 AI Agent 工程实践者。关注多 Agent 编排与运行态恢复、MCP / CLI 工具链，以及软件工程与系统边界写作。

主站文章：[async23.com](https://async23.com/)

### 代表项目

- **[aipane](https://github.com/Async23/aipane)** — 面向 7 个 AI CLI 的终端编排与工作台，包含基于证据的活动态判定、带摘要校验的不可变重启恢复契约、只读发布回滚机制，以及零索引跨工具会话检索与 Agent Skills 套件。
- **[read-my-chatgpt](https://github.com/Async23/read-my-chatgpt)** — 将 ChatGPT Web 历史封装为本地只读 MCP 的桥接工具（已发布 npm）：轻量 stdio 连接器按需拉起共享 daemon，支持空闲自动退出、二进制 SHA-256 校验与多客户端自动接入。
- **[codex-changes](https://github.com/Async23/codex-changes)** — Go 编写的终端 TUI，在无 Git 目录下按项目/会话/文件时间线回溯 Codex 编辑历史与词级 diff，支持 `--demo` 无依赖预览。
- **[mermaid-ai-links](https://github.com/Async23/mermaid-ai-links)** — CLI / HTTP / MCP 三入口共享单一核心逻辑的本机工具，通过单目标 Chrome CDP 通道完成 Markdown 图块同步与瞬时故障重试（含 C4 架构文档）。

### 精选工程写作

- [高成本异步解析流水线为什么不能绑死在页面容器上](https://async23.com/articles/orthogonal-dimensions-of-domain-modeling/) — 实体拆解、最小决定集、内容寻址与重试终态
- [防重的两个阶段：在途去重与结果复用](https://async23.com/articles/duplicate-work-time-windows/) — 单库原位幂等、跨边界两阶段状态机与租约对账
- [一次三窗格排障复盘：多 Agent 交叉核验的深度权衡与静动互补](https://async23.com/articles/orthogonal-dimensions-of-multi-agent-verification/) — 静态走查、动态探测与防同构共模失效
- [别让同一个会话替自己辩护：长上下文“共谋过拟合”与对抗提示词的探索性对照](https://async23.com/articles/sycophantic-overfitting-and-adversarial-prompting/) — 跨两大模型生态的 12 次零前情盲测对照

---

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/stats-dark.svg"
  />
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/stats-light.svg"
  />
  <img
    alt="Async23 active languages and recent releases"
    src="https://raw.githubusercontent.com/Async23/Async23/output/stats-light.svg"
    width="100%"
  />
</picture>

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/snake-dark.svg"
  />
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/snake-light.svg"
  />
  <img
    alt="Async23 contribution grid snake animation"
    src="https://raw.githubusercontent.com/Async23/Async23/output/snake-light.svg"
    width="100%"
  />
</picture>
