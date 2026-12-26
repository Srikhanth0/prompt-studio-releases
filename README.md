# Prompt Studio

A desktop app for writing, trying and testing prompts: voice agents, chat assistants, answers from documents, data extraction, writing, agents with tools and judges. It reads Jinja, Mustache, Markdown, YAML, JSON, Python, TypeScript and JavaScript files as they are.

Website: https://prompt-studio-six-ivory.vercel.app

This repository holds the installers. The app looks here for new versions and updates itself.

| | Needs | Download |
|---|---|---|
| Mac | macOS 13 or newer, Apple silicon | [Prompt-Studio-mac-arm64.dmg](https://github.com/Srikhanth0/prompt-studio-releases/releases/latest/download/Prompt-Studio-mac-arm64.dmg) |
| Windows | Windows 10 or 11, 64-bit | [Prompt-Studio-windows-x64.exe](https://github.com/Srikhanth0/prompt-studio-releases/releases/latest/download/Prompt-Studio-windows-x64.exe) |

## The first start

The app is not signed with a paid Apple or Microsoft certificate, so your computer warns you when you open a copy that a browser downloaded.

- Mac: open it once, then go to System Settings, Privacy & Security, and press Open Anyway.
- Windows: press More info, then Run anyway.

Or install it with one line, which brings no warning because only browsers mark a download. The scripts are short, read them first if you like: [install.sh](https://prompt-studio-six-ivory.vercel.app/install.sh), [install.ps1](https://prompt-studio-six-ivory.vercel.app/install.ps1). They check the SHA-512 of the download.

```bash
curl -fsSL https://prompt-studio-six-ivory.vercel.app/install.sh | sh
```

```powershell
irm https://prompt-studio-six-ivory.vercel.app/install.ps1 | iex
```

Every release lists the SHA-512 of its files in `latest-mac.yml` and `latest.yml`.

## Where it was built

GitHub builds and tests both apps in the open: see [Actions](https://github.com/Srikhanth0/prompt-studio-releases/actions). A version is published only after both apps were installed, opened and used on a Mac and on Windows there.
