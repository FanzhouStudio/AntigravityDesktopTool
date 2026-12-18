# AntigravityDesktopTool

Antigravity Windows x64 独立桌面版的非官方界面补丁工具。请按客户端版本下载，工具会校验安装文件指纹。

## 下载

- [2.41.3 适配版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.41.3) · 适配 Antigravity 2.41.3 Windows x64 客户端，包含左栏项目树、模型思考滑条、双环额度球和聊天图片本地定位。
- [2.40.0 R2 修复版（预发布）](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.40.0-r2) · 修复 2.40.0 安装补丁后界面仍为原版的问题，支持直接修复上一版 2.40.0 补丁。
- [2.39.0 额度球图标预览版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.39.0-quota.2) · 左下角额度球使用原生 Gemini 和 Claude 图标，保留粒子动效。
- [2.39.0 稳定版](https://github.com/FanzhouStudio/AntigravityDesktopTool/releases/tag/v2.39.0) · 左栏项目树和模型思考滑条。

## 2.41.3 使用方法

1. 等待任务结束，保存工作并正常退出 Antigravity。
2. 从 Release 的 Assets 下载并打开 `Antigravity-2.41.3-Patch-Tool-x64.exe`。工具会自动查找安装目录，显示版本和补丁状态，也可以手动选择目录。
3. 核验通过后点击「一键安装」。
4. 重新打开 Antigravity。若需要分项撤销或全部还原，正常退出后在同一工具中点击对应撤销按钮或「恢复原版」。

## 功能

- 左栏按项目组织对话，支持折叠、运行计数和「只看运行中」筛选。
- 点击模型入口可调节思考强度，点击浮层里的模型名可切换模型。档位来自原生模型选项。
- Gemini 和 Claude 额度球的外圈显示 5 小时剩余额度，内圈显示周剩余额度。悬停可查看详情，点击可打开原版用量页。
- 对有本机原图路径的聊天图片，右键或点击「⋯」可选「在资源管理器中打开」。仅有在线链接或临时数据的图片仍可使用原版保存功能。

## 验证范围

2.41.3 已在安装副本上验证指纹识别、运行中进程拦截、一键安装、重复安装、分项撤销与原版字节级还原，通过全部 4 项功能脚本单元测试，并在隔离的 Electron 44.9.1 环境验证新版前端拦截与加载。登录后的完整界面、实时额度及从实际聊天打开资源管理器尚未实测。

EXE 未进行 Authenticode 签名。请核对对应 Release 的 SHA-256。客户端升级后若文件指纹不匹配，请等待适配版本。
