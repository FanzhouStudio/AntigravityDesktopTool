# AntigravityDesktopTool

Antigravity Windows x64 独立桌面版的非官方界面补丁工具。请按客户端版本下载，工具会校验安装文件指纹。

## 下载

- [2.43.1 适配版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.43.1) · 适配 Antigravity 2.43.1 Windows x64 客户端（兼容新版侧边栏索引与语言管理），支持 5 项功能自由勾选与随时增删。
- [2.42.0 适配版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.42.0) · 适配 Antigravity 2.42.0 Windows x64 客户端，支持 5 项功能自由勾选与随时增删，新增官方简体中文界面与本地文件/文件夹/媒体右键定位。
- [2.41.3 适配版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.41.3) · 适配 Antigravity 2.41.3 Windows x64 客户端，包含左栏项目树、模型思考滑条、双环额度球和聊天图片本地定位。
- [2.40.0 R2 修复版（预发布）](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.40.0-r2) · 修复 2.40.0 安装补丁后界面仍为原版的问题，支持直接修复上一版 2.40.0 补丁。
- [2.39.0 额度球图标预览版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.39.0-quota.2) · 左下角额度球使用原生 Gemini 和 Claude 图标，保留粒子动效。
- [2.39.0 稳定版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.39.0) · 左栏项目树和模型思考滑条。

## 2.43.1 使用方法

1. 等待任务结束，保存工作并正常退出 Antigravity。
2. 从 Release 的 Assets 下载并打开 `Antigravity-2.43.1-Patch-Tool-x64.exe`。工具会自动查找安装目录，显示版本和补丁状态，也可以手动选择目录。
3. 在功能列表中自由勾选所需功能（支持全选/清空），点击「安装所选功能」。
4. 重新打开 Antigravity。之后可随时退出客户端，再次打开工具调整勾选并点「应用所选更改」，或点「恢复原版」完整还原。

## 功能（均可独立勾选）

- **左栏项目树**：左栏按项目组织对话，支持折叠、运行计数和「只看运行中」筛选。
- **模型思考滑条**：点击模型入口可调节思考强度，点击浮层里的模型名可切换模型。档位来自原生模型选项。
- **双环额度球**：Gemini 和 Claude 额度球外圈显示 5 小时剩余额度，内圈显示周剩余额度。悬停可查看详情，点击可打开原版用量页。
- **本地文件定位**：聊天中的本地文件/文件夹链接、图片及音视频媒体，右键菜单（及媒体「⋯」菜单）均支持「在资源管理器中打开」，文件/文件夹链接还提供「复制路径」；仅有在线链接或临时数据的媒体仍可使用原版保存功能。
- **简体中文界面**：启用客户端内置的官方简体中文语言包（2.43.1 共 7,577 条），无闪烁加载并保留原生语言回退机制。

## 验证范围

2.43.1 已在安装副本上验证指纹识别、运行中进程拦截、多组合增删勾选与原版字节级还原（全部 31 种组合均预计算并核验 SHA-256），通过全部 5 项功能单元测试，并在隔离的 Electron 44.9.1 环境中验证新版前端拦截与 `zh-CN` 语言包加载。

EXE 未进行 Authenticode 签名。请核对对应 Release 的 SHA-256。客户端升级后若文件指纹不匹配，请等待适配版本。
