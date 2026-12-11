# Adapter Prompt: Adapt Agent Console for a Custom Agent Runtime

Paste this prompt into Claude Code, Codex, OpenClaw, or another coding agent when you want to port Agent Console to a runtime that is not Hermes, Claude, or OpenClaw.

```text
You are adapting Agent Console from its default Hermes-first runtime to a custom agent runtime. This is a minimal adapter task. Do not redesign the product.

Repository context:
- Agent Console is a lightweight single-agent mission-control UI.
- It is Hermes-first out of the box, but intentionally portable.
- The current design is the asset: preserve the existing visual interface, layout, panel structure, route contracts, mobile/PWA behavior, and operating-surface concept.

Goal:
Add the smallest safe adapter layer that lets Agent Console talk to the target runtime while keeping the repo Hermes-first and preserving the UI.

Before editing, define the target runtime contract:
- Runtime name:
- Local API endpoint or CLI command:
- Auth mechanism, if any:
- Chat request shape:
- Chat response shape:
- Streaming support, if any:
- Safe status/config fields that may be shown in the browser:
- Safe read-only session/history source, if any:
- Safe read-only jobs/tools/skills source, if any:

Required steps:
1. Read the user-facing docs first.
   - Read `README.md`, `SECURITY.md`, `.env.example`, `docs/README.md`, `docs/tailscale-setup.md`, and `prompts/README.md`.
   - Treat files in `docs/` as general docs/user guides and files in `prompts/` as copy/paste prompts for specific agent tasks.
   - If your adapted console will be opened from another device, keep Tailscale/private access as the default and do not expose it publicly without explicit user approval.

2. Inspect the repository and coordinate with existing work.
   - Run `git status --short` first.
   - Do not overwrite existing user changes.
   - Read the README and main application entrypoint.
   - Identify runtime-specific paths and assumptions, especially Hermes profile reads, `.env` loading, gateway calls, model names, session/history files, cron jobs, skills panels, and health/config endpoints.

3. Preserve the design and UI structure.
   - No redesigns.
   - No new design system.
   - No major frontend rewrite.
   - Do not change CSS, layout, panel hierarchy, labels, or interactions except for small runtime-neutral wording where absolutely necessary.
   - Keep Agent Console as a single-agent mission-control surface.

4. Add a minimal runtime adapter.
   - Keep Hermes as the default runtime.
   - Add an explicit selector such as `AGENT_CONSOLE_RUNTIME=custom` or `AGENT_CONSOLE_RUNTIME=<runtime-name>`.
   - Create a small adapter boundary that can answer these questions:
     - What runtime is active?
     - Is the runtime configured?
     - What safe metadata can be returned to the browser?
     - How is a chat request sent?
     - Is streaming supported?
     - Are read-only sessions/jobs/tools available?
   - Avoid broad rewrites and heavy dependencies.
   - Keep target-runtime-specific code isolated and easy to remove.

5. Adapt backend behavior safely.
   - `/agent-config` or equivalent should return only safe metadata and presence booleans.
   - `/health` should show safe runtime availability, not secret values.
   - `/chat` and/or `/chat-stream` should preserve the frontend contract while routing through the adapter.
   - If the target runtime lacks streaming, implement a graceful fallback or a clear safe unavailable response.
   - If sessions, jobs, files, tools, or memory cannot be read safely, return `available: false` with a reason instead of exposing raw private data.
   - Keep all credentials and sensitive config server-side.

6. Security and privacy requirements.
   - Do not expose API keys, tokens, passwords, `.env` values, auth headers, cookies, raw logs, shell history, prompt history, private memory, private files, customer data, or internal machine paths unless explicitly sanitized for public display.
   - Redact fields whose names contain `KEY`, `TOKEN`, `SECRET`, `PASSWORD`, `CREDENTIAL`, `AUTH`, `COOKIE`, or similar secret hints.
   - Keep file/session/job/tool surfaces read-only by default.
   - Do not add destructive or write-capable controls unless separately requested and explicitly confirmed in the UI.

7. Documentation updates.
   - Update README with a short runtime adapter section.
   - State clearly that Agent Console is Hermes-first by default and portable through adapters.
   - Document the target runtime env vars and local verification commands.
   - Use placeholders for private endpoints/paths and never commit real credentials or logs.

8. Verify with real commands.
   - Run syntax/build checks for this repo. For the Python single-file version, run `python3 -m py_compile agent_console.py`.
   - Start the app locally if possible.
   - Use `curl` to check `/health` and `/agent-config`.
   - If target runtime credentials/service are available, send a minimal chat request and confirm the response shape still works for the UI.
   - If the runtime is unavailable, test graceful unavailable states and document exactly what was not verified.
   - Run `git diff --stat` and review the final diff.

Acceptance criteria:
- Agent Console remains visually unchanged.
- Hermes remains the default runtime.
- The custom runtime is selected explicitly and isolated behind a minimal adapter.
- The browser never receives secrets, private logs, or private memory.
- Missing runtime configuration degrades gracefully.
- README documents how to enable and verify the adapter.
- Final report includes changed files and real verification output.
```
