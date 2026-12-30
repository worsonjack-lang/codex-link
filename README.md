**English** · [简体中文](README_zh-CN.md)

<p align="center"><img src="Resources/AppIcon.png" width="96" alt="Codex Link"></p>
<h1 align="center">Codex Link</h1>

**Switched proxies and ChatGPT desktop stopped connecting?** Codex Link checks the new route and helps you reopen ChatGPT with the current proxy.

[![macOS 1.2.3](https://img.shields.io/badge/macOS-1.2.3-16675f)](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.3)
[![Windows preview](https://img.shields.io/badge/Windows-1.2.3--windows.1%20preview-235291)](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.3-windows.1)
[![Desktop source · MIT](https://img.shields.io/badge/desktop%20source-MIT-16675f)](LICENSE)
[![Release downloads](https://img.shields.io/github/downloads/worsonjack-lang/codex-link/total)](https://github.com/worsonjack-lang/codex-link/releases)

| Download ZIP | Requirements | Signing |
| --- | --- | --- |
| [**macOS · Apple Silicon**](https://github.com/worsonjack-lang/codex-link/releases/download/v1.2.3/CodexLink-1.2.3-build6.app.zip) | macOS 13+ | Ad hoc, no Apple notarization |
| [**Windows · x64**](https://github.com/worsonjack-lang/codex-link/releases/download/v1.2.3-windows.1/CodexLink-1.2.3-windows.1-x64.zip) | Windows 10 1809+ / 11 | Unsigned preview |

[SHA-256](SHA256SUMS) · [All releases](https://github.com/worsonjack-lang/codex-link/releases) · [Report an issue](https://github.com/worsonjack-lang/codex-link/issues/new/choose)

The ZIPs above are 1.2.3 builds. The extra restart warning and stricter proxy and launch checks are in the 1.2.4 source only. [Known limitations](SECURITY.md)

**Save drafts and let active tasks finish first.** Enable a manual HTTP proxy in system settings, then open Codex Link. Choose **保留当前会话** (keep session) to cancel a restart.

## Set up and connect

Install a compatible ChatGPT desktop client first. The UI is in Simplified Chinese. The Mac build looks for `/Applications/ChatGPT.app` with bundle ID `com.openai.codex`. Windows looks for `ChatGPT.exe`. Codex Link checks a Codex endpoint and offers a web shortcut. It does not launch a separate Codex.app or configure the CLI.

1. **Mac** — Unzip and drag Codex Link.app to Applications. **Windows** — Extract the folder and run CodexLink.exe as a standard user. The runtime is included. Open the official ChatGPT app once first. Store app launch, window handling and tray behavior still need testing on Windows. [Windows notes in Chinese](Windows/README-WINDOWS.md)
2. If Gatekeeper or SmartScreen warns you, check the source and checksum. Stop if unsure, or review and build the source. Leave OS protections enabled.
3. The check starts automatically. If it passes, Codex Link tries to start ChatGPT or bring a matching instance forward. The helper exits after detecting a foreground window.

**macOS 1.2.4 candidate** · The proxy check passed and Codex Link brought an existing ChatGPT window to the foreground without restarting it. This does not verify login or model availability. The proxy address is masked and the last frame is held for readability.

<p align="center"><img src="docs/connect.gif" width="390" alt="Proxy check and window recovery · 代理检查与窗口恢复"></p>

<details>
<summary>Troubleshooting demo · ChatGPT installation not found</summary>

**Codex Link 1.2.3 on macOS** · In this isolated run, the app could not access the ChatGPT install directory. The screenshot shows the warning. The GIF shows a click on **重新连接** (retry) with the directory still unavailable.

<p align="center">
  <img src="docs/mac.png" width="42%" alt="ChatGPT not found · 未找到 ChatGPT">
  <img src="docs/retry.gif" width="42%" alt="Retry installation check · 重新检查安装位置">
</p>

</details>

## Why a restart may help

Your browser can be back online while ChatGPT still has its old startup environment. Codex Link reads the system proxy and sets `HTTP_PROXY`, `HTTPS_PROXY`, `NODE_USE_ENV_PROXY=1` and a loopback `NO_PROXY` list for a new launch. It leaves global settings and node selection alone. Client versions may handle these variables differently.

- **macOS** compares startup settings locally with `ps eww`. After approval it rechecks the process and proxy before sending SIGTERM. Unsaved input can be lost.
- **Windows** does not inspect private environments of other processes. A prompt for an existing instance means its settings may be unknown. After approval it requests a normal close. If ChatGPT stays in the tray, quit it manually after the timeout.
- **确认重启** means restart. Codex Link cannot back up drafts or detect unfinished tasks. Choose **保留当前会话** if unsure.

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| No proxy found | Use an HTTP proxy host and port. The HTTPS destination mapping takes priority. PAC, SOCKS or TUN alone will not work. Windows also skips profiles with a PAC URL. Keep credentials out of host fields. |
| Probe failed | Check the proxy port and click **重新连接**. Captive portals, redirects and endpoint changes can cause failures. |
| Probe passed but chats fail | Check sign-in and requests inside ChatGPT. **打开网页版** opens Codex in your browser for comparison. |
| No window | Try **重新显示窗口** or switch desktops. Windows smaller than 480 × 320 may be ignored. **直接退出** closes only the helper. |

## Network and privacy

The helper sends a GET through the proxy to `https://chatgpt.com/backend-api/codex/models` without account tokens or cookies and declines redirects. Only HTTP 401 counts as reachable. This tells you nothing about sign-in or model availability. Some failures trigger a TCP port check and possibly a second request through the proxy to `https://www.gstatic.com/generate_204`. That site can also be blocked. The optional web button opens `https://chatgpt.com/codex` in your browser, which may already be signed in.

The desktop code does not parse conversations, capture screens, send analytics or check for updates. Proxies and destinations can observe connection metadata. Mac process checks briefly handle arguments and environment data that may include secrets. Proxy addresses appear in the UI and may be visible in local process arguments. Redact screenshots. [Security notes](SECURITY.md)

## Verify the ZIP

Run in the download folder. Compare with [SHA256SUMS](SHA256SUMS). A matching digest checks file integrity only.

```sh
shasum -a 256 CodexLink-1.2.3-build6.app.zip
```

```powershell
Get-FileHash .\CodexLink-1.2.3-windows.1-x64.zip -Algorithm SHA256
```

## Build and test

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

See the [contribution and release guide](CONTRIBUTING.md) and [changelog](CHANGELOG.md). The original desktop source, tests and build scripts owned by worsonjack-lang are under the [MIT License](LICENSE). See the [scope of the license](NOTICE). The skill, artwork, recordings and third-party materials are excluded. See [Windows dependency notices](Windows/THIRD-PARTY-NOTICES.txt).

The [cloud archive skill](https://github.com/worsonjack-lang/codex-cloud-archive) is separate. It uses account credentials and can delete cloud conversations. Neither desktop build includes it.

**Independent third-party utility. Not affiliated with or endorsed by OpenAI.**
