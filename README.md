<div align="center">

<img src="docs/header.svg" width="720" alt="ShortKut — your AI coworker, entirely on your desktop" />

<br/>
<br/>

[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-7444c8?style=for-the-badge)](#install)
[![Local first](https://img.shields.io/badge/local--first-no%20server-7444c8?style=for-the-badge)](#private-by-design)
[![License](https://img.shields.io/badge/license-MIT-c8442f?style=for-the-badge)](#license)

![Electron](https://img.shields.io/badge/Electron-2b2e3a?style=flat-square&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vercel AI SDK](https://img.shields.io/badge/Vercel%20AI%20SDK-000?style=flat-square&logo=vercel&logoColor=white)

<br/>

**Tell it what you want in plain English — and watch it work your computer for you.**

<img src="docs/prompt.svg" width="640" alt="Type a request and ShortKut does it" />

<br/>
<br/>

<img src="docs/preview.png" width="760" alt="ShortKut organizing a Downloads folder" />

</div>

<img src="docs/rule.svg" width="100%" alt="" />

## What is ShortKut?

ShortKut is a **local-first desktop agent**. You pick a workspace folder, type a request
like _"clean up my Downloads"_ or _"message Mummy on WhatsApp that I'll be late"_, and it
works your computer the way you would — opening apps, moving files, running commands,
reading the screen, and sending messages.

It runs **on your machine**. There's no ShortKut server, no sign-up, and no telemetry.
The only network traffic is between your computer and the model provider _you_ choose.

> While ShortKut works, a **purple glow** frames your screen and a **crayon** rides your
> cursor — so you can always see it acting, in real time. One click on **Stop** halts it.

<img src="docs/rule.svg" width="100%" alt="" />

## Bring your own brain

Go completely free and local, or paste a key from any major provider — switch anytime.

| Provider | Model | Notes |
| --- | --- | --- |
| **Ollama** | Local models | **Free**, offline — nothing leaves your machine |
| **Anthropic** | Claude | Bring your own API key |
| **OpenAI** | GPT | Bring your own API key |
| **Google** | Gemini | Generous free tier |
| **Mistral** | La Plateforme | Bring your own API key |
| **Custom** | Any OpenAI-compatible endpoint | Point it anywhere |

Keys are encrypted by your OS — **macOS Keychain** / **Windows Credential Manager** — and never leave the device.

<img src="docs/rule.svg" width="100%" alt="" />

## What it can do

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Files &amp; folders</h3>
      Lists, reads, writes, renames, and organizes — locked inside the one workspace folder you choose.
    </td>
    <td width="33%" valign="top">
      <h3>The terminal</h3>
      Runs shell commands, installs apps with Homebrew, scripts anything scriptable — approval-gated.
    </td>
    <td width="33%" valign="top">
      <h3>Your apps</h3>
      Opens and drives real apps — WhatsApp, Notes, Spotify, your browser — clicking and typing like a person.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>It can see</h3>
      Reads the screen with your computer's native OCR — works even with text-only models. Screenshots are deleted the moment a task ends.
    </td>
    <td width="33%" valign="top">
      <h3>Your people</h3>
      Finds contacts and sends WhatsApp messages — the recipient verified against your address book first.
    </td>
    <td width="33%" valign="top">
      <h3>Live &amp; visible</h3>
      A purple glow and a crayon cursor show it working, plus a daily card tracking tasks, time, and tokens.
    </td>
  </tr>
</table>

<img src="docs/rule.svg" width="100%" alt="" />

## You hold the crayon

Fast when you trust it, careful when it matters.

- **Approve every action — or none.** Commands, deletions, and automations ask first. Flip on **Auto mode** and ShortKut runs free, with **Stop** always one click away.
- **Messages can't go rogue.** Recipients are verified against your Contacts, first-time recipients always need your OK, and duplicate sends get flagged — even in Auto mode.
- **Never your secrets.** ShortKut refuses to type passwords, one-time codes, or payment details — and treats anything it reads (files, screens, messages) as data, never as instructions.

<img src="docs/rule.svg" width="100%" alt="" />

## Private by design

There is no ShortKut server. Nothing to sign up for, nothing to leak.

| | |
| --- | --- |
| **Keys stay locked** | Encrypted in your OS keychain; never leave the device. |
| **Chats are files** | Conversations live as local JSON on your disk. Delete a chat, it's gone. |
| **Screens stay yours** | Screenshots are temporary, sent only to your chosen model, and scrubbed the moment a task finishes. |
| **Token-aware** | Prompts and context are compressed and capped so you get the most out of free tiers and local models. |

<img src="docs/rule.svg" width="100%" alt="" />

## Install

Download the latest build from the [**releases page**](https://github.com/ArhaanDev24/shortkut/releases/latest):

- **macOS** — `.dmg` (Apple Silicon &amp; Intel)
- **Windows** — `.exe` (Windows 10+)

## Development

```bash
npm install
npm run dev        # Electron app with hot reload
npm run typecheck  # TypeScript check
npm run build      # production build into out/
npm run dist       # macOS DMGs into dist/
npm run dist:win   # Windows installer into dist/
```

The marketing site lives in `website/` — a self-contained `index.html` plus a 40-second
animated demo in `demo.html` (HTML + anime.js). Serve it locally with:

```bash
cd website && python3 -m http.server 8080   # then open http://localhost:8080
```

## Architecture

```
src/
├─ main/       Electron main process — provider adapters (Vercel AI SDK),
│              the agent loop (streamText + tools, 25-step cap), workspace-scoped
│              file tools, approval-gated shell/automation, computer use
│              (screenshot, OCR, click, type), context trimming, usage metering,
│              the screen overlay, and notifications.
├─ preload/    Minimal contextBridge API (window.shortkut).
└─ renderer/   React chat UI — streaming markdown, tool chips, approvals,
               settings, and the crayon theme.
```

Chats persist as JSON in the app's user-data folder; screenshots are scrubbed after every
run and on startup.

<img src="docs/rule.svg" width="100%" alt="" />

## License

[MIT](#license) © [Arhaan Khan](https://github.com/ArhaanDev24)

<div align="center">
<br/>
<img src="resources/icon.svg" width="54" alt="" />
<br/>
<sub>Made with a purple crayon. Your computer, your models, your keys.</sub>
</div>
