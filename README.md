# PathMate

**面向大学生的课程辅学与智能日程协同 iOS Agent App**  
*Course-Grounded Dynamic Study MindMap & Human-in-the-Loop Schedule Companion*

<p>
  <img src="https://img.shields.io/badge/Platform-iOS%20%C2%B7%20SwiftUI-2563EB?style=flat-square" alt="iOS SwiftUI" />
  <img src="https://img.shields.io/badge/Backend-FastAPI%20%C2%B7%20SQLite-0EA5E9?style=flat-square" alt="FastAPI SQLite" />
  <img src="https://img.shields.io/badge/LLM%20Grounding-vLLM%20%C2%B7%20Pydantic%20v2-5E6AD2?style=flat-square" alt="vLLM Pydantic v2" />
  <img src="https://img.shields.io/badge/Backend%20Tests-9%2F9%20Passing%20(0%20Warnings)-22C55E?style=flat-square" alt="9/9 Passing" />
</p>

PathMate 是一款面向大学生的**协作型（Human-in-the-Loop）AI 学习辅助应用原型**，将学生的长期发展目标（保研 / 考研 / 就业）、真实课程课件资料与现实日程串联为**可执行、可解释、可干预**的每日学习路径。

> **课程归属与双端同步仓库 / Project & Repository Info**  
> - **课程与团队**：浙江大学《信息与交互设计技术》课程项目（团队：**玩机器 Mac**）  
> - **核心成员**：**郑瀚威**（[@Lafivibe](https://github.com/Lafivibe)，**组长** / 产品架构与 SwiftUI + FastAPI 全栈主力） · **谢昀罡**（[@Ce1sius](https://github.com/Ce1sius)，SwiftUI 页面交互与冷色视觉系统打磨） · **张家毓**（课程资料整理、可用性走查与文档校对）  
> - **同步仓库**：组长个人作品集仓 [`Lafivibe/PathMate`](https://github.com/Lafivibe/PathMate) ｜ 课程团队协作原仓 [`Ce1sius/Interaction-design`](https://github.com/Ce1sius/Interaction-design)

---

## 核心交互闭环 / Core Interaction Loop

<p align="center">
  <img src="./docs/figures/01_core_interaction_loop.png" width="100%" alt="PathMate 核心交互闭环：学在浙大课件同步、课程溯源动态图谱、知识点结构化辅学与 HITL 日程冲突协商" /><br />
  <sub>iPhone 17 Pro 实机截图串联：学在浙大课件同步 → 课程溯源动态思维导图 → 知识点结构化辅学 → HITL 日程冲突协商卡</sub>
</p>

---

## 设计动机与五大核心能力 / Capabilities & HITL Design

普通日历只能记录时间，通用聊天机器人容易脱离本课课件泛泛而谈。PathMate 基于**「AI 产品四步框架」**与**「AI 介入八问框架（时机 · 强度 · 透明性 · 用户控制）」**，明确将 AI 定位为**建议级学习协作者**：AI 接手跨源资料搜集、课程结构归纳、冲突诊断与原因解释，学生始终保留关键学习决策与日程改动的最终控制权。

1. **无密码课程资料同步与课程级隔离索引（Course-Scoped Material Sync）**
   - iOS 端 `ZJUTimetableImportService` 复用 `WKWebView` 已登录会话 Cookie 透传至后端同步学在浙大（`courses.zju.edu.cn`）课程课件；客户端与服务端均不保存明文账号密码，不绕过校园认证。
   - 后端支持学在浙大、静态 HTML 与可选 Playwright 渲染适配；内置 `DomainValidator` 强制域名白名单与重定向 SSRF 防护、SHA-256 增量版本追踪、`pypdf` / OpenXML `.pptx` 文本抽取与可选 Tesseract OCR，并按 `courseId` 严格隔离 SQLite 分块索引。
2. **五重防幻觉动态思维导图与按需展开（Grounded Dynamic MindMap）**
   - 后端通过 `Backend/prompts/mindmap_system.txt` 驱动 OpenAI-compatible vLLM 输出严格语义 JSON（不输出 UI 坐标），强制每个节点携带 `sourceRefs`（文档 ID、来源 URL、页码/分块）与 `evidenceLevel`（`strong` / `partial` / `insufficient`）。
   - `MindMapValidationService` 执行五重校验（Pydantic v2 Schema、节点/边 ID 唯一性、父子深度、无环检测、同课程文档归属）；校验失败自动附带错误清单执行一次 `repair-once`，仍不合规则拒绝落库并显式报错，绝不伪造成功图谱。
   - SwiftUI 自定义 `MindMapCanvasView` 与 `MindMapLayoutEngine` 独立负责图谱布局、手势平移缩放与二级分支按需展开，点击节点可进入包含概念、学习目标、例题、易错点与 FAQ 的结构化辅学详情页。
3. **目标驱动日常执行与 HITL 日程冲突协商（Goal-Driven Next Up & HITL Negotiation）**
   - 将保研 / 考研 / 就业长期目标映射到当日 `Next Up` 最紧迫学习动作与 24 小时规划诊断，**锁死固定必修课程与考试时段**，仅对可移动任务做冲突分析。
   - 新增比赛、社团或个人事项产生冲突时，弹出带原因说明的 `SuggestionCard`，保留 **接受 / 手动修改低优先级任务 / 拒绝** 三态控制；用户拒绝后持久化为 `rejected` 状态，系统不再重复强推。
4. **四层透明性与悬浮陪伴伙伴 `Mate`（4-Layer Transparency & Ambient Companion）**
   - 全局悬浮角色 `Mate` 具备 `child / growing / adult` 成长阶段与 `idle / thinking / happy / celebrating / sleepy` 状态反馈，支持拖拽贴边、最小化、粒子与触感反馈。
   - 将 AI 的**存在状态、引用来源、推荐理由与失败不确定性**全部显性化，资料不足或生成失败时直接给出原因与重试入口。
5. **双端数据持久化（Dual-Side Persistence）**
   - iOS 端以 `UserDefaults` + `Codable` Snapshot 持久化学习画像、课表、任务、建议状态与 Mate 成长进度；后端以 SQLite 持久化课程配置、文档增量哈希、分块索引、已校验图谱与来源引用。

<p align="center">
  <img src="./docs/figures/04_smart_planning_and_nextup.png" width="100%" alt="Next Up 主入口与 24 小时智能规划诊断" /><br />
  <sub><b>日常执行与 24h 智能规划</b>：聚焦当前最紧迫学习动作，严格锁定固定课堂时段并仅对可移动事项发起冲突协商</sub>
</p>

<p align="center">
  <img src="./docs/figures/03_mindmap_node_expansion.png" width="340" alt="概率论与数理统计课程动态思维导图二级按需展开实机截图" /><br />
  <sub><b>动态思维导图按需展开（实机截图）</b>：点击一级模块按需生发二级子图并聚焦当前学习分支</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/figures/05_ai_transparency_framework.png" width="100%" alt="AI 透明性四层机制" /><br />
      <sub><b>AI 透明性四层机制</b>：状态可见 · 来源可见 · 理由可见 · 不确定性可见</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/figures/06_user_control_hitl.png" width="100%" alt="用户控制五维能力与 HITL 决策闭环" /><br />
      <sub><b>用户控制与 HITL 闭环</b>：暂停 AI · 修改输出 · 撤销动作 · 否决建议 · 保留偏好</sub>
    </td>
  </tr>
</table>

---

## 全栈架构与后端接口 / Architecture & REST API

<p align="center">
  <img src="./docs/figures/02_architecture_and_grounding.png" width="100%" alt="PathMate 全栈架构与课程溯源防幻觉校验链路" /><br />
  <sub>SwiftUI 客户端 × FastAPI 课程隔离索引 × vLLM 五重防幻觉校验与 Repair-Once 容错架构</sub>
</p>

```mermaid
flowchart LR
    subgraph iOS["iOS SwiftUI Client (app1/)"]
        A["ZJUTimetableImportService<br/>WKWebView Cookie Session"]
        B["MindMapCanvasView &<br/>KnowledgeDetailPanel"]
        C["PathMateStore<br/>UserDefaults Snapshot"]
        D["MateViewModel<br/>Floating State Machine"]
    end

    subgraph FastAPI["FastAPI Backend (Backend/)"]
        E["12 REST Endpoints<br/>DomainValidator + SSRF Guard"]
        F["ZJULearningSourceAdapter<br/>pypdf / OpenXML / Optional OCR"]
        G["SQLite Per-Course Store<br/>SHA-256 + Chunk Index + Cache"]
        H["PromptBuilder + vLLM Client<br/>mindmap_system.txt"]
        I["MindMapValidationService<br/>5-Stage Checks + Repair-Once<br/>Fail-Visible"]
    end

    A -->|"Cookie Header (No Password)"| E
    B -->|"GET /mind-map & POST /expand"| E
    E --> F --> G
    G --> H --> I
    I -->|"Validated MindMap JSON"| B
    C --- D
```

### 后端 12 个核心 REST 接口（详见 [`Backend/README.md`](./Backend/README.md)）

| 方法与路径 | 功能说明 |
| :--- | :--- |
| `GET /health` | 服务健康检查，返回数据库与 vLLM 端点配置状态 |
| `POST /courses` | 创建或更新课程配置（源页面、域名白名单、访问模式） |
| `POST /courses/imported/zju-learning` | 批量将 iOS 导入的浙大课表注册为学在浙大同步课程 |
| `GET /courses/{course_id}` | 查询单门课程配置详情 |
| `POST /courses/{course_id}/sync-materials` | 同步远程课程 PDF/PPTX 并建立按课程隔离的分块索引 |
| `PUT /courses/{course_id}/documents/imported` | 接收已下载课程文档二进制流并执行文本抽取与入库索引 |
| `GET /courses/{course_id}/documents` | 列出该课程已发现与已索引的课件文档 |
| `GET /courses/{course_id}/mind-map` | 读取缓存或首次生成课程顶层防幻觉思维导图 JSON |
| `POST /courses/{course_id}/mind-map/regenerate` | 强制重新生成并校验课程顶层思维导图 |
| `POST /courses/{course_id}/mind-map/expand` | 按 `nodeId` 与 `requestedDepth` 按需展开二级知识分支 |
| `GET /courses/{course_id}/mind-map/nodes/{node_id}` | 获取单个知识节点的完整详情与学习元数据 |
| `GET /courses/{course_id}/mind-map/nodes/{node_id}/sources` | 追溯单个知识节点关联的课件 `sourceRefs` 来源列表 |

视觉与交互规范（Cool Focused Study System 配色、字体层级、圆角间距与组件规范）请参阅 [`DESIGN.md`](./DESIGN.md)。

---

## 仓库目录结构 / Repository Layout

```text
.
├── README.md                          # 项目总览、架构图示、评估实据与运行说明
├── DESIGN.md                          # Cool Focused Study System 视觉与交互设计规范
├── docs/
│   └── figures/                       # 核心交互闭环、架构图、实机截图与 HITL 机制展板
├── app1.xcodeproj/                    # iOS Xcode 工程配置
├── app1/                              # SwiftUI 客户端源码
│   ├── PathMateScreens.swift          # 引导、Next Up、日程、学业与设置主流程
│   ├── PathMateStore.swift            # 本地状态管理与 UserDefaults Codable 持久化
│   ├── PathMateTheme.swift            # PMColor 语义色与卡片样式系统
│   ├── ZJUTimetableImportService.swift# 教务课表与学在浙大 WKWebView 课件导入
│   ├── AlgorithmMindMapScreen.swift   # 课程辅学与后端图谱服务对接
│   ├── MindMapCanvasView.swift        # 思维导图画布、手势缩放与聚焦展开交互
│   ├── KnowledgeDetailPanel.swift     # 知识点概念、例题、易错点与 FAQ 详情面板
│   └── Features/Mate/                 # 悬浮 Mate 状态机、角色视图、粒子与交互组件
└── Backend/                           # FastAPI + SQLite + vLLM 后端服务
    ├── README.md                      # 后端 API 详细调用示例与部署说明
    ├── .env.example                   # 环境变量模板（不含真实密钥或内网地址）
    ├── requirements.txt               # Python 依赖清单
    ├── prompts/mindmap_system.txt     # 精炼运行时系统提示词
    ├── app/                           # courses / crawler / documents / indexing / mindmap
    └── tests/                         # Crawler、SSRF、MindMap 校验与 Prompt 离线单元测试
```

---

## 快速启动与验证 / Quickstart & Verification

### 1. 启动后端服务（FastAPI + SQLite）

```bash
cd Backend
python -m pip install -r requirements.txt
cp .env.example .env
# 在 Backend/.env 中填写你的 VLLM_BASE_URL、VLLM_API_KEY 与 VLLM_MODEL（严禁将密钥写入 iOS 代码）
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

> Windows PowerShell 可使用 `Copy-Item .env.example .env` 替代 `cp`。

运行后端离线单元测试（零告警严格模式）：

```bash
cd Backend
python -m pytest tests -W error -v
```

### 2. 运行 iOS 客户端（macOS / Xcode）

1. 使用 macOS Xcode 打开 `app1.xcodeproj`。
2. 选择 iOS Simulator（如 iPhone 17 Pro）或真机运行；如需连接本地或局域网后端，可在 App 内配置 `PathMateBackendBaseURL`（默认 `http://127.0.0.1:8000`）。

---

## 评估实据与原型边界 / Evaluation & Honest Scope

### 已完成的验证证据
- **小样本可用性走查（3 名大学生，探索性便利样本）**：覆盖「课程主页 → 辅学图谱 → 知识点详情」（2 分钟内独立完成）、「日程冲突建议卡三态操作」（清晰定位接受/修改/拒绝）及「观察 Mate 状态判断 Agent 进展」，据此识别出细粒度加载阶段文案与更紧凑理由提示的后续优化项。
- **AI 输出抽样（12 个场景）**：覆盖课程顶层图谱生成、二级节点按需展开、知识点详情组织与日程建议，定位到资料不足、扫描件 PDF 文本质量差与偶发非规范 JSON 三类失败模式，均由五重校验、`repair-once` 与显式报错兜底拦截。
- **持久化与离线自动化测试**：完成 App 重启、建议状态保留、后端重启与来源复查 4 步持久化验证；后端 **9 项离线单元测试**（覆盖 SSRF / 私网 IP 拦截、域名白名单、OpenXML `.pptx` 文本抽取、跨课程来源污染拦截、运行时 Prompt 构建）在 `pytest tests -W error -v` 零告警模式下全部通过。

### 当前原型边界（明确区分已闭环能力与 MVP 占位）
- **动态算法图解与节点内自由问答**：`KnowledgeDetailPanel` 中的“动态算法图解”（ManimCE 扩展方向）当前为 **MVP 静态占位入口**，节点内自由追问框与全局 Mate 聊天入口仍以本地结构化演示为主。
- **跨校平台适配**：课件自动同步默认适配浙江大学（学在浙大 `courses.zju.edu.cn`）认证与接口流程，扩展至其他高校需在 `Backend/app/crawler/` 新增对应适配器。
- **角色资产说明**：悬浮伙伴 `Mate` 当前沿用课程原型阶段使用的「奶龙」趣味精灵图，仅用于高校课程研究与非商用原型交互展示。

---

## 团队与分工 / Team & Credits

浙江大学《信息与交互设计技术》课程项目（团队：**玩机器 Mac**）：

| 成员 / Member | GitHub | 角色 / Role | 核心负责模块 / Core Contributions |
| :--- | :--- | :--- | :--- |
| **郑瀚威**（Hanwei Zheng） | [@Lafivibe](https://github.com/Lafivibe) | **组长 / Team Lead & Core Full-Stack Developer** | 负责整体产品定位、需求拆解与 AI Agent 行为边界设计；主导 **SwiftUI 核心业务链路**（日程、学业、辅学动态图谱、本地持久化与 Mate 状态机）；主导 **FastAPI + SQLite + vLLM 图谱后端**（课件同步、PDF/PPTX 抽取、分块索引、五重校验与 `repair-once`）；统筹 14 幕宣传片、汇报 PPT 与终版 LaTeX 报告 |
| **谢昀罡**（Yungang Xie） | [@Ce1sius](https://github.com/Ce1sius) | **Frontend UI & Visual Polish** | 负责 SwiftUI 页面与自定义组件交互细节打磨（Cool Focused Study System 冷色学习工作台视觉精修）；参与 Mate 状态展示、实机截图选取、汇报 PPT 视觉内容制作及动效层级走查 |
| **张家毓**（Jiayu Zhang） | — | **Research, QA & Documentation** | 负责课程资料、设计框架文献与测试现象整理；参与课程入口、冲突建议卡、辅学图谱、Mate 反馈与持久化走查；整理失败案例、可用性记录与交付清单核验 |

> *注：仓库早期部分 Git 提交曾使用组长旧本地配置名 `xihucuyudaichi`，对应当前 GitHub 主账号 [@Lafivibe](https://github.com/Lafivibe)。*

---

## English Overview

**PathMate** is a Human-in-the-Loop (HITL) iOS study and schedule companion built with **SwiftUI, FastAPI, SQLite, and OpenAI-compatible vLLM** for Zhejiang University's *Information & Interaction Design Technology* course (**Team Lead & Core Full-Stack Developer**: Hanwei Zheng [@Lafivibe](https://github.com/Lafivibe); **Frontend UI & Visual Polish**: Yungang Xie [@Ce1sius](https://github.com/Ce1sius); **Research, QA & Documentation**: Jiayu Zhang).

Designed for university students balancing dense coursework against long-term goals (graduate admission, exams, or career prep), PathMate delivers three verified loops:
1. **Course-Grounded Dynamic Mind Maps**: syncs authenticated ZJU Learning slides via `WKWebView` session cookies (without storing credentials), indexes per-course chunks in SQLite with SHA-256 versioning and domain-allowlist/SSRF guards, and validates vLLM JSON outputs across five structural and provenance checks (`sourceRefs`, `evidenceLevel`, ID uniqueness, depth/acyclicity, and course isolation) with one automated `repair-once` pass before failing visibly.
2. **Explainable HITL Schedule Negotiation**: locks fixed classes while presenting Accept / Manual Edit / Reject cards (`SuggestionCard`) that persist rejected decisions without nagging.
3. **Ambient Agent Transparency**: communicates state, provenance, rationale, and failure uncertainty via the floating `Mate` companion (`child / growing / adult` stages).

Exploratory validation covers a 3-student usability walkthrough, 12 AI output sampling scenarios, a 4-step dual-side persistence check, and 9 warning-free backend unit tests (`pytest tests -W error -v`), while transparently scoping dynamic algorithm animations and live per-node chat as MVP placeholders.
