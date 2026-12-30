[English](README.md) · **简体中文**

<p align="center"><img src="Resources/AppIcon.png" width="96" alt="Codex Link"></p>
<h1 align="center">Codex Link</h1>

**换了系统代理，ChatGPT 桌面端却还连不上？** Codex Link 会检查新代理能否访问目标接口，帮你用当前代理打开 ChatGPT。

[![macOS 1.2.3](https://img.shields.io/badge/macOS-1.2.3-16675f)](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.3)
[![Windows preview](https://img.shields.io/badge/Windows-1.2.3--windows.1%20preview-235291)](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.3-windows.1)
[![Desktop source · MIT](https://img.shields.io/badge/desktop%20source-MIT-16675f)](LICENSE)
[![Release downloads](https://img.shields.io/github/downloads/worsonjack-lang/codex-link/total)](https://github.com/worsonjack-lang/codex-link/releases)

| 下载 ZIP | 系统要求 | 签名状态 |
| --- | --- | --- |
| [**macOS · Apple Silicon**](https://github.com/worsonjack-lang/codex-link/releases/download/v1.2.3/CodexLink-1.2.3-build6.app.zip) | macOS 13+ | 本地 ad hoc 签名，未经 Apple 公证 |
| [**Windows · x64**](https://github.com/worsonjack-lang/codex-link/releases/download/v1.2.3-windows.1/CodexLink-1.2.3-windows.1-x64.zip) | Windows 10 1809+ / 11 | 预览版，未做 Authenticode 签名 |

[SHA-256](SHA256SUMS) · [所有版本](https://github.com/worsonjack-lang/codex-link/releases) · [反馈问题](https://github.com/worsonjack-lang/codex-link/issues/new/choose)

上方下载仍为 1.2.3 系列。重启前的保存提醒、Mac 代理地址过滤和 Windows 启动路径校验增强仅包含在 1.2.4 源码中。[已知限制](SECURITY.md)

**先保存草稿，等正在运行的任务结束。** 在代理软件里启用手动 HTTP 系统代理，打开 Codex Link，按提示操作。看到重启确认时，选「保留当前会话」可以取消。

## 安装与使用

需要已安装且兼容系统的 ChatGPT 桌面端。界面为简体中文。macOS 版匹配 `/Applications/ChatGPT.app` 和 `com.openai.codex`，Windows 版查找 `ChatGPT.exe`。程序探测 Codex 接口，也可打开 Codex 网页。没有单独启动 Codex.app 或配置 CLI 的功能。

1. **Mac** 解压，把 Codex Link.app 拖到「应用程序」。**Windows** 解压，直接运行 CodexLink.exe，无须管理员权限或另装 .NET。建议先单独打开一次官方 ChatGPT。Windows 的商店包启动、窗口与托盘行为尚待实机验收，详见 [Windows 说明](Windows/README-WINDOWS.md)。
2. 系统若提示无法验证开发者或 SmartScreen 拦截，请先核对来源与校验值。有疑问就停止，或审阅源码后自行构建。不要关闭系统保护。
3. 助手打开后自动检查。通过后，若 ChatGPT 没有运行，会尝试启动。若能确认现有实例配置匹配，会尝试显示原窗口。确认窗口回到前台后助手自动退出。

**macOS 1.2.4 候选版实录** · 代理检查通过后，助手将已运行的 ChatGPT 窗口带回前台，全程没有重启。登录和模型是否可用仍需在客户端确认。已遮挡代理地址，末帧延长以便阅读。

<p align="center"><img src="docs/connect.gif" width="390" alt="Proxy check and window recovery · 代理检查与窗口恢复"></p>

<details>
<summary>故障演示 · 找不到 ChatGPT 安装目录</summary>

**界面实录** · macOS 1.2.3 隔离测试中禁止访问 ChatGPT 安装目录。左图是安装检查失败提示，右图是点击「重新连接」再次检查，目录仍不可见。

<p align="center">
  <img src="docs/mac.png" width="42%" alt="ChatGPT not found · 未找到 ChatGPT">
  <img src="docs/retry.gif" width="42%" alt="Retry installation check · 重新检查安装位置">
</p>

</details>

## 为什么有时需要重启？

浏览器能打开网页，已运行的 ChatGPT 仍可能保留旧的启动环境。助手只读取系统代理，新启动时设置 `HTTP_PROXY`、`HTTPS_PROXY`、`NODE_USE_ENV_PROXY=1` 和本地回环例外 `NO_PROXY`。不切节点、不改全局配置。客户端是否采用这些变量取决于版本。

- **macOS** 在本机用 `ps eww` 比对启动参数。确认重启后会再次核对进程和代理，再发出 SIGTERM。未保存的输入可能丢失。
- **Windows** 不读取外部进程的私有环境。对先前打开的实例通常会请求确认，这不代表代理有误。确认后只请求正常关闭。若缩到托盘，等待超时后请自行退出再试。
- 「确认重启」不能备份草稿或判断任务是否完成。不确定时选「保留当前会话」。

## 排查问题

| 现象 | 建议 |
| --- | --- |
| 找不到代理 | 需要 HTTP 代理主机和端口，优先读 HTTPS 目标对应的设置。仅有 PAC、SOCKS 或 TUN 不够。Windows 配置了 PAC 地址也会跳过。请勿在主机字段写用户名或密码。 |
| 探测失败 | 确认代理软件在运行、端口正确，再点「重新连接」。登录页、重定向或接口响应变化都可能让探测失败。 |
| 检查通过仍不能聊天 | 在客户端检查登录和实际请求。可点「打开网页版」单独对照。 |
| 窗口没出现 | 点「重新显示窗口」或手动切换桌面。小于 480 × 320 的窗口可能被忽略。「直接退出」只关助手。 |

## 网络与隐私

助手通过代理向 `https://chatgpt.com/backend-api/codex/models` 发起不带账号令牌和 Cookie 的 GET 请求，不跟随重定向。只把 HTTP 401 当作目标可达的信号，不能证明登录、模型或会话正常。部分失败会触发 TCP 端口检查，并可能通过同一代理访问 `https://www.gstatic.com/generate_204`。对照站点也可能被阻断。「打开网页版」会调用浏览器访问 `https://chatgpt.com/codex`，浏览器有自己的登录状态。

桌面助手不解析聊天内容，不采集屏幕图像，没有内置遥测或更新检查。代理和目标站点仍可观察连接信息。Mac 比对时会在内存中短暂处理可能含敏感值的进程参数和环境。代理地址会显示在界面上，也可能出现在本机进程参数中。请勿公开未打码截图。详见[安全说明](SECURITY.md)。

## 校验下载包

在下载目录运行对应命令，逐位对照 [SHA256SUMS](SHA256SUMS)。摘要一致只能验证文件完整性。

```sh
shasum -a 256 CodexLink-1.2.3-build6.app.zip
```

```powershell
Get-FileHash .\CodexLink-1.2.3-windows.1-x64.zip -Algorithm SHA256
```

## 构建与测试

```sh
git clone https://github.com/worsonjack-lang/codex-link.git
cd codex-link
```

**macOS** · Apple Silicon + Xcode Command Line Tools (Swift / macOS SDK)

```sh
bash Scripts/test.sh
bash Scripts/build.sh  # Build/Products/Codex Link.app
```

**Windows** · .NET 10 SDK + PowerShell

```powershell
dotnet run --project Windows/tests/CodexLink.Tests -c Release
dotnet publish Windows/src/CodexLink.Windows -c Release -r win-x64 --self-contained true -o Windows/Build/win-x64
```

参见[贡献与发布指南](CONTRIBUTING.md)和[更新记录](CHANGELOG.md)。worsonjack-lang 拥有版权的桌面源码、测试和构建脚本采用 [MIT 许可证](LICENSE)，详见[授权范围](NOTICE)。技能、图标等美术素材、录制素材和第三方资源不在授权范围内。另见 [Windows 依赖声明](Windows/THIRD-PARTY-NOTICES.txt)。

[云端归档技能](https://github.com/worsonjack-lang/codex-cloud-archive)需要单独安装，会使用账号凭据并可删除云端会话。两个桌面安装包均不包含该技能。

**本项目为独立第三方工具，与 OpenAI 无官方隶属关系，未获其背书。**
