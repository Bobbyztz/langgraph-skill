# langgraph-skill

面向 AI 助手优化的技能库，用于搭建基于 [LangGraph](https://github.com/langchain-ai/langgraph)（`>=1.0`）的 Agent。

结构化参考文档，覆盖 LangGraph 从安装到生产部署的完整内容，为 AI 编码助手（Claude Code、Cursor、GitHub Copilot）和人类开发者共同设计。

> **姊妹项目：** [deepagents-skill](https://github.com/zhangtianzong/deepagents-skill) — Deep Agents + LangGraph 混合架构的多智能体系统。

## 目录结构

```
langgraph-skill/
├── 00_Get_started/        # 概览、安装、快速入门、思维模型
├── 01_Capabilities/       # 持久化、流式输出、中断、内存、子图
├── 03_Production/         # 应用结构、测试、LangSmith、部署
├── 04_LangGraph_APIs/     # Graph API vs Functional API — 选择与使用
├── ROUTER.md              # 决策树 — 从这里开始
└── LICENSE
```

## 使用方式

**AI 助手：** 将助手指向 `ROUTER.md`，其中包含决策树，可根据任务定位到所需的具体文件。

**人类用户：** 从 `00_Get_started/` 开始浏览，或阅读 `ROUTER.md` 获取完整导航。

## 当前状态

这是 **v0** 版本 — 结构化参考文档，而非参数化的可执行技能。AI 助手需要阅读、理解后自行决定如何行动。这在强模型（Opus、Sonnet）上效果良好，但对指令遵循能力有要求。

### 路线图

- [ ] 添加参数化技能入口（接收意图，输出代码）
- [ ] 跟进 LangGraph 版本更新保持内容同步
- [ ] 添加可运行代码模板（类似 deepagents-skill 的 `templates/`）
- [ ] 社区贡献的模式与示例

欢迎参与贡献 — 见 [参与贡献](#参与贡献)。

## 参与贡献

1. Fork 本仓库
2. 创建分支（`git checkout -b feature/my-skill`）
3. 遵循现有文件命名和结构约定
4. 提交 PR 并清晰描述你添加或修改的内容

## 许可证

[MIT](LICENSE)
