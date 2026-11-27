# Antigravity 代理助手 · Windows / macOS

独立开发的非官方助手。启动时检测系统代理和备用入口。当前节点连续断线或收到地区拒绝时，自动验证并切换备用节点。菜单栏或托盘显示连接状态和 Google API 延迟。

## 下载

[查看公开预览版和所有下载](https://github.com/simple0926/antigravity-proxy-assistant/releases/tag/v0.1.0-preview.1)

| 平台 | 下载 |
| --- | --- |
| macOS 13 及以上 · Apple 芯片（ARM64） | [Apple 芯片版 · DMG](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v0.1.0-preview.1/AntigravityProxyAssistant-macOS-Apple-Silicon-arm64-1.8.2.dmg) |
| macOS 13 及以上 · Intel 处理器 | [Intel 芯片版 · DMG](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v0.1.0-preview.1/AntigravityProxyAssistant-macOS-Intel-x64-1.8.2.dmg) |
| Windows 10 / 11 · Intel 和 AMD | [Windows x64 · EXE](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v0.1.0-preview.1/AntigravityProxyAssistant-Windows-x64.exe) |
| Windows on ARM | [Windows ARM64 · EXE](https://github.com/simple0926/antigravity-proxy-assistant/releases/download/v0.1.0-preview.1/AntigravityProxyAssistant-Windows-arm64.exe) |

[跳到使用说明和操作截图](#使用说明)

两个 macOS DMG 均通过挂载、芯片架构和签名完整性检查。应用采用临时签名，尚未通过 Apple 公证。Windows 两个安装包均已通过打包检查，程序未签名，Windows 真机运行待验证。

## 使用说明

### 首次打开

1. 从上方下载区选择对应版本。Mac 可打开「苹果菜单 → 关于本机」，「芯片」显示 Apple 就选 ARM64 版，「处理器」显示 Intel 就选 x64 版。Windows 的 Intel 或 AMD 电脑选择 x64 EXE，Windows on ARM 选择 ARM64 EXE。 [Apple 官方说明](https://support.apple.com/zh-cn/116943)
2. 安装 Antigravity 桌面版和官方 Antigravity CLI（`agy`），并使用同一 Google 账号登录。启动平时使用的代理客户端。 [Google 官方安装说明](https://antigravity.google/docs/getting-started?tab=cli)
3. macOS 双击打开 DMG，把 `Antigravity 代理助手.app` 拖到「应用程序」，再从「应用程序」打开。Windows 下载后直接双击对应的 EXE，即可运行。助手会检查代理并验证节点，随后尝试打开 Antigravity。macOS 应用采用临时签名，尚未通过 Apple 公证。 [Apple 关于打开下载应用的说明](https://support.apple.com/zh-cn/102445)

![macOS 助手正在验证备用节点](./macos-start.png)

*操作截图来自 macOS 界面，使用演示数据。*

如果 Antigravity 已经打开，助手会显示已打开并激活现有窗口。需要让助手接管这次会话时，先保存工作并正常退出 Antigravity，然后从代理助手打开一次。接入后，运行期间换节点由助手处理。

### 查看节点和状态

- **macOS**：点击菜单栏的白色 Antigravity 标志，选「查看检测详情」。在窗口展开「节点来源」，可以检查系统出口和备用入口。
- **Windows**：在系统托盘悬停查看延迟，右键选「查看代理状态」。如果图标收起，可点击任务栏的托盘展开箭头。需要补充入口时，在助手窗口点「代理设置」。

![macOS 检测详情，节点来源和延迟列](./macos-node-settings.png)

Google API 列显示连通性延迟。Gemini 列显示模型验证结果。运行中出现连续连通性故障或检测到新地区拒绝时，助手会自动验证备用节点。切换后，新的请求沿用同一个本地代理端口。

![macOS 菜单栏四色状态示例](./macos-menu-states.png)

绿色为 300 ms 及以下，黄色为 301–900 ms，红色为 900 ms 以上。灰色表示应用关闭、未连通或尚在检测。Windows 在托盘悬停可看到毫秒数。

### 只有一个出口时

如果节点列表只有「当前系统出口」，助手可以检查这个出口。自动切换还需要多个独立代理入口，或支持读取和切换的本机代理控制组。开启系统代理本身只提供当前入口。

代理软件提供独立监听端口时，可在 macOS 的「节点来源」或 Windows 的「代理设置」里每行填一个入口。以下是格式示例，端口以你自己的代理软件为准。

```text
备用节点 A | http://127.0.0.1:7891
备用节点 B | http://127.0.0.1:7892
```

如果代理客户端提供 Clash / Mihomo 兼容控制 API，可填写本机控制接口。助手只有在确认控制组承载 Google 请求后，才会尝试切换。共享控制组的切换也会影响使用该组的其他应用。单入口、登录问题和模型额度限制会在助手的状态中显示。
