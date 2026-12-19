<p align="center">
  <img src="public/logo.png" alt="SoyaOS" width="120" height="120" />
</p>

# studio

**SoyaOS Studio** — the control-plane web UI shipped *inside* the main
`soya` binary via `go:embed`.

> If you are a user, you don't install Studio. You run `soya start` and
> open <http://localhost:7474/>. The binary embeds a pre-built copy of
> the `dist/` folder from this repo.

## Stack

- [Vite](https://vitejs.dev) for builds (no SSR — pure static SPA).
- [React 19](https://react.dev) with `react-router-dom` v7 (`BrowserRouter`).
- [Tailwind CSS](https://tailwindcss.com) with the SoyaOS warm palette.
- [react-markdown](https://github.com/remarkjs/react-markdown) +
  [remark-gfm](https://github.com/remarkjs/remark-gfm) for chat bubbles.
- [Bun](https://bun.sh) 1.4.5 for install, dev, lint, build and preview. Scripts use `bun --bun` to avoid an implicit Node.js dependency.

## Pages

| Route      | What it does                                                  | Wired to                                            |
| ---------- | ------------------------------------------------------------- | --------------------------------------------------- |
| `/`        | Version / edition / agents / BYOK stats + quick links          | `GET /healthz?format=json`, `GET /v1/models`         |
| `/chat`    | OpenAI-compat chat with SSE streaming, markdown, token counts | `POST /v1/chat/completions` (`stream: true`)        |
| `/agents`  | Registered agents with one-click "try in chat"                | `GET /control/v0/agents` (fallback `GET /v1/agents`)|
| `/keys`    | API key CRUD UI (demo state only, server endpoint pending)    | mock (planned `/control/v0/auth/keys`)              |
| `/trace`   | Recent inference traces (mock, real source: SoyaScope)        | mock (planned `/control/v0/scope/recent`)           |

## Local dev

```bash
bun install --frozen-lockfile
bun run dev          # http://localhost:5173

# build for production
bun run build        # writes dist/
```

`bun run dev` proxies `/v1`, `/control` and `/healthz` to
`http://127.0.0.1:7474`, so you can run a SoyaOS binary alongside Vite
and the SPA will talk to it directly with no CORS hassle. See
`vite.config.ts`.

## 中文 Quickstart

SoyaOS Studio 是 `soya start` 启动时通过 `go:embed` 嵌入的控制台 Web UI。
本地开发使用 Bun 1.4.5。

```bash
bun install --frozen-lockfile
bun run dev
```

构建产物在 `dist/`。

## How this gets shipped

`soyaos/soyaos` ships a pre-built copy of this repo's `dist/` via Go's
`//go:embed`. Two practical consequences:

1. **`dist/` is committed.** That is the explicit trade-off: a slightly
   bigger git history in exchange for a release-self-contained binary.
   See `.gitignore` for the comment.
2. **`vite.config.ts` sets `base: "/"`.** Studio is mounted at the gateway
   root. Scripts, styles, and icons use root-relative URLs so deep links
   such as `/chat` and `/chat/` load the same assets on a page reload.
   The Go server must fall back unknown GET routes (other than `/v1/*`,
   `/control/*`, `/healthz`) to `index.html` for client-side routing to
   work.

## Deploy

Studio validates the release tag and uploads the static bundle. GitHub
runs checkout, setup-bun and upload-artifact with its managed Node 24.
The destination workflow in `soyaos/soyaos` rebuilds the tag with Bun
and opens a PR to update the embedded assets. The Go server needs no
JavaScript runtime. The protected `/studio` page belongs to Developer Portal.

## License

[MIT](./LICENSE) — © 2026 SoyaOS Contributors.
