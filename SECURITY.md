# Security / 安全反馈

For sensitive reports, open the repository’s Security tab and use **Report a vulnerability** if available. If unavailable, open a ticket asking for a private channel with **no technical details**. Never include credentials, account identifiers, chat text, proxy URLs, environment dumps or unredacted screenshots. Share affected build, impact and minimal steps with synthetic inputs privately. No response deadline or backport policy has been established.

涉及安全问题时，请优先使用仓库 Security 页的私密报告入口。若无入口，只公开请求建立私下联系，不披露漏洞细节。请用模拟数据私下说明平台、版本、影响和复现步骤。不要提供账号、令牌、聊天、代理地址、环境变量或原始截图。

## Desktop trust boundaries

- Use a trusted proxy and official ChatGPT installation. Path, process and window checks do not verify the publisher’s signature. On Windows, check App Paths and any CODEXLINK_CHATGPT_EXE override before running. The published Windows preview can select an unintended executable or misattribute a concurrent launch. The unreleased source restricts paths and tracks a launched process by PID and creation time. A file named ChatGPT.exe can still be untrusted. If you cannot verify the installation, cancel the restart.
- Released macOS 1.2.3 accepts a raw host field. Never put credentials in it. The host filter and stronger save warning in source are unreleased. Local arguments, inherited environments and proxy labels may be sensitive.
- A restart can interrupt work. Save first or cancel. No draft backup is made. Review [the network behavior](README.md#network-and-privacy) before running.
- [Published ZIP digests](SHA256SUMS) do not authenticate the publisher. Do not disable system protections. Local builds differ from release assets.

The separate [Codex Cloud Archive scripts](https://github.com/worsonjack-lang/codex-cloud-archive) read local Codex credentials, contact cloud services and can permanently delete conversations. Treat review snapshots as private. Do not attach them to reports. These scripts are outside the desktop build.
