# Taruvi Refine Template (Refine v5)

The standard starter template for building Taruvi apps with **Refine v5 + React +
MUI + TypeScript**, pre-wired to the Taruvi providers and MCP server.

## What's included

- Refine v5 + React + TypeScript + MUI app scaffold
- All Taruvi providers configured (`data`, `storage`, `app`, `user`, `auth`,
  `accessControl`) in `src/providers/refineProviders.ts`
- Taruvi MCP + backend skill via the TaruviBase plugin (Claude Code, Codex, Kiro, VS Code)
- Two IDE-agnostic skills — **`taruvi-app-developer`** (backend, from the
  TaruviBase plugin) and **`taruvi-refine-providers`** (frontend, installed
  automatically on `npm install`)
- Claude Code subagents (`.claude/agents/`) for coordinated backend/frontend/UX
  workflows

## Getting started

```bash
npm install            # also installs the frontend agent skill (postinstall)
# One-time, for your AI agent: install the TaruviBase plugin (MCP + backend skill)
npx plugins add Taruvi-ai/taruvibase-plugin   # Claude Code: see "Working with AI agents"
# Then ask your agent: "setup taruvibase"  → writes .env (site URL + app slug)
npm run dev            # start the Refine dev server (http://localhost:5173)
```

"setup taruvibase" fills the site URL and app slug. To set them by hand, copy
`.env.example` → `.env`, then fill in (`TARUVI_API_KEY` comes from TaruviBase
Console → your app's **Settings → Connect**):

```env
TARUVI_SITE_URL=https://<tenant>.taruvibase.cloud
TARUVI_API_KEY=<your-api-key>
TARUVI_APP_SLUG=<your-app-slug>
```

Create your app and collect these values in the Taruvi Console first.

## Working with AI agents

- **Any agent/IDE:** start from [`AGENTS.md`](AGENTS.md) — shared rules, preflights,
  Refine v5 + Taruvi specifics, deployment.
- **Claude Code:** [`CLAUDE.md`](CLAUDE.md) adds a coordinator model that delegates
  to the `taruvi-backend`, `taruvi-frontend`, and `ui-ux-reviewer` subagents.
- **Design system:** [`UI_Guidelines.md`](UI_Guidelines.md) + `taruviTokens` from
  [`themeOptions.ts`](themeOptions.ts).

- **TaruviBase plugin:** install the
  [plugin](https://github.com/Taruvi-ai/taruvibase-plugin) for your agent — it
  provides the Taruvi MCP server, the `taruvi-app-developer` (backend) skill and
  `setup taruvibase`. Claude Code: `/plugin marketplace add Taruvi-ai/taruvibase-plugin`,
  then `/plugin install taruvibase@taruvibase`. If you added the Taruvi MCP by hand
  before, remove it so tools aren't loaded twice.

The frontend skill (`taruvi-refine-providers`) is fetched into `.agents/skills/` on
every `npm install` and not committed. If that ran offline, run
`npx skills add Taruvi-ai/taruvi-skills --skill taruvi-refine-providers`.

## Commands

```bash
npm run dev       # dev server
npm run build     # production build
npm run start     # serve the build
npm run deploy    # build + upload dist/ to Taruvi frontend workers
```

## Tech stack

[Refine](https://refine.dev) · React + TypeScript · MUI · Taruvi providers + MCP

## UTM Tracking

https://taruvibase.com/?utm_source=github&utm_medium=readme&utm_campaign=refine-starter-template

## License

MIT
