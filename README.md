# Nyavity

**基于 `cccodroid` 改造的 Android 端 Google Antigravity CLI（`agy`）本地开发启动器（非官方衍生版本）。**

![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84)
![Version](https://img.shields.io/badge/version-v0.9.0-7568b5)
[![License](https://img.shields.io/github/license/IDlike32/nyavity)](LICENSE)

> **非官方版本声明**：本项目（**Nyavity**）是基于 [cccodroid](https://github.com/greyoak111/cccodroid) 改造的非官方版本，核心引擎已替换为 **Google Antigravity CLI（`agy`）** 并通过 ACP（Agent Client Protocol）与网关对接，与 `cccodroid` 原项目官方及 Google 官方均无关联。  
> **使用中如遇到任何问题，请勿前往 `cccodroid` 官方仓库或官方社群反馈。** 本应用内已拦截官方反馈入口，并已禁用软件本体 APK 的自动与手动更新。

---

## 核心特性

### 1. Google Antigravity CLI（ACP）全量接入
- **OAuth 登录与快速缓存**：支持应用内唤起 `agy acp --login` 浏览器授权登录；通过本地 `antigravity-oauth-token` 快检与 `auth-status.json` 磁盘缓存实现秒级启动判定，未登录时首屏立即给出登录引导，已登录时秒回缓存并后台静默刷新 `/usage` 与 `/credits` 配额。
- **默认 Google 账号资料同步**：登录后自动拉取并本地缓存 Google 账号头像、昵称与邮箱作为侧栏默认信息；用户自定义的头像与昵称始终优先。
- **ACP 协议全量消费**：
  - 流式输出：支持 `agent_thought_chunk`、`agent_message_chunk`、`tool_call` / `tool_call_update`、`usage_update`。
  - 动态同步：支持 `available_commands_update`（斜杠命令同步）、`current_mode_update`、`config_option_update`（同步模型与权限状态，并在宽权限模式下防止被静默降级）。
  - 交互确认与问答：通过 `elicitation/create` 完整支持 `AskUserQuestion`（单选 `oneOf`、多选 `items.anyOf`/`items.oneOf`、`*_other` 自定义输入合并与 `const` 值回传）及 `session/request_permission`。
  - 任务进度与灵动岛：消费 `plan`、`update_steps`、`TodoWrite`、`TaskCreate` / `TaskUpdate`、`task_boundary`，实时驱动顶部进度条与系统实况通知 / 工作岛。

### 2. 生态、扩展与会话管理
- **MCP 与 Google 官方技能仓**：读取 `~/.gemini/config/mcp_config.json` 并在 `session/new` 注入 `mcpServers`；内置技能市场对接 Google 官方仓库 `google-gemini/gemini-skills`。
- **`.db` 会话与分叉**：支持 Antigravity SQLite `.db` 会话的读取、导出、导入与对话分叉（注：Antigravity 二进制 `.db` 暂不支持按单条消息回退与单条检查点文件回退）。
- **开发态 Hooks**：未封签开发态下支持执行 `PreToolUse` / `PostToolUse` 等 Hooks（封签版按策略禁用）。

### 3. 「星喵（`nyavity`）」默认主题与界面定制
- **默认星喵护眼配色**：参考应用图标的暮紫猫耳、樱粉耳内与异色星瞳调校出低饱和深浅双色方案，作为默认外观（可在 **设置 → 通用 → 外观** 切换星喵 / 原生 / 求索 / 逐月 / 构成 / 拾色）。
- **本地工作区全套工具**：内置终端（xterm）、文件管理器与代码/Markdown/PDF/Office/HTML 预览器、Git 面板、内置浏览器（含 Eruda 调试）、定时任务与多栏大屏适配。

### 4. Android 原生执行底座与 `su` 条件技能
- **双模式兼容运行时**：内置 `libccenosysrun.so`、`libldlinux.so` 与 `termux-exec` 预加载垫片，支持常规模式与 `targetSdk 36` W^X 限制机型（本机 77 项自检全通过）。
- **Shizuku / Root（`su`）特权通道**：支持在 **设置 → 设备与权限** 切换 Shizuku 与 `su` 模式。
- **按需注入 Android `su` 技能**：
  - `nyavity-android-su`：仅当「设备与权限」启用 `su` 模式时注入，提示 AI 可用的常见 Android 特权命令与注意事项；未启用时自动移除且不注入。
  - `nyavity-android-su-read-and-press`：仅当启用「读屏与点按」时注入，指导 AI 结合 `su`（`uiautomator dump`、`screencap`、`dumpsys`、`input`）读取界面并执行点击、滑动与输入；未启用时不注入。

---

## 安装与版本说明

- **`nyavity.apk`（`targetSdk 28`）**：兼容大多数 Android 8.0+ 设备（直跑与常见 ROM 兼容性最好）。
- **`nyavity-36.apk`（`targetSdk 36`）**：面向强制要求高 `targetSdk` 的 Android 15/16+ 机型（如部分系统安装器限制）。
- **本版特性**：已内置首次初始化「非官方版本声明」弹窗，并已禁用软件本体 APK 更新检查与安装（`devkit` 与 `agy` CLI 更新仍可按需使用）。

### 本地编译（示例）

需要 Android SDK（`build-tools 36.0.0`、`android-36`）、Android NDK r27+、JDK 17、Node.js 与 Git Bash：

```powershell
# targetSdk 36 构建
$env:TARGET_SDK = "36"
bash scripts/build.sh
Copy-Item dist/nyavity.apk dist/nyavity-36.apk -Force

# 默认 targetSdk 28 构建
Remove-Item Env:TARGET_SDK -ErrorAction SilentlyContinue
bash scripts/build.sh
```

---

## 致谢与协议

- 感谢原作者 [greyoak111/cccodroid](https://github.com/greyoak111/cccodroid) 提供的优秀 Android 本地 AI 开发容器架构与工具链底座。
- 本项目遵循仓库根目录 [`LICENSE`](LICENSE) 开源协议。
