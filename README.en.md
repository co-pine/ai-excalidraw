# AI Excalidraw

[简体中文](./README.md) | **English**

[![CI](https://github.com/co-pine/ai-excalidraw/actions/workflows/ci.yml/badge.svg)](https://github.com/co-pine/ai-excalidraw/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Bun](https://img.shields.io/badge/Bun-%E2%89%A51.0-fbf0df?logo=bun&logoColor=black)](https://bun.sh/)
[![Online Edition - 构图AI](https://img.shields.io/badge/Online%20Edition-%E6%9E%84%E5%9B%BEAI-0f766e)](https://draw.lzkz.top)

Generate hand-drawn style flowcharts, architecture diagrams, and illustrations with AI using natural language.

Pure frontend app · Direct browser connection to OpenAI-compatible APIs · Local-first storage

> [!TIP]
> **Don't want to set up self-hosting or API keys?** Try the hosted edition maintained by the author: **[构图AI (draw.lzkz.top)](https://draw.lzkz.top)** — ready to use out of the box, with 12 built-in diagram type guidelines (architecture / sequence / flowchart / ER / topology, etc.), a curated examples gallery, and a continuously updated workspace.

---

## Features

**Drawing**

- Generate Excalidraw elements from natural language descriptions
- Streaming responses with live incremental rendering on the canvas
- Select elements to ask AI for targeted edits (in-place update by `id`)

**Sessions & Tools**

- Multi-session management; each new session uses an isolated canvas
- Multi-turn conversation context (automatically strips JSON / thinking blocks from history)
- Tool calling: query canvas, delete elements, batch-update elements

**Experience**

- Shared drawing and session logic across desktop and mobile
- Chinese & English UI; dark mode follows the Excalidraw theme
- Import / export local backups (sessions, canvases, and API configuration)

---

## Open-Source vs. Hosted Edition (构图AI)

This repository is a **lightweight, self-hosted open-source edition**, suited for developers who want to host it themselves, bring their own API key, or learn how it works. If you prefer a zero-config tool for everyday diagramming, you can use the hosted edition **[构图AI](https://draw.lzkz.top)** maintained by the author:

| Comparison | Open-Source (This Repo) | Hosted Edition · [构图AI](https://draw.lzkz.top) |
|------------|-------------------------|--------------------------------------------------|
| Usage | Local dev / self-hosted static site | Open in browser and draw — no setup or API key required |
| AI Models | Bring your own OpenAI-compatible API key | Built-in tuned models on the server (free trial after sign-in) |
| Diagram Guidelines | General-purpose base prompt | Built-in **12 specialized diagram skills** (architecture / sequence / ER / topology / state machine, etc.) |
| Templates & Reference | Start from a blank canvas | Built-in [examples gallery](https://draw.lzkz.top/examples) and prompt guide — load into canvas with one click |
| Workspace Experience | Minimal lightweight editor | Revamped single-layer workspace, live drawing progress/undo, mobile drawer, and one-click export |
| Engine & Export | Excalidraw engine · local storage | Excalidraw engine · lossless PNG / SVG / `.excalidraw` export |

👉 Try it now: [Start Drawing](https://draw.lzkz.top/draw) · [Browse Examples](https://draw.lzkz.top/examples) · [Explore 12 Diagram Skills](https://draw.lzkz.top/skills)

---

## Quick Start

Requires [Bun](https://bun.sh/) >= 1.0 (recommended) or Node.js >= 18.

```bash
git clone https://github.com/co-pine/ai-excalidraw.git
cd ai-excalidraw
bun install
bun run dev
```

Open [http://localhost:5173](http://localhost:5173).

| Command | Description |
|---------|-------------|
| `bun run build` | Production build (output in `dist/`) |
| `bun run preview` | Preview the production build |
| `bun run lint` | Run ESLint checks |
| `bun run test` | Run unit tests |

---

## Configure AI API

A settings dialog appears on first launch, or you can configure via environment variables (see [`.env.example`](./.env.example)):

| Setting | Description | Example |
|---------|-------------|---------|
| API Key | API secret key | `sk-xxx` |
| Base URL | OpenAI-compatible endpoint | `https://api.openai.com/v1` |
| Model | Model name | `gpt-4o` |

**Common Compatible Providers**

| Provider | Base URL |
|----------|----------|
| OpenAI | `https://api.openai.com/v1` |
| Zhipu AI | `https://open.bigmodel.cn/api/paas/v4` |
| Alibaba DashScope | `https://dashscope.aliyuncs.com/compatible-mode/v1` |

> `VITE_*` variables are bundled into client-side assets — never commit real API keys to the repository. Settings configured in the UI are stored in browser `localStorage`.

---

## Prompt Examples

Try typing in the chat box:

- "Draw a simple flowchart: start → process → end"
- "Draw a frontend/backend architecture diagram"
- "Change the selected box to red"
- "Add a database node below the existing diagram"

---

## Tech Stack

React 19 · TypeScript · Vite 7 · Tailwind CSS v4 · [Excalidraw](https://excalidraw.com/) · Radix UI · Bun · Vitest · GitHub Actions

<details>
<summary><strong>Project Structure</strong></summary>

```
ai-excalidraw/
├── src/
│   ├── components/
│   │   ├── excalidraw/          # Editor, canvas, chat, streaming parser
│   │   │   ├── index.tsx        # Desktop / mobile layout entry
│   │   │   ├── wrapper.tsx      # Excalidraw wrapper & local canvas persistence
│   │   │   ├── chat-panel.tsx   # Desktop chat panel
│   │   │   ├── mobile-input.tsx # Mobile input & session switcher
│   │   │   ├── use-ai-draw.ts   # Shared send / tool-calling logic
│   │   │   ├── element-parser.ts
│   │   │   └── use-chat-history.ts
│   │   ├── settings-dialog.tsx  # API, language, backup
│   │   └── ui/
│   ├── lib/
│   │   ├── ai.ts                # SSE, tool calling, multi-turn history
│   │   ├── prompt.ts            # System prompt / output protocol
│   │   ├── message-content.ts   # History message sanitization
│   │   ├── storage.ts           # Debounced writes & quota handling
│   │   ├── backup.ts            # Import / export
│   │   └── i18n.ts
│   ├── App.tsx
│   └── main.tsx
├── .github/workflows/ci.yml
├── CONTRIBUTING.md
└── package.json
```

</details>

---

## Deployment

The build produces a static site that can be deployed to any static host (GitHub Pages, Cloudflare Pages, Vercel, Netlify, etc.):

```bash
bun run build
# Upload dist/
```

To preconfigure an API when self-hosting, set build-time environment variables `VITE_AI_API_KEY` / `VITE_AI_BASE_URL` / `VITE_AI_MODEL` (note that keys will be exposed to the browser).

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Before opening a PR, make sure all checks pass:

```bash
bun run lint && bun run test && bun run build
```

## License

[MIT](./LICENSE)

## Support the Author

If you find this project helpful, feel free to leave a Star, try the hosted edition **[构图AI](https://draw.lzkz.top)**, or buy the author a drink:

<img src="./assets/donate.jpg" alt="Donation QR Code" width="200" />

## Other Projects

Essential tool for content creators: [All-in-One Creator Dashboard (松果看板)](https://songguo.lzkz.top/)

<img width="1208" height="850" alt="Songguo Dashboard Homepage" src="https://github.com/user-attachments/assets/2d1b0c64-80ca-470d-9c5a-59f08a3e6bbb" />

Free Online WeChat Official Account Formatting Tool: [Free WeChat Article Editor](https://songguo.lzkz.top/tools/wechat-formatter)

<img width="1651" height="933" alt="Free Online WeChat Official Account Formatting Tool" src="https://github.com/user-attachments/assets/94c9c3d4-841a-4486-9757-4dba14ff110f" />
