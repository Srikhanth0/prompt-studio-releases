# Prompt Studio

Hear your voice agent before your customers do.

Prompt Studio is a free desktop app for writing, trying and testing prompts: voice agents, chat assistants, answers from documents, data extraction, writing, agents with tools, and judges. It reads Jinja, Mustache, Markdown, YAML, JSON, Python, TypeScript and JavaScript files as they are, so there is nothing to convert.

Website: https://getpromptstudio.vercel.app

## Download

The newest version is **0.1.2** (27 December 2026).

| | Needs | Download | Size |
|---|---|---|---|
| Mac | macOS 13 or newer, Apple silicon | [Prompt-Studio-mac-arm64.dmg](https://github.com/Srikhanth0/prompt-studio-releases/releases/latest/download/Prompt-Studio-mac-arm64.dmg) | 245 MB |
| Windows | Windows 10 or 11, 64-bit | [Prompt-Studio-windows-x64.exe](https://github.com/Srikhanth0/prompt-studio-releases/releases/latest/download/Prompt-Studio-windows-x64.exe) | 229 MB |

Or install it with one line. The scripts are short, read them first if you like: [install.sh](https://getpromptstudio.vercel.app/install.sh), [install.ps1](https://getpromptstudio.vercel.app/install.ps1). They check the SHA-512 of the download.

```bash
curl -fsSL https://getpromptstudio.vercel.app/install.sh | sh
```

```powershell
irm https://getpromptstudio.vercel.app/install.ps1 | iex
```

## What is in the app

| | |
|---|---|
| **Editor with Claude Code** | Your folder in a real editor. Mistakes are marked on their line, and the flow is drawn while you type. |
| **Flowboard** | Every call as a map of its stages and the ways between them. |
| **Live call** | You play the caller and the flow follows what is said. Type your side in the app, or open the page in Chrome or Edge to talk. |
| **Voice simulator** | 15 caller personas, or your own cases, play whole calls at once, with a time line per call and a comparison with an earlier run. |
| **Test cases and datasets** | Write cases, keep a good try as one, or let a model draft them. Plain code checks every reply, and a judge scores the whole answer. |
| **Repair** | A failed run becomes a proposed patch with its proof. You decide whether to apply it. |
| **Knowledge** | Every change, failure and decision kept as plain Markdown notes on your computer. |
| **Claude terminal** | Claude Code inside the app, able to ask the studio what it found. |

![A running call, with the words of the agent and the caller and the stage the call is in](docs/call.webp)

![A prompt drawn as a map, with each stage as a box and each way out as a line](docs/flow.webp)

![The results of test callers, with what passed and what failed](docs/tests.webp)

## Coming in the next version

Built and being tested. These are **not** in 0.1.2, and the next version will ask you to sign in.

- Sign in through your browser
- Separate workspaces for your own work and for each organization
- A Projects page with every folder you have opened
- Mark each finding as a real issue or not an issue
- A simpler menu and settings
- Connect your own Obsidian vault

## What leaves your computer

- Keys and tokens are masked before a prompt is shown or sent to a model.
- Prompt files are read, never run.
- You choose the model: Claude through the Claude Code on your computer, free hosted models, or an open model on your own machine. A hosted model receives the prompt you test with it.
- The app does not make phone calls. Test callers are simulated.

## The first start

The app is not signed with a paid Apple or Microsoft certificate, so your computer warns you when you open a copy that a browser downloaded.

- Mac: open it once, then go to System Settings, Privacy & Security, and press Open Anyway.
- Windows: press More info, then Run anyway.

The one-line install brings no warning, because only browsers mark a download. Installed apps update themselves, and every release lists the SHA-512 of its files in `latest-mac.yml` and `latest.yml`.

## About this repository

It holds the installers, and the app looks here for new versions. GitHub builds and tests both apps in the open: see [Actions](https://github.com/Srikhanth0/prompt-studio-releases/actions). A version is published only after both apps were installed, opened and used on a Mac and on Windows there.

Questions and bugs: use the form on the [website](https://getpromptstudio.vercel.app/#contact).
