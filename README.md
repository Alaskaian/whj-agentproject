# 🦜 基于 LangChain 与 Text-to-SQL 的智能数据分析 Agent

一个基于 **LangChain**、**Streamlit** 与 **DeepSeek** 大模型构建的轻量级自然语言数据库查询与分析助手。无需编写复杂的 SQL 语句，用户只需通过网页聊天窗口用中文提问，Agent 即可自动探查数据库表结构、生成并执行 SQL 查询，最终将结果汇总为清晰易懂的中文分析报告，并支持多轮上下文追问。

---

## 📌 项目背景

在日常数据分析与业务运营中，非技术人员往往不熟悉 SQL 语法或数据库底层表结构，频繁依赖研发/数据人员取数导致沟通与分析周期较长。

本项目结合大语言模型的推理与工具调用能力（Tool Calling），搭建了一套“自然语言 $\rightarrow$ 库表元数据探查 $\rightarrow$ SQL 生成与执行 $\rightarrow$ 结果总结”的端到端智能分析闭环，降低数据查询门槛，提升探索式数据分析效率。

---

## ✨ 核心功能与技术亮点

* **自然语言驱动取数**：支持使用日常中文提问（如“列出销售额最高的前 3 位歌手”、“统计各流派曲目数量”），自动完成多表关联（`JOIN`）与聚合统计。
* **自主工具调用与推理可视化**：基于 `SQLDatabaseToolkit` 与 `create_sql_agent` 构建智能体，集成 `StreamlitCallbackHandler` 在网页端实时折叠展示 Agent 的完整思考链路（查表清单 $\rightarrow$ 解析表结构与外键关系 $\rightarrow$ 执行 SQL 查询）。
* **多轮会话上下文追问**：针对 Streamlit 无状态重运行机制，基于 `st.session_state` 维护会话历史并动态注入上下文槽位，支持跨轮次指代追问（例如先查排名，再追问“把上面第一位歌手卖得最好的前 3 首歌列出来”）。
* **国产大模型适配与解析容错**：采用 `ChatOpenAI` 兼容接口接入 DeepSeek (`deepseek-chat`)，切换 `openai-tools` 工具调用协议并配置 `handle_parsing_errors=True`，有效解决中文输出引发的 ReAct 格式解析异常。
* **只读安全隔离与连接缓存**：内置经典的 **Chinook 数字音乐商店** SQLite 示例数据库（含 11 张业务关联表），默认以只读模式（`mode=ro`）连接以规避数据篡改或提示词注入风险，同时支持在侧边栏一键切换自定义数据库 URI。

---

## 🛠️ 环境配置

### 1. 创建独立 Conda 虚拟环境（推荐 Python 3.10）
为避免 LangChain 生态子包版本冲突，建议创建独立的虚拟环境：

```bash
conda create -n agent_demo python=3.10 -y
conda activate agent_demo
```

### 2. 安装兼容依赖
安装经过验证的兼容版本依赖包：

```bash
pip install streamlit langchain==0.1.20 langchain-community==0.0.38 langchain-openai==0.1.7 langchain-experimental==0.0.58 openai sqlalchemy pandas tabulate
```

*(可选)* 你也可以将上述依赖导出为 `requirements.txt` 方便一键安装：
```bash
pip install -r requirements.txt
```

---

## 🚀 快速运行

### 1. 准备 API Key
前往 [DeepSeek 开放平台](https://platform.deepseek.com/) 注册并申请 API Key。

### 2. 启动 Web 应用
在项目根目录下运行以下命令启动 Streamlit 服务：

```bash
streamlit run streamlit_agent/chat_with_sql_db.py
```

### 3. 开始体验
1. 启动后浏览器会自动打开 `http://localhost:8501`。
2. 在左侧边栏选择数据库模式（默认使用内置 `Chinook.db` 示例库），并填入你的 **DeepSeek API Key**。
3. 在右侧聊天框输入问题即可开始交互，例如：
   * *“这个数据库里有哪些表？各自大概存了什么数据？”*
   * *“销售额最高的前 3 位歌手是谁？各自的总销售额是多少？”*
   * *（紧接着追问）“把上面第一位歌手卖得最好的前 3 首歌列出来。”*

---

## 📂 目录结构

```text
├── streamlit_agent/
│   ├── chat_with_sql_db.py   # 核心主程序（Streamlit 界面 + DeepSeek Agent 逻辑）
│   └── Chinook.db            # 内置 SQLite 示例业务数据库
├── requirements.txt          # Python 依赖版本锁定文件
├── .gitignore                # Git 忽略规则配置
└── README.md                 # 项目说明文档
```

---

## 🙏 致谢

* 本项目基于开源项目 [langchain-ai/streamlit-agent](https://github.com/langchain-ai/streamlit-agent) 中的 `chat_with_sql_db.py` 进行二次开发与工程化适配。
* 感谢 [LangChain](https://github.com/langchain-ai/langchain)、[Streamlit](https://streamlit.io/) 与 [DeepSeek](https://www.deepseek.com/) 提供的强大开源框架与大模型能力支持。
* 示例数据库采用开源标准测试集 [Chinook Database](https://github.com/lerocha/chinook-database)。