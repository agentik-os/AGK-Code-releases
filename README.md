# AGK Code

Ask your coding agent for a change, add a detail while it works and review the result beside the conversation. Your project stays on the machine you choose.

**[Mac · Apple silicon](https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-mac-arm64.pkg)**　 **[Windows · x64](https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-win-x64.exe)**　 [What changed in 0.1.17](https://github.com/agentik-os/AGK-Code-releases/releases/tag/v0.1.17)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agk-code-dark.gif">
  <img src="assets/agk-code-light.gif" width="1088" alt="An example AGK Code conversation adds a keyboard shortcut, keeps the tab position and checks both platforms">
</picture>

_Sample project with simulated replies in the AGK Code interface._

## Install from a terminal

Choose one command. It downloads version **0.1.17**, checks its SHA-256 digest and starts the installer. Close any running copy of AGK Code first.

The Mac app is locally signed. The package lacks a Developer ID signature and Apple notarization. The Windows installer is unsigned. Your device may block installation. Follow your organization’s software policy.

### Mac · Terminal

```sh
p="$(mktemp -d)/AGK-Code.pkg" && curl -fsSL https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-mac-arm64.pkg -o "$p" && echo "a8fd517fbdefd77aaf6f0da4d85f8f2ef92914e65dbcec8270e59798e72d6380  $p" | shasum -a 256 -c - && /usr/sbin/installer -pkg "$p" -target CurrentUserHomeDirectory
```

Open **AGK Code** in your home Applications folder. When upgrading, keep the same profile and replace any older Dock shortcut.

### Windows · PowerShell

```powershell
$p = Join-Path $env:TEMP "AGK-Code-$([guid]::NewGuid()).exe"; Invoke-WebRequest -UseBasicParsing -ErrorAction Stop 'https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/AGK-Code-0.1.17-win-x64.exe' -OutFile $p; if ((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash -ne '4588f3130dbfa3e77d5ad932de70118db53b73e6c0c1780448f2b567692b302b') { throw 'Installer checksum mismatch' }; Start-Process -FilePath $p
```

Open **AGK Code** from the Start menu.

## Start a session

Sign in with **Agentik OS**. If you already use AGK Code, choose the account with the same verified email address. You can also use Google. To join a team, use the address on your invitation.

1. Open a project folder you control.
2. Open **Settings → Providers** and connect a supported agent, such as Codex or Claude Code. Your provider’s terms and usage limits apply.
3. Ask a question about the project. When you request a change, review its diff and test results before you ship it.

[All versions](https://github.com/agentik-os/AGK-Code-releases/releases) · [Checksums](https://github.com/agentik-os/AGK-Code-releases/releases/download/v0.1.17/SHA256SUMS) · [Agentik OS](https://agentik-os.com) · [AGK WORK](https://work.agentik-os.com)

This repository contains downloads and documentation. The application source is private. GitHub’s automatic source archives contain only this distribution repository.

AGK Code is based on T3 Code by T3 Tools Inc. See the [MIT notice](LICENSE) and [third-party notices](third-party-licenses/).
