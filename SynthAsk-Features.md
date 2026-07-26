# SynthAsk 实现细节文档

> 独立、厂商中立的 FPGA/EDA 浏览器扩展，在 AMD Vivado 官方文档问答页面上叠加本地增强功能。

## 核心原则

1. **合规底线**：只增强、不改动/转售官方内容；数据不出本机；厂商中立
2. **不碰官网源码**：用 `MutationObserver` + `data-*` 标记叠加增强
3. **鲁棒优先于精确**：启发式+兜底策略，面对流式输出和易变报告格式不整体失效
4. **就地行动**：Explain/Diagnose/Analyze 在同一处完成"看到问题→提问求解"
5. **用户可控**：有副作用的能力（上下文注入、隐私打码）默认克制、状态可见

---

## 架构

### 桌面版 (Electron)

| 文件 | 角色 | 环境 |
|------|------|------|
| `src/main.js` | 主进程：开窗、菜单、文件/剪贴板、持久化 | Node |
| `src/preload.js` | 隔离桥：暴露 `window.synthask` | 容器 |
| `src/renderer/app.*` | 宿主UI：历史、面板、预览 | Chromium |
| `src/webview-preload.js` | 注入 `<webview>`：读取/增强DOM | 站点渲染器 |

### 浏览器插件版 (Manifest V3)

| 桌面版 | 插件版 | 说明 |
|--------|--------|------|
| `ipcRenderer` | `chrome.tabs.sendMessage` | 跨上下文通信 |
| `sendToHost('save-file')` | `chrome.downloads` | 保存文件 |
| `sendToHost('codecache-set')` | `chrome.storage.local` | 代码缓存 |
| Host侧栏 | `chrome.sidePanel` | 侧边面板 |

### 数据持久化

**桌面版** (`app.getPath('userData')`):
- `history.json` — 会话历史
- `records.json` — 拖拽文件/脚本
- `codecache.json` — 消息码缓存
- `settings.json` — 工程上下文

**插件版** (`chrome.storage.local`):
- `history` / `records.files` / `records.scripts` / `records.notes`
- `codecache` / `projectCtx`

---

## 功能详述

### 1. 日志/报告智能解析 (Log Insights)

**做了什么**：
- 识别 Vivado 日志的 ERROR / CRITICAL WARNING / WARNING / INFO，逐行按等级着色（左侧色条）
- 顶部汇总条：红/橙/黄计数徽章、Prev/Next 跳转、Issues only 过滤、Wrap 换行
- 识别消息码如 `[Synth 8-6837]`
- 问题行 hover 出现 Explain 按钮，一键发送给 AI
- 性能兜底：超过 6000 行自动退化为 `<pre>`

**核心实现**：`createLogView()` / `classifyLine()` / `looksLikeLog()` / `msgCode()`

### 2. 一键诊断 (Diagnose)

- 聚合、去重、截断到 40 条错误行
- 组装结构化提问："逐条给根因+修复，并给出修复顺序"
- 去重省 token，合并让 AI 给出修复顺序

**核心实现**：`buildDiagnosisPrompt(lines)`

### 3. 时序报告解析 (Timing Insights)

- 识别 `report_timing_summary` / `report_timing`
- 解析 WNS/TNS/失败端点数/WHS（负值标红）
- 双策略：汇总表正则 + 逐条 slack 兜底
- 工具条出现 Analyze timing，发出收敛提问

**核心实现**：`looksLikeTiming()` / `buildTimingPrompt()` / `parseTiming()`

### 4. 消息码本地知识缓存 (Code Cache)

- 对消息码点 Explain 后，AI 回答按消息码缓存到本地
- 后续同一消息码显示绿色 ✓cached 徽章，点开秒查
- 支持 Re-ask fresh 重新问
- 缓存仅在用户机器上

**核心实现**：`captureCodeAnswer()` / `report()` / `sendToHost('codecache-set')`

### 5. 导出对话为 Markdown (Export)

- 历史会话弹窗右上角 Export .md
- 带标题/时间/You/Assistant 分段

### 6. 工程上下文记忆 (Project Context)

- Context 页签填 Vivado 版本/器件 Part/备注
- 开启后所有提问自动前置一行 `[Project context: ...]`
- 持久化，默认关闭，实时预览

**核心实现**：`withContext(text)` / `contextString` / `pushContext`

### 7. 附件胶囊 + 隐私护栏

- 拖拽文件显示 `@filename` 胶囊（可预览、删除）
- 发送时才打包文件内容，发出后折叠为可滚动卡片
- 发送前扫描邮箱/IP/路径等敏感信息
- 命中则弹窗：Redact & send / Send as-is / Cancel

**核心实现**：`renderChips()` / `buildMessageWithAttachments()` / `scanSensitive()` / `showPrivacyPrompt()`

### 8. Prompt 模板 (Templates)

- 输入框上方 ⚡ Templates 按钮
- 下拉菜单：Timing closure / Explain report_timing / CDC analysis / Reduce utilization / Resolve DRC / Write XDC constraints / Diagnose run
- 选中插入到输入框（可编辑后发送，不直接发送）

### 9. 悬浮日志面板 (Float) + 换行 (Wrap)

- 卡片头部 Float → `position:fixed` 悬浮面板，可拖动、右下角缩放
- Wrap 在横向滚动/自动换行间切换
- 复用 `buildSentFileCard` 保证显示一致

### 10. Side Panel

**标签页**：History / Summary / Files / Scripts / Notes / Context

- History：会话历史，支持 Open、Export .md、Delete
- Summary：Run Summary Dashboard（见 §12）
- Files：拖入的文件管理
- Scripts：从回答保存的脚本
- Notes：工程笔记（见 §15）
- Context：工程上下文设置

### 11. Run Summary Dashboard

拖入 Vivado log/report 后本地解析：
- **timing**: WNS / TNS / WHS / failing endpoints
- **utilization**: LUT / FF / BRAM / DSP
- **DRC**: violations / DRC codes
- **log**: error / critical warning / warning 数量、top message codes

Summary 卡片：Ask about run / Analyze timing / Explain / Ask DRC fix

**设计原因**：事实本地提取，解释再交给聊天；更快、更隐私

### 12. Selection Quick Actions

选中文本后弹出 FPGA 专用工具条：
- Explain / Diagnose / Search docs / Add note / Copy
- 选区像 timing report 则显示 Analyze timing
- 含消息码则接入 Code Cache

### 13. Prompt Palette (/命令)

输入框输入 `/` 弹出命令面板：
- `/timing` / `/synth` / `/impl` / `/drc` / `/cdc` / `/summary`
- 输入前缀筛选，选中插入不直接发送

### 14. Notes 工程笔记沉淀

- Quick Actions 中 Add note 保存片段
- 含消息码则自动带 code 标识
- Side panel Notes tab 管理：Ask about / Preview / Copy / Save / Remove / Clear

**设计原因**：问题重复出现，补足 Code Cache，用户主动挑选沉淀

### 15. About / Privacy / Disclaimer

- 侧边栏底部入口，中英文切换 modal
- 版本号自动读取 `chrome.runtime.getManifest().version`
- 内容：产品信息、隐私说明（本地存储、何时发送）、免责声明（独立非官方）

---

## 后续值得做的

1. Notes 搜索与分组（按消息码、标签）
2. 自定义 Prompt Palette（用户可增删改）
3. XDC Constraint Checker（本地解析 .xdc）
4. Timing Critical Path Analyzer（cell delay/net delay、high fanout、clock skew）
5. CDC / DRC 专用解析
6. Firefox 打包
