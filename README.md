# AI × 工程 · 项目集

> 一位**一级注册结构工程师**用大模型(Claude Code / 智谱 GLM)"vibe coding"方式自研的工程数字化系统集合。
>
> 📌 本仓库为**能力展示(showcase)**:**源码私有,不公开**。理由:部分项目含企业规范条文、真实工程图纸、在职职务成果,涉及保密与 IP。这里只靠 README + 架构图 + 截图位 说明**做什么、怎么做、用什么技术**,证明工程化能力。

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vue3](https://img.shields.io/badge/Vue_3-42B883?logo=vuedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Node](https://img.shields.io/badge/Node-Express-339933?logo=nodedotjs&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Agent%20ReAct-818CF8?logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-向量检索-38BDF8)

---

## 👤 是谁的

**赵霄** · 浙江大学结构工程硕士 · **一级注册结构工程师** · 高级工程师 · 18 年大型基建结构设计 + 2 年 AI 全栈自研。

- 🌐 在线数字简历:<https://zhaoxiao5174-beep.github.io/resume/>
- 📧 154089438@qq.com · 📱 13588390028 · 📍 杭州
- 🎯 求职方向:**数据中心 / 智算中心(AIDC)基建工程师**(AI 大模型公司)

这些项目都源于同一个动机:**用 AI 把传统工程里最耗人天的环节自动化**——从图纸审查、规范检索到生产管理。

---

## 📂 项目总览

| # | 项目 | 一句话 | 主要技术 | 状态 |
|---|------|--------|----------|------|
| 1 | [施工图(结构)智能审查](#1-施工图结构智能审查) | 把图审 SOP 编码为多智能体流程,自动出具结构审查报告 | Python · Claude/GLM · L1/L2/L3 规则引擎 · DXF | 内部试用 |
| 2 | [企业规范知识库(RAG)](#2-企业规范知识库rag) | 规范条文自然语言问答与相似案例检索 | Python · 向量库 · 大模型 API · Web | 内部试用 |
| 3 | [部门设计/生产管理平台](#3-部门设计生产管理平台) | 项目—校审—成果—产值全流程数字化 | Node+Express+Prisma+TS · Vue3 · SQLite | 内部试用 |
| 4 | [AI 辅助学术研究与论文生成平台](#4-ai-辅助学术研究与论文生成平台已上线) | 全栈一人开发,9 阶段流水线 + 反幻觉门禁,已部署上线 | Vue3+TS · FastAPI · 智谱 GLM 流式+工具调用 | ✅ 已上线 |

> 状态如实标注:**内部试用** = 在部门/团队内试用验证;**已上线** = 已部署到生产环境运行。

---

## 1. 施工图(结构)智能审查

**做什么**:对建筑结构施工图做自动审查,核验**强制性条文 / 一般性条文 / 专项要点**的合规性,在图纸上**自动批注**并**出具结构审查报告**。

**为什么难**:图审是高度专业、规则密集、又大量重复的工作;纯 LLM 会"编规范条文",纯规则引擎又看不懂图纸语义。本系统把两者结合。

### 架构

```mermaid
flowchart LR
    D[施工图 DXF] --> P[图纸解析 / 构件识别]
    P --> L1[L1 规则引擎<br/>强条 · 确定性]
    P --> L2[L2 规则引擎<br/>一般条 · 半确定性]
    P --> L3[L3 规则引擎<br/>专项 · LLM 语义判读]
    L1 & L2 & L3 --> M[问题汇总 + DXF 批注]
    M --> R[结构审查报告 .md]
    L3 -.调用.-> LLM[(大模型<br/>Claude/GLM)]
    style L1 fill:#fee,stroke:#c00
    style L2 fill:#fef3c7,stroke:#b45309
    style L3 fill:#dcfce7,stroke:#166534
```

### 工程亮点

- **三级规则引擎分层**(YAML 定义):强条走确定性校验(零误判)、一般条走半确定性、专项要点交给 LLM 做语义判读——**确定性规则为权威 pass/fail,LLM 只加解释,不改结论**。
- **DXF 解析与自动批注**:直接在原图纸上标注问题位置,不依赖人工二次标注。
- **审查流程 SOP 编码为 9 阶段 Claude Code skill**,可被 Agent 调用执行。
- 对**真实工程**出具过结构审查报告(项目名脱敏)。

<!-- 📷 截图位:解开下面注释,放入 screenshots/review-*.png
<p>
<img src="screenshots/review-report.png" width="560" alt="审查报告示例"/>
</p>
-->

**技术栈**:`Python` · `ezdxf`(DXF 解析) · `YAML`(规则) · `Claude Code` skill · 智谱 `GLM` · 多智能体调度

---

## 2. 企业规范知识库(RAG)

**做什么**:把结构规范、标准图集、技术规程、项目案例等企业知识资产,做成**支持自然语言问答**的智能知识库——规范条文秒级检索、相似案例推荐。

### 架构

```mermaid
flowchart LR
    S[规范/图集/案例] --> STR[结构化录入 + 分块]
    STR --> E[向量化 Embedding]
    E --> V[(向量数据库)]
    Q[设计师自然语言提问] --> RET[向量检索 + 关键词召回]
    V --> RET
    RET --> CTX[Top-K 上下文]
    CTX --> LLM[(大模型)]
    LLM --> A[带条文出处的回答]
    style V fill:#e0f2fe,stroke:#0369a1
```

### 工程亮点

- **检索增强(RAG)**:回答必带规范条文出处与定位,避免 LLM 编造条文。
- 结构化规范录入 + 分类检索 + 向量召回的混合方案。
- Web 前端,设计师浏览器即用。

**技术栈**:`Python` · 向量库 · 大模型 Embedding/API · Web 前端

---

## 3. 部门设计/生产管理平台

**做什么**:面向设计部门的**生产全流程**管理——项目立项、进度跟踪、人员调度、**图纸校审流程**、产值统计,替代原有手工/表格管理。

### 体量

- 后端**数万行**:`project.ts` 约 **32,000 行**、`achievement.ts` 约 7,500 行、`review.ts` 约 4,600 行——这是一个真实的、深耦合业务的生产系统,不是 demo。

### 架构

```mermaid
flowchart TD
    FE[Vue3 前端] --> API[Express REST API]
    API --> ORM[Prisma ORM]
    ORM --> DB[(SQLite)]
    subgraph 业务模块
      P[项目] --> R[校审流程状态机]
      R --> A[成果/产值]
      A --> D[仪表盘]
    end
    API --> 业务模块
    CI[GitHub Actions CI/CD] -.构建/测试.-> API
    style DB fill:#e0f2fe,stroke:#0369a1
    style R fill:#fef3c7,stroke:#b45309
```

### 工程亮点

- **校审流程状态机**:把设计—校对—审核—审定多级流程显式建模,权限与并发可控。
- **CI/CD**:GitHub Actions 自动构建测试;含 SQLite 基准测试与技术验证报告。
- 多角色权限、数据可追溯。

**技术栈**:`Node.js` · `Express` · `Prisma` · `TypeScript` · `Vue3` · `SQLite` · `GitHub Actions`

---

## 4. AI 辅助学术研究与论文生成平台(已上线)

**做什么**:全栈一人开发的"AI 辅助学术研究/论文生成"平台,覆盖文献检索、规划、写作、**多视角同行评审**、反幻觉质量门禁、终稿化全链路。**已部署到生产环境运行**(鉴权 + 多用户隔离)。

### 体量

- 前端 **~16,000 行**(Vue3 + TS,18 个功能模块)
- 后端 **~4,000 行**(FastAPI + Python)

### 架构

```mermaid
flowchart TD
    U[用户/浏览器] -->|Cookie 会话| BFF[BFF · FastAPI]
    BFF --> AGENT[Agent 工具循环 ReAct]
    AGENT -->|工具调用| TOOLS[检索 / 核验 / 计算 / 导出]
    AGENT -->|流式 SSE| LLM[(智谱 GLM-5.2<br/>Anthropic 兼容端点)]
    BFF --> WS[(workspace<br/>按用户隔离)]
    BFF --> GATE{反幻觉质量门禁<br/>引用一致性 / 占位 / 过度声明}
    GATE -->|不通过| BLOCK[阻断导出 / 阻断推进]
    style GATE fill:#fee2e2,stroke:#b91c1c
    style LLM fill:#dcfce7,stroke:#166534
```

### 工程亮点

- **接智谱 GLM-5.2(Anthropic 兼容端点)**:手写 httpx 流式 SSE 解析,**原生工具调用(tool_use)**,无 SDK 依赖;网络重试 + 指数退避 + max_tokens 自动续写。
- **9 阶段研究流水线**:材料收纳 → 文献调研 → 规划 → 写作 → **完整性门禁①** → 同行评审 → 修订 → **完整性门禁②** → 终稿化。
- **反幻觉质量门禁(核心)**:把"绝不编造文献、占位必填、引用一致"从**提示词规则升级为代码强制**——引用一致性 + reference 存在性打 Semantic Scholar API 核验,占位/过度声明/孤儿引用任一未过即**阻断导出**。
- **HITL 人机协同**:Agent 可 `request_confirmation` 暂停等用户确认(30min 超时保护),SSE keepalive 防 nginx 掐断。
- **多视角智能评审**:EIC + 3 审稿人 + 魔鬼代言人,魔鬼代言人的"让步"用**代码阈值裁决**(score ≥ 4/5 才让步),不是 prompt 里写写而已。
- **部署与安全**:htpasswd(bcrypt)+ 签名 Cookie 会话 + 按用户路径囚禁 + 结构化访问日志 + admin 跨用户管理。

**技术栈**:`Vue3` · `TypeScript` · `Pinia` · `FastAPI` · `Python` · `智谱 GLM-5.2` · `SSE` · `Semantic Scholar API` · `htpasswd`

---

## 🧩 跨项目的通用工程能力

这些能力在每个项目里反复出现,是真正的"AI 工程化"积累:

| 能力 | 说明 |
|------|------|
| **Agent ReAct 工具循环** | `stop_reason=tool_use` → 服务端 dispatch → tool_result 回灌 → 续轮;幂等去重 + 工具超时取消 + 历史记忆落盘 |
| **反幻觉体系** | 确定性检查(引用一致性 / reference 核验)为权威 pass/fail,LLM 只加解释不改结论;占位/过度声明/孤儿引用四维门禁 |
| **HITL 人机协同** | 长任务可暂停等确认,带超时与 keepalive,真异步 |
| **LLM 集成** | 智谱 GLM(Anthropic 兼容端点)流式 + 原生工具调用;Claude Code skill 编写 |
| **全栈 + 部署** | 前端(Vue3/TS) + 后端(Node/FastAPI) + 运维(鉴权/隔离/日志/CI-CD)一人打通 |

---

## 🌉 与"数据中心基建"的桥接

这些 AI 工程能力为什么对一个**数据中心 / 智算中心基建岗**有意义?

- **自动化运维 / 数字孪生**(JD 考核方向):Agent 工具循环 + RAG + 传感器/有限元 → 机房数字孪生、预测性维护 Agent、PUE 优化。
- **智能审查 → 合规审查**:把"施工图审查"的能力迁移到 IDC 设计/施工的合规自动校验(强条、消防、抗震)。
- **生产管理 → 基建项目统筹**:校审状态机 + 多角色权限 + 产值/进度,本质就是大型基建 EPC 的多专业协同。
- **18 年结构 + AI 全栈** = 能 own 物理基建(重载楼面/液冷结构专项/加固),又能用 AI 把它智能化——AI 公司稀缺的复合型。

详见在线简历:<https://zhaoxiao5174-beep.github.io/resume/>

---

## 📁 本仓库结构

```
ai-engineering-projects/
├── README.md            # 本文件(展示主体)
└── screenshots/         # 真实截图放这里(见该目录说明)
```

> 仓库**不含**项目源码。如需在面试中看可运行 demo 或具体实现,可现场演示 / 按需授权访问私有仓。

---

## ⚠️ 免责声明

- 本仓库仅作**能力展示**;所述系统的**源码未公开**,版权归作者及相关权利方所有。
- 项目涉及的规范条文、图纸、业务数据均为脱敏/合成示例,不含任何雇主机密或客户专有信息。
- 在职职务成果的展示已尽量规避 IP 风险;如需深入查看实现,请在面试环节另行沟通。

---

_最后更新:2026-07 · 赵霄_
