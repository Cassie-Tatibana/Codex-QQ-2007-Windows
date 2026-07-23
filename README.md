# Codex QQ 2007 for Windows

把官方 Codex Windows 桌面应用改造成 Windows XP / QQ2007 风格，同时保留项目、任务、消息、模型选择、Diff、审批、附件和输入发送等原生功能。

> 非 OpenAI、Tencent 或 QQ 官方项目。本项目不修改 WindowsApps、`app.asar`、应用签名或 Codex 账号数据。

## 主要效果

![Codex QQ 2007 for Windows 界面预览](./docs/preview-qq2007.png)

- XP Luna 蓝色标题栏和 Office 2003 风格工具栏
- 左侧原生项目与任务、中间 Codex 会话、右侧静态好友与 QQ 秀面板
- QQ2007 深度界面与原版 Codex 一键切换
- 昵称、签名、状态、宠物、QQ 秀和背景可本地更换
- 托盘暂停、恢复、切换主题和完整恢复官方外观
- 首次安装默认启用 QQ2007 主题

## 运行要求

- Windows 10 或 Windows 11
- Microsoft Store 安装的官方 `OpenAI.Codex`
- Node.js 22 或更高版本
- Windows PowerShell 5.1 或更高版本

## 安装

先正常启动一次 Codex，然后完全退出。下载或克隆仓库后，在 PowerShell 中运行：

```powershell
cd Codex-QQ-2007-Windows\windows
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\install-dream-skin.ps1
```

安装完成后使用桌面快捷方式：

- `Codex Dream Skin`：启动带皮肤的 Codex
- `Codex Dream Skin - Tray`：主题切换、暂停和恢复
- `Codex Dream Skin - Restore`：恢复官方界面

详细操作、验证、排错与卸载方法见 [Windows 使用文档](./windows/README.md)。

## 验证

```powershell
cd windows
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tests\run-tests.ps1
node .\scripts\injector.mjs --check-payload --theme-dir .\presets\preset-codex-1907-deep
```

## 安全与隐私

- CDP 仅允许本机回环地址。
- 不读取或写入 API Key、Base URL、模型供应商配置和认证文件。
- 不提交 `%LOCALAPPDATA%\CodexDreamSkin`、日志、私人截图或聊天内容。
- Codex 更新可能改变原生 DOM；更新后建议重新安装并运行验证。

## 来源与许可

Windows 运行引擎基于 [Fei-Away/Codex-Dream-Skin](https://github.com/Fei-Away/Codex-Dream-Skin)；QQ2007 视觉层参考并移植自 [zhangjanice66/Codex-QQ-2007](https://github.com/zhangjanice66/Codex-QQ-2007)。软件代码采用 MIT License，完整署名和素材边界见 [NOTICE](./NOTICE.md)。

`Codex`、`OpenAI`、`QQ`、`Tencent` 及相关标识归各自权利人所有。
