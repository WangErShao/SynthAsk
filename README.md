# SynthAsk — FPGA EDA Chat Assistant

**版本**: v0.1.0

独立、厂商中立的浏览器扩展，在 Vivado 官方文档问答页面上叠加 FPGA 调试增强功能。所有数据仅存本机。

---

## 安装

1. Chrome 地址栏输入 `chrome://extensions`
2. 开启右上角「开发者模式」
3. 拖入 `.zip` 文件，或点「加载已解压的扩展程序」选 `build/` 目录
4. 访问 **https://vivado.amd.com/chat** 即可使用
5. 点击工具栏 SynthAsk 图标打开侧边栏

---

## 功能

### 文件拖入 + 隐私护栏

将 Vivado `.log` / `.rpt` 文件拖入聊天输入区：

- 显示 `@文件名` 胶囊（可预览、可删除）
- 输入问题后按 **Enter** 自动打包文件内容发送
- 发送前自动扫描**邮箱 / IP / 路径用户名**等敏感信息
- 命中敏感信息 → 弹窗：**🔒 脱敏发送 / 📤 原样发送 / Cancel**
- 无敏感信息 → 直接发送

### 日志卡片工具栏

文件发送后在对话中显示为卡片，顶部工具栏：

| 按钮 | 功能 |
|------|------|
| **▼ Next / ▲ Prev** | 在 ERROR/WARNING 之间快速跳转 |
| **📋 Issues only** | 过滤仅显示问题行，隐藏 INFO |
| **↔ Wrap** | 切换横向滚动 / 自动换行 |
| **⧉ Float** | 弹出独立悬浮日志面板（可拖动、缩放） |
| **📋 Copy** | 复制日志全文到剪贴板 |
| **💾 Save as file** | 下载为本地文件 |

日志行按等级着色：**ERROR 红** · **CRITICAL WARNING 橙** · **WARNING 黄** · **INFO 灰**

### / 斜杠命令模板

在聊天输入框里打 `/`，弹出预设模板：

- Timing closure — 时序收敛
- Explain report_timing — 解读时序报告
- CDC analysis — 跨时钟域分析
- Reduce utilization — 降低资源占用
- Resolve DRC — 修复 DRC 违例
- Write XDC constraints — 编写 XDC 约束
- Diagnose run — 诊断整个 run

支持继续打字筛选，**Enter** 或点击选中。模板只填入不发送。

### Run Summary 仪表盘（Side Panel）

侧边栏 **Summary** 标签自动解析 Vivado 日志：

- **ERR / CRIT / WARN** 计数卡片
- **Run Status** — 阶段、顶层模块、器件、Vivado 版本
- **First Warning** — 第一条警告原文 + Explain 按钮
- **Top Message Codes** — 按频次排序的消息码 + Explain / Review 按钮
- **Clear summary** 清空

### Side Panel 其他标签

| 标签 | 功能 |
|------|------|
| History | 查看、导出、删除聊天历史 |
| Files | 拖入的文件管理，支持 Ask about run / Preview |
| Scripts | 保存的脚本 |
| Notes | 工程笔记 |

---

## 隐私

- 所有数据仅存本机（Chrome Storage Local），无云端同步
- 仅在用户显式发送消息时将文本提交给 Vivado 官方问答 API
- 附件内容发送后清除本地缓存

---

## 免责声明

> SynthAsk 是独立第三方工具，**不隶属于 AMD / Xilinx 或任何 EDA 厂商**。
>
> - 不替代 Vivado 官方合规审查、签核流程或技术支持
> - AI 回答仅供参考，实际工程决策以官方文档与仿真验证为准
> - 使用者对发送内容自行负责，确保不含机密或受限信息
> - 本工具不承诺 AI 回答的准确性、完整性或适用性

---

**© SynthAsk v0.1.0**
