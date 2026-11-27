<h1 align="center">你好，我是 唐瑶 👋</h1>

<p align="center">
  软件工程技术专业 · 聚焦大语言模型应用与智能体（Agent）开发
</p>

<p align="center">
  <a href="https://github.com/caikone/projects"><img src="https://img.shields.io/badge/主项目-projects-blue?logo=github" alt="主项目"/></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-green?logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/LLM-Agent-orange" alt="LLM Agent"/>
</p>

---

## 🛡️ 代表作：反诈助手 TAgent

把大语言模型变成「先判级、再给动作」的反诈智能体 —— 2026《大语言模型技术与应用》结课项目。

| | |
|---|---|
| 🧠 **风险定级** | 18 条风险信号 + 3 条一票否决，0–100 分输出红橙黄蓝四级 |
| 🏗️ **架构** | core 内核（10997 行 / 77 文件）与界面完全分离，TUI / Web 双壳 |
| 🔌 **协议** | 原生 MCP 客户端（stdio + HTTP 双传输）、Agent Skills 渐进加载 |
| ✅ **质量** | 405 条回归测试全绿，10 条评测用例覆盖各级风险 |
| ⚡ **实测** | 冒充公检法话术 13.9 秒定级红色极高危 |

📎 项目仓库：**[caikone/projects](https://github.com/caikone/projects)**

| Web 工作台 | 风险判定 |
|:---:|:---:|
| ![Web 工作台](https://raw.githubusercontent.com/caikone/projects/main/Agent/TAgent/docs/screenshots/anti-fraud-empty.png) | ![风险判定](https://raw.githubusercontent.com/caikone/projects/main/Agent/TAgent/docs/screenshots/anti-fraud-alert-card.png) |
| *反诈助手 Web 界面* | *18 信号定级 + 证据标签* |

## 🧰 技术栈

`Python` · `TypeScript / React` · `LLM Function Calling` · `MCP (Model Context Protocol)` · `Agent Skills` · `Textual TUI` · `FastAPI / Starlette` · `pytest`

## 📫 联系我

- 项目仓库：https://github.com/caikone/projects
