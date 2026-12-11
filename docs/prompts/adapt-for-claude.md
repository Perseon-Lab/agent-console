# Adapter Prompt: Adapt Agent Console for Claude

Paste this prompt into Claude Code, Codex, or another coding agent while working inside the Agent Console repository.

```text
You are adapting Agent Console from its default Hermes-first runtime to a Claude-based runtime. Treat this as a narrow runtime adapter task, not a redesign.

Repository context:
- Agent Console is intentionally a lightweight single-page agent mission-control surface.
- The current app is Hermes-first out of the box.
- The UI is the product: preserve the existing visual design, page layout, panels, labels, interactions, mobile/PWA behavior, and overall operating-surface concept.
- Do not introduce a new framework, template system, component library, or dashboard redesign unless the repository already uses one.

Goal:
Replace Hermes-specific runtime/profile calls with a minimal Claude adapter so the same Agent Console UI can operate against a Claude workflow.

Required steps:
1. Read the user-facing docs first.
   - Read `README.md`, `SECURITY.md`, `.env.example`, `docs/README.md`, `docs/tailscale-setup.md`, and `prompts/README.md`.
   - Treat files in `docs/` as general docs/user guides and files in `prompts/` as copy/paste prompts for specific agent tasks.
   - If your adapted console will be opened from another device, keep Tailscale/private access as the default and do not expose it publicly without explicit user approval.

2. Inspect the repo before editing.
   - Run `git status --short` and do not overwrite existing user changes.
   - Read the README and the main application entrypoint.
   - Identify Hermes-specific code paths, especially profile resolution, gateway chat calls, session/history reads, cron/skill panels, env loading, and health/config endpoints.

3. Preserve the UI and design.
   - Do not change CSS, markup structure, visual hierarchy, colors, spacing, or panel layout except for tiny copy changes required to make runtime labels accurate.
   - Keep the single-agent mission-control concept intact.
   - Keep the existing route names where practical so the frontend needs minimal changes.

4. Add a minimal Claude runtime adapter.
   - Prefer a small runtime abstraction such as `RuntimeAdapter`, `HermesAdapter`, and `ClaudeAdapter`, or an equivalent minimal module/function boundary that fits the existing code style.
   - Keep Hermes as the default if the repo currently defaults to Hermes.
   - Add a clear runtime selector via environment variable, for example `AGENT_CONSOLE_RUNTIME=claude`, without breaking existing Hermes configuration.
   - For Claude chat, use the local/runtime mechanism available in the environment. Examples, depending on the repo and machine:
     - Anthropic Messages API through an explicit server-side API key, or
     - Claude CLI if the project already relies on local CLI workflows.
   - Never send API keys, raw CLI logs, private prompts, private memory, or full environment files to the browser.

5. Replace Hermes-specific assumptions carefully.
   - Profile metadata: map Hermes profile fields to safe Claude runtime metadata, such as configured model, runtime status, and adapter availability.
   - Chat: route `/chat` and/or `/chat-stream` through the Claude adapter while preserving the request/response shape expected by the frontend.
   - Sessions/logs: if Claude session history is not safely available, return `available: false` with a useful reason instead of scraping private logs.
   - Cron/jobs/skills: only adapt these if the target Claude workflow has safe equivalents. Otherwise keep the panels read-only and degrade gracefully.
   - Health/config endpoints: report presence/status booleans only. Do not expose credential values.

6. Security and privacy rules.
   - Do not expose private keys, tokens, `.env` values, local Claude config, raw logs, prompt history, agent memory, customer data, or private filesystem paths beyond safe status metadata.
   - Keep all credential use server-side.
   - Redact or omit anything that looks like a secret (`KEY`, `TOKEN`, `SECRET`, `PASSWORD`, `CREDENTIAL`, auth headers, cookies, bearer strings).
   - Keep read-only defaults for filesystem, sessions, jobs, and automations.

7. Keep the adapter minimal and portable.
   - Avoid broad rewrites.
   - Avoid adding heavy dependencies unless absolutely required.
   - Keep names and comments clear so future adapters can follow the same pattern.
   - Document the exact environment variables needed for Claude in README or a small adapter note.

8. Verify with real commands.
   - Run syntax checks for the language used by the repo, for example `python3 -m py_compile agent_console.py` if this is the Python single-file version.
   - Start the app locally if possible.
   - Hit health/config endpoints with `curl`, for example `/health` and `/agent-config`.
   - If Claude credentials/runtime are available, send a minimal chat request and confirm the UI contract is preserved.
   - If credentials/runtime are not available, verify graceful unavailable states and document exactly what could not be tested.
   - Run `git diff --stat` and review the diff before finishing.

Acceptance criteria:
- Agent Console remains visually unchanged.
- Hermes-first behavior still works unless explicitly disabled by `AGENT_CONSOLE_RUNTIME=claude`.
- Claude runtime support is isolated behind a minimal adapter boundary.
- Browser responses never include secrets, raw private logs, or private memory.
- Missing Claude runtime/config degrades gracefully.
- README or adapter docs explain how to enable the Claude adapter.
- Real verification commands were run and their outputs are reported.
```
