# Agent Console

<p align="center">
  <strong>Mission Control For Your AI Agents</strong><br />
  A clean operating surface for agentic systems.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-78e2ff.svg"></a>
  <img alt="Python 3.11+" src="https://img.shields.io/badge/python-3.11%2B-55a6ff.svg">
  <img alt="No build step" src="https://img.shields.io/badge/frontend-no%20build%20step-007a62.svg">
  <img alt="PWA ready" src="https://img.shields.io/badge/PWA-ready-b46bff.svg">
  <img alt="Hermes first" src="https://img.shields.io/badge/runtime-Hermes--first-78e2ff.svg">
  <img alt="Read-only operations" src="https://img.shields.io/badge/ops-read--only%20by%20default-ffc857.svg">
  <a href="SECURITY.md"><img alt="Security: public-safe" src="https://img.shields.io/badge/security-public--safe%20surface-ff5d7d.svg"></a>
</p>

<p align="center">
  <a href="https://perseon.ai/">Perseon AI</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-you-get">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#adapter-prompts">Adapter prompts</a> ·
  <a href="#security-and-privacy">Security</a> ·
  <a href="#upgrade-path">Upgrade path</a> ·
  <a href="#need-the-full-mission-control-stack">Full stack</a>
</p>

Agent Console is a free, single-agent console from [Perseon AI](https://perseon.ai/) for builders who are tired of operating useful AI agents from scattered terminals, chat threads, logs and scripts.

It turns one selected agent into something you can actually run: profile status, runtime health, sessions, cron jobs, skills, chat, missions and optional voice controls in one focused browser surface. You keep your runtime. Agent Console gives it a presentable operating layer without making you build a dashboard first.

Agent Console is **Hermes-first out of the box**, but not meant to be locked to Hermes forever. The repo includes paste-ready adapter prompts for Claude, OpenClaw and custom agent runtimes so builders can port the runtime layer while preserving the existing Agent Console design.

## Screenshots

<p align="center">
  <img alt="Agent Console hero screenshot showing the Nereus cyan agent theme" src="screenshots/agent-console-hero.png" width="100%">
</p>

Agent Console keeps the same mission-control layout while the selected profile controls the agent name, role, avatar seed and accent color. The gallery below was captured from public-safe demo profiles with empty sessions, empty cron jobs and no private workspace content.

| Perseon green | Nereus cyan | Aria gold |
|---|---|---|
| <img alt="Agent Console Perseon CEO green color variant" src="screenshots/agent-console-ceo.png"> | <img alt="Agent Console Nereus COO cyan color variant" src="screenshots/agent-console-nereus.png"> | <img alt="Agent Console Aria assistant gold color variant" src="screenshots/agent-console-aria.png"> |

| Forge blue | Astra purple | Quill orange |
|---|---|---|
| <img alt="Agent Console Forge developer blue color variant" src="screenshots/agent-console-forge.png"> | <img alt="Agent Console Astra researcher purple color variant" src="screenshots/agent-console-astra.png"> | <img alt="Agent Console Quill content orange color variant" src="screenshots/agent-console-quill.png"> |

| Sentinel red |
|---|
| <img alt="Agent Console Sentinel reviewer red color variant" src="screenshots/agent-console-sentinel.png"> |

Screenshot safety rules live in [`screenshots/README.md`](screenshots/README.md). Do not publish screenshots with private chats, internal task names, profile secrets, customer data, hostnames, IP addresses, raw logs or paid product screens.

## Why this exists

Most agentic systems become powerful before they become presentable. They live across terminals, chat windows, logs, local scripts and half-finished dashboards.

Agent Console gives that power a cleaner front door:

> Stop running your agents from terminals and messy chats. Give them a real mission control.

Use it when you want:

- a clean single-agent operating surface
- a quick local console for a Hermes profile
- a focused browser UI your collaborators can understand
- a small Python app with no frontend build pipeline
- a repo you can understand before you customize it

## What you get

| Area | Included in Agent Console |
|---|---|
| Single-agent console | One selected Hermes profile at a time |
| Runtime/status panel | Safe profile metadata, gateway status and voice capability flags |
| Chat surface | Hermes gateway chat through `/chat` and streaming replies through `/chat-stream` |
| Mission surface | Read-only delegated mission path with dangerous shell/file-write tools disabled |
| Sessions panel | Read-only recent session summaries from the selected profile `state.db` |
| Cron panel | Read-only profile-local cron jobs from `cron/jobs.json` |
| Skills panel | Read-only skill inventory scoped to configured safe namespaces |
| Voice controls | Browser speech fallback, optional ElevenLabs TTS and optional transcription endpoints |
| PWA support | Web manifest and generated icon routes for home-screen install |
| Setup docs | Local commands, configuration notes and security boundaries |

## What this is not

Agent Console is not an agent framework, a SaaS starter kit or a broad multi-agent operations platform. You bring your agent runtime. Agent Console gives it a focused operating surface.

The free tier does not include:

- a multi-agent production plugin stack
- advanced Kanban, backlog or workflow plugins
- production deployment packaging
- commercial Full Stack templates
- private Perseon personas, memory, prompts or internal operating canon
- credentials, logs, customer data or host-specific runtime state

## Architecture

This repository is deliberately small.

```text
agent-console/
├── agent_console.py       # Python stdlib server, HTML, CSS and JS in one file
├── .env.example           # Safe local configuration template
├── README.md              # GitHub landing surface and setup guide
├── SECURITY.md            # Security and disclosure notes
├── CONTRIBUTING.md        # Small contribution guide
├── prompts/               # Paste-ready runtime adapter prompts
├── screenshots/           # Public-safe README screenshots and capture guidance
└── docs/                  # Repo surface and release guidance
```

Runtime shape:

```text
Browser
  ↓
ThreadingHTTPServer in agent_console.py
  ↓
Selected Hermes profile and local Hermes gateway
  ↓
Read-only profile artifacts, optional voice providers
```

Important implementation details:

- No frontend framework.
- No bundler.
- No database owned by this app.
- No writes to profile sessions, cron jobs or skills from the default console.
- Secrets are resolved server-side and returned only as presence/status values.
- Profile selection accepts a slug, path or URL and resolves it to the configured local profile root.

## Requirements

- Python 3.11 or newer recommended
- `requests` Python package
- A local Hermes profile and gateway if you want live chat
- Optional API keys for ElevenLabs TTS and OpenAI transcription

The app uses Python standard library HTTP primitives. `requests` is used for outbound provider calls.

## Quick start

Clone the repository and create a local config:

```bash
git clone https://github.com/Perseon-Lab/agent-console.git
cd agent-console
cp .env.example .env
python3 -m venv .venv
. .venv/bin/activate
pip install requests
```

Run locally:

```bash
AGENT_CONSOLE_HOST=127.0.0.1 AGENT_CONSOLE_PORT=4200 python3 agent_console.py
```

Open:

```text
http://127.0.0.1:4200
```

Health check:

```bash
curl -s http://127.0.0.1:4200/health
```

If you are running inside Hermes and need the gateway key loaded from your Hermes environment, run through the Hermes env loader instead:

```bash
PYTHONPATH=/path/to/hermes-agent \
HERMES_HOME=/path/to/hermes/profile \
/path/to/hermes-agent/venv/bin/python -c 'from hermes_cli.env_loader import load_hermes_dotenv; load_hermes_dotenv(); import runpy; runpy.run_path("agent_console.py", run_name="__main__")'
```

## Configuration

Start with `.env.example` and set only what your local runtime needs.

Common settings:

| Variable | Purpose | Default |
|---|---|---|
| `AGENT_CONSOLE_HOST` | Bind host | `0.0.0.0` |
| `AGENT_CONSOLE_PORT` | Bind port | `4200` |
| `AGENT_CONSOLE_PROFILE_URL` | Default profile slug, path or URL | selected local profile slug |
| `AGENT_CONSOLE_PROFILES_ROOT` | Local Hermes profiles directory | your local Hermes profiles path |
| `AGENT_CONSOLE_HERMES_API_URL` | Hermes chat completions endpoint | resolved from selected profile |
| `AGENT_CONSOLE_HERMES_API_KEY` | Optional gateway key override | unset |
| `AGENT_CONSOLE_HERMES_MODEL` | Optional model/profile override | selected profile slug |
| `AGENT_CONSOLE_CUSTOM_SKILLS_ROOT` | Safe skill inventory root | your local skills path |
| `AGENT_CONSOLE_ELEVENLABS_API_URL` | ElevenLabs API base URL | `https://api.elevenlabs.io/v1` |
| `AGENT_CONSOLE_OPENAI_TRANSCRIPTIONS_URL` | OpenAI transcription endpoint | `https://api.openai.com/v1/audio/transcriptions` |

Secrets should live in your local environment or selected Hermes profile `.env`, never in git.

## Adapter prompts

Agent Console ships Hermes-first: the default profile selection, status surfaces and chat path are built around a local Hermes profile and gateway. For the public repo, portability is handled through high-quality adapter prompts rather than pre-building every runtime integration.

Paste one of these prompts into your coding agent when you want to port the runtime layer:

- [`prompts/adapt-for-claude.md`](prompts/adapt-for-claude.md), adapt Agent Console to a Claude API or Claude CLI workflow.
- [`prompts/adapt-for-openclaw.md`](prompts/adapt-for-openclaw.md), adapt Agent Console to an OpenClaw gateway or local OpenClaw workflow.
- [`prompts/adapt-for-custom-agent-runtime.md`](prompts/adapt-for-custom-agent-runtime.md), adapt Agent Console to another local or hosted agent runtime.

The adapter prompts intentionally instruct the coding agent to preserve the existing UI design and page structure, replace only the Hermes-specific runtime/profile calls, avoid exposing private keys/logs/memory and verify the result with real commands.

## Runtime endpoints

Useful local checks:

| Endpoint | Purpose |
|---|---|
| `/health` | Basic app and provider configuration status |
| `/agent-config` | Safe selected-profile metadata and resolved runtime status |
| `/agent-sessions` | Read-only session summaries for the selected profile |
| `/agent-crons` | Read-only profile-local cron jobs |
| `/agent-skills` | Read-only safe skill inventory |
| `/site.webmanifest` | PWA manifest |

## Security and privacy

Agent Console is designed to be safe by default, but it still sits next to sensitive agent runtime data. Treat it as a local operator console unless you have added your own auth, TLS and network controls.

Security boundaries in this repo:

- Secret values are not returned to the browser.
- Config endpoints expose presence and safe metadata only.
- Sessions, cron jobs and skills are read-only surfaces.
- Mission execution disables dangerous shell and write tools by default.
- The free repo must not include private Perseon agents, internal memory, credentials, logs or customer data.

Before publishing screenshots or deploying publicly, read [`SECURITY.md`](SECURITY.md).

## Upgrade path

Agent Console is the free single-agent tier. It should feel useful on its own, not crippled.

When your work grows beyond one agent, Perseon Console is the next step: a full command center for teams, consultants and agencies that need multi-agent visibility, plugin-ready workflows, operational dashboards and a cleaner path from prototype to client-ready system.

<p align="center">
  <img alt="Perseon Console full-stack dashboard screenshot" src="screenshots/perseon-console-full-stack.png" width="100%">
</p>

Upgrade when you need a full mission control stack:

| Tier | Best for | Adds |
|---|---|---|
| Agent Console | Builders who want one agent out of the terminal and into a clean UI | Basic operating surface, status, sessions, cron jobs, skills and chat |
| Perseon Console Core | Builders who want a polished paid starting point | Broader app foundation, setup guide, branding and deployment guidance |
| Perseon Console Full Stack | Consultants, agencies and serious builders running more than one agent | Multi-agent workflows, plugin-ready patterns, deeper docs and commercial packaging |
| Perseon Console Install Sprint | Buyers who want help installing it fast | Done-with-you setup and handoff support |

**Upgrade to Perseon Console:** get the Full Stack offer through [Perseon AI](https://perseon.ai/) or join the waitlist as the paid Console tiers roll out.

## Need the full mission control stack?

Agent Console is the lightweight starting point: one agent, one browser surface, no heavy platform assumptions.

Perseon Console is for teams, consultants and agencies who need the full operating layer: shared dashboards, multi-agent workflows, plugin-ready tools, commercial packaging and a clean path from working prototype to client-ready command center.

See the live Perseon AI site for the paid stack and product path: [https://perseon.ai/](https://perseon.ai/).

## Roadmap boundaries

Good free-tier improvements:

- cleaner setup scripts
- example profile fixtures
- safer screenshot/demo mode
- better health checks
- more read-only status panels
- clearer docs for adapting to your own agent runtime

Intentionally out of scope for this free repo:

- plugin marketplace
- paid Full Stack plugin system
- write controls for cron, files or skills
- private Perseon operating data
- broad multi-agent orchestration

## Repository metadata recommendations

Use this GitHub description:

```text
A lightweight browser mission control for one Hermes agent: chat, sessions, cron jobs, skills, voice and read-only missions.
```

Use this GitHub homepage:

```text
https://perseon.ai/
```

Recommended topics:

```text
ai-agents, agent-console, mission-control, ai-dashboard, hermes, agentic-systems, python, pwa, developer-tools
```

Social preview guidance lives in [`docs/repository-surface.md`](docs/repository-surface.md).

## Contributing

Small, focused contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## License

This repository is released under the MIT License. See [`LICENSE`](LICENSE).
