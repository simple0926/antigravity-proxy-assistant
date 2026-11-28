# Antigravity 代理助手 · Windows / macOS

独立开发的非官方助手。自动检测系统代理、选择可连通的入口并启动 Antigravity。运行中遇到连续断线或桌面端报告地区拒绝时，会尝试可用的备用节点。

## 下载 1.8.9

| 平台 | 下载 |
| --- | --- |
| macOS 13 及以上 · Apple 芯片 | [Apple 芯片 DMG](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v1.8.9/AntigravityProxyAssistant-macOS-Apple-Silicon-arm64-1.8.9.dmg) |
| macOS 13 及以上 · Intel 芯片 | [Intel 芯片 DMG](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v1.8.9/AntigravityProxyAssistant-macOS-Intel-x64-1.8.9.dmg) |
| Windows 10 / 11 · Intel 或 AMD | [Windows x64 EXE](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v1.8.9/AntigravityProxyAssistant-Windows-x64-1.8.9.exe) |
| Windows on ARM | [Windows ARM64 EXE](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v1.8.9/AntigravityProxyAssistant-Windows-arm64-1.8.9.exe) |

[查看版本更新与全部附件](https://github.com/simple0926/antigravity-proxy-assistant/releases/tag/v1.8.9)

## 使用说明

1. 安装并登录 Antigravity 桌面版，启动平时使用的代理客户端。助手可以直接启动桌面版，无需安装 `agy`。
2. macOS 打开 DMG，将助手拖入「应用程序」。升级时覆盖原来的同名应用。Windows 下载后直接双击 EXE。
3. 点击 macOS 菜单栏或 Windows 系统托盘的白色标志查看延迟。Windows 图标可能在任务栏的折叠区。点击数字下方的「退出助手」会结束助手及其代理转发。

### macOS 菜单栏

![macOS 菜单栏的绿、黄、红、灰状态](./macos-1.8.9-menu-bar.png)

![macOS 状态弹窗，延迟下方有退出助手按钮](./macos-1.8.9-panel.png)

### Windows 系统托盘

![Windows 1.8.9 托盘图标和退出按钮界面示意](./windows-1.8.9-panel.png)

上图为 Windows 界面示意。两端的托盘图标都用背景色表示状态，延迟在面板内显示。

| 颜色 | 含义 |
| --- | --- |
| 绿 | 300 ms 及以下 |
| 黄 | 301–900 ms |
| 红 | 900 ms 以上 |
| 灰 | 检测中、切换中、未连通或 Antigravity 已关闭 |

延迟衡量 Google API 连通性。Gemini 的账号资格和实际回复以 Antigravity 为准。只有一个系统代理出口时，仍可检测并接入该出口。自动切换需要兼容的备用入口或可以确认的代理控制组。

新版打开时会检查现有助手。旧版仍可能承担当前会话的代理转发时，新版会在 Antigravity 退出后接替。

## 验证范围

macOS DMG 已核验挂载、架构及临时签名，尚未通过 Apple 公证。Windows EXE 已完成 x64、ARM64 交叉构建、静态检查和 Go 回归测试，程序未签名，Windows 真机交互待验证。
