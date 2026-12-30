# PathMate

**面向大学生的课程辅学与日程协同 iOS Agent App**  
*Course-Grounded Study MindMap & Human-in-the-Loop Schedule Companion (SwiftUI + FastAPI + SQLite + vLLM)*

PathMate 是一款协作型 AI 学习辅助应用原型，核心目标是将大学生的长期发展目标（保研 / 考研 / 就业）、真实课程课件资料与现实日程串联为可执行、可解释、可干预的每日学习路径。

---

## 核心能力与闭环 / Core Capabilities

1. **课程资料同步与隔离索引（Course-Scoped Material Sync）**
   - iOS 端复用 `WKWebView` 已登录会话 Cookie 透传（不保存用户账号密码、不绕过认证），同步学在浙大（`courses.zju.edu.cn`）课程课件；后端同步支持静态 HTML 与可选 Playwright 渲染适配。
   - 内置 `DomainValidator` 域名白名单与 SSRF 防护、SHA-256 增量版本追踪、`pypdf` / OpenXML PPTX 抽取与可选 OCR，以及按 `courseId` 严格隔离的 SQLite 分块索引。
2. **防幻觉动态思维导图与按需展开（Grounded Dynamic MindMap）**
   - 后端通过 `Backend/prompts/mindmap_system.txt` 驱动 OpenAI-compatible vLLM 接口输出严格结构化 JSON（不输出 UI 坐标），强制每个节点携带 `sourceRefs` 与 `evidenceLevel`（`strong` / `partial` / `insufficient`）。
   - `MindMapValidationService` 校验 Schema、ID 唯一性、父子深度、无环结构与同课程文档归属；校验失败自动触发一次 `repair-once`，仍失败则显式报错，绝不伪造成功结果。
   - SwiftUI 自定义 `MindMapCanvasView` 负责图谱排版、手势平移缩放与节点按需展开。
3. **人机协同日程冲突协商（Human-in-the-Loop Schedule Negotiation）**
   - 新增比赛、社团或个人事项产生冲突时，Agent 仅提出带原因说明的调整建议卡（`SuggestionCard`），用户保留最终决策权：**接受 / 手动修改低优先级任务 / 拒绝**；被拒绝的建议持久化为 `rejected` 状态，不反复强推。
4. **悬浮陪伴与状态可见性（Ambient Mate Companion）**
   - 全局悬浮角色 `Mate` 支持拖拽贴边、最小化、触感反馈与成长阶段（`child` / `growing` / `adult`），通过 `idle / thinking / happy / celebrating / sleepy` 状态直观传达 Agent 工作进展。
5. **双端数据持久化（Dual-Side Persistence）**
   - iOS 端以 `UserDefaults` + `Codable` Snapshot 保存学习画像、课程、任务、建议状态与 Mate 进度；后端以 SQLite 缓存课程文档、分块索引、思维导图与来源引用。

---

## 系统架构 / Architecture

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
        F["ZJULearningSourceAdapter<br/>pypdf / PPTX / Optional OCR"]
        G["SQLite Per-Course Store<br/>SHA-256 + Chunk Index + Cache"]
        H["PromptBuilder + vLLM Client<br/>mindmap_system.txt"]
        I["MindMapValidationService<br/>Schema / Cycle / sourceRefs<br/>Repair-Once -> Fail-Visible"]
    end

    A -->|"Cookie Header (No Password)"| E
    B -->|"GET /mind-map & POST /expand"| E
    E --> F --> G
    G --> H --> I
    I -->|"Validated MindMap JSON"| B
    C --- D
```

---

## 仓库结构 / Repository Layout

```text
.
├── README.md                          # 项目总览与运行说明
├── DESIGN.md                          # Cool Frosted Learning Workspace 设计规范
├── app1.xcodeproj/                    # iOS Xcode 工程配置
├── app1/                              # SwiftUI 客户端源码
│   ├── PathMateScreens.swift          # 引导、接下来、日程、学业与设置主流程
│   ├── PathMateStore.swift            # 本地状态管理与 UserDefaults 持久化
│   ├── PathMateTheme.swift            # PMColor 语义色与卡片样式
│   ├── ZJUTimetableImportService.swift# 教务课表与学在浙大课件导入
│   ├── AlgorithmMindMapScreen.swift   # 课程辅学与后端图谱对接
│   ├── MindMapCanvasView.swift        # 思维导图画布、布局与展开交互
│   ├── KnowledgeDetailPanel.swift     # 知识点详情、例题、易错点与 FAQ
│   └── Features/Mate/                 # 悬浮 Mate 状态机、视图与交互组件
└── Backend/                           # FastAPI + SQLite + vLLM 后端服务
    ├── README.md                      # 后端 API 详细接口文档
    ├── .env.example                   # 环境变量模板（不含真实密钥或内网地址）
    ├── requirements.txt               # Python 依赖清单
    ├── prompts/mindmap_system.txt     # 精炼运行时系统提示词
    ├── app/                           # courses / crawler / documents / indexing / mindmap
    └── tests/                         # Crawler、SSRF、MindMap 校验与 Prompt 单元测试
```

---

## 快速启动 / Quickstart

### 1. 后端服务（FastAPI + SQLite）

```bash
cd Backend
python -m pip install -r requirements.txt
cp .env.example .env
# 在 Backend/.env 中填写你的 VLLM_BASE_URL 与 VLLM_API_KEY（请勿将密钥写入 iOS 代码）
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

运行离线单元测试（零告警验证）：

```bash
cd Backend
python -m pytest tests -W error -v
```

### 2. iOS 客户端（Xcode / SwiftUI）

1. 使用 macOS Xcode 打开 `app1.xcodeproj`。
2. 选择 iOS Simulator（如 iPhone 17 Pro）运行；如需连接本地或局域网后端，可在 App 内配置 `PathMateBackendBaseURL`（默认 `http://127.0.0.1:8000`）。

---

## 实现范围与诚实边界 / Implemented Scope & Known Limits

- **已跑通闭环**：学在浙大课表与课件同步、SQLite 按课程隔离索引、vLLM 结构化思维导图生成与按需展开、`sourceRefs`/`evidenceLevel` 防幻觉校验与 `repair-once`、日程冲突 HITL 协商卡、双端持久化及 Mate 悬浮状态反馈。
- **MVP 预留占位**：知识点详情页中的“动态算法图解”当前为静态占位入口，节点内自由追问框与全局 Mate 聊天仍以本地结构化演示为主；课程同步默认适配浙江大学流程，跨校需扩展 `crawler` 适配器。
- **角色资产说明**：Mate 悬浮伙伴当前沿用课程原型阶段使用的「奶龙」趣味角色素材，仅作课程演示与原型交互展示。

---

## 团队与分工 / Team & Credits

浙江大学《信息与交互设计技术》课程项目（团队：**玩机器 Mac**）：

- **郑瀚威（组长）**：产品定位与 AI 边界架构、SwiftUI 核心业务链路（日程 / 学业 / 辅学图谱 / 持久化 / Mate 状态机）、FastAPI + SQLite + LLM MindMap 校验后端、宣传片与终版文档统筹。
- **谢昀罡**：SwiftUI 页面与冷色视觉系统打磨、Mate 交互演示支持、截图与视觉素材制作。
- **张家毓**：课程资料与测试走查整理、文档校对与提交清单核验。
