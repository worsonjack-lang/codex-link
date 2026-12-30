# Contributing / 参与项目

Please start with a reproducible issue or a documentation correction. English and Chinese are welcome. Check [security reporting](SECURITY.md) first. Review the [scope of the desktop MIT license](LICENSE) before contributing. Only submit material you have permission to contribute.

欢迎用中文或英文反馈。请先说明客户端版本、系统、代理模式、操作和实际现象。不要附真实地址或账号信息。提交前请核对[桌面源码的授权范围](LICENSE)，只提交有权贡献的材料。

## Local checks

From the repository root, follow [setup](README.md#build-and-test). Swift tests use a simulated launcher and bounded local helper processes. Windows tests include loopback proxy requests. Neither suite exercises a real desktop session. The .NET SDK may download targeting and runtime packs.

On an Apple Silicon Mac run the following in a fresh checkout. The scripts replace generated build outputs. Windows packaging refuses to overwrite its ZIP.

```bash
bash Scripts/test.sh
bash Scripts/package.sh
bash Windows/package.sh
(cd Dist && shasum -a 256 -c SHA256SUMS && shasum -a 256 -c SHA256SUMS.windows)
```

For Windows-only development, use the PowerShell commands in the README. Run the published EXE on Windows before promoting a preview. Use an empty test session and no real secrets.

## Release checklist

1. Check both languages and record the exact source revision, toolchain, OS, client version and architecture. Test no proxy, unreachable proxy, proxy change during confirmation, cancel, approved restart, hidden window and tray timeout. Verify cancel leaves the client running.
2. Assign a new version/build. Align Info.plist, Scripts/common.sh, project versions, probe user agents, test reports, package scripts, ZIP names and badges. Keep platform tags separate, e.g. vX.Y.Z and vX.Y.Z-windows.N.
3. Build fresh, inspect archives and bundled notices. Check macOS signatures and notarization separately, and Windows Get-AuthenticodeSignature. Record gaps in the release notes. Keep experimental builds labeled preview.
4. With maintainer approval, publish new assets and SHA-256 files under a new tag. Never replace old assets. Download and verify each ZIP against its digest. Append verified hashes to the root SHA256SUMS, update both READMEs and CHANGELOG, then test both direct downloads while signed out.
