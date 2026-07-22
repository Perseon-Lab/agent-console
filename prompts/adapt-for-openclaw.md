# Adapter Prompt: Adapt Agent Console for OpenClaw

Paste this prompt into Claude Code, Codex, OpenClaw, or another coding agent while working inside the Agent Console repository.

```text
You are adapting Agent Console from its default Hermes-first runtime to an OpenClaw runtime. Treat this as a surgical runtime adapter task, not a UI redesign.

Repository context:
- Agent Console is a lightweight single-agent mission-control surface.
- The current repo is Hermes-first out of the box.
- The public package should remain portable by adding a minimal OpenClaw adapter path.
- The existing UI design, page structure, panel layout, labels, mobile behavior, and PWA shell must be preserved.

Goal:
Replace Hermes-specific profile/runtime calls with the smallest safe OpenClaw adapter needed for Agent Console to operate against an OpenClaw gateway or local OpenClaw workflow.

Required steps:
1. Read the user-facing docs first.
   - Read `README.md`, `SECURITY.md`, `.env.example`, `docs/README.md`, `docs/tailscale-setup.md`, and `prompts/README.md`.
   - Treat files in `docs/` as general docs/user guides and files in `prompts/` as copy/paste prompts for specific agent tasks.
   - If your adapted console will be opened from another device, keep Tailscale/private access as the default and do not expose it publicly without explicit user approval.

2. Inspect and coordinate before editing.
   - Run `git status --short` first and preserve any existing user changes.
   - Read the README and main app entrypoint.
   - Find Hermes-specific runtime/profile code: profile URL parsing, `.hermes` profile reads, gateway chat calls, sessions database reads, cron/skills panels, env loading, and health/config responses.
   - Make a small implementation plan before changing code.

3. Preserve Agent Console design.
   - Do not redesign the interface.
   - Do not change the existing CSS, layout, panel hierarchy, animations, or mobile/PWA structure except where a tiny runtime label must change.
   - Keep the same single-agent operating-surface concept.
   - Keep existing frontend request/response contracts where practical.

4. Add a minimal OpenClaw adapter boundary.
   - Keep Hermes as the default runtime unless the user explicitly sets an OpenClaw runtime option.
   - Add a selector such as `AGENT_CONSOLE_RUNTIME=openclaw` or a similarly clear env var that matches existing project conventions.
   - Implement a small adapter layer, for example `HermesAdapter` and `OpenClawAdapter`, or concise functions that fit the repo style.
   - For OpenClaw chat, prefer the documented local gateway/API path available in the environment. Common patterns may include an OpenAI-compatible local gateway endpoint, an `openclaw` CLI command, or a configured OpenClaw service. Inspect the machine/repo docs instead of guessing.
   - Keep all OpenClaw credentials/config usage server-side.

5. Translate Hermes assumptions to OpenClaw safely.
   - Profile/config endpoint: return safe OpenClaw metadata only, such as runtime name, configured endpoint presence, model/agent label if non-secret, and availability status.
   - Chat endpoint: route chat through OpenClaw while preserving the JSON shape expected by the existing frontend.
   - Streaming: if OpenClaw streaming is available, adapt it to the existing stream contract. If not, provide a safe non-streaming fallback or an explicit unavailable response without breaking the page.
   - Sessions/logs: do not expose raw OpenClaw logs or private histories. If a safe read-only session source is not available, return `available: false` with a clear reason.
   - Jobs/tools/skills: only map them if OpenClaw has a safe, read-only equivalent. Otherwise leave the panels as graceful unavailable states.
   - Health endpoint: expose booleans/status strings only, never secrets.

6. Security and privacy rules.
   - Never expose private keys, bearer tokens, `.env` values, OpenClaw config secrets, raw gateway logs, shell history, prompt history, private agent memory, customer data, or internal files in browser responses.
   - Redact anything matching `KEY`, `TOKEN`, `SECRET`, `PASSWORD`, `CREDENTIAL`, `AUTH`, `COOKIE`, or bearer-style strings.
   - Keep filesystem, job, session, and automation surfaces read-only by default.
   - Do not add write/delete/run controls unless explicitly requested and guarded by confirmation.

7. Keep the package Hermes-first but portable.
   - Existing Hermes behavior must remain intact.
   - OpenClaw support should be opt-in and isolated.
   - Avoid broad rewrites and heavy dependencies.
   - Add concise README documentation explaining the OpenClaw env vars, gateway/CLI assumptions, and verification steps.
   - Use placeholders for machine-specific paths and endpoints; do not commit private local config.

8. Verify with real commands.
   - Run the repo's syntax/build checks. For the Python single-file version, run `python3 -m py_compile agent_console.py`.
   - Start Agent Console locally if possible.
   - Use `curl` to verify `/health` and `/agent-config`.
   - If an OpenClaw gateway/CLI is available, send a minimal chat request through the adapted endpoint.
   - If OpenClaw is not available on this machine, verify that `AGENT_CONSOLE_RUNTIME=openclaw` produces safe unavailable/degraded responses and document the blocker.
   - Run `git diff --stat` and inspect the diff before finishing.

Acceptance criteria:
- The UI design is unchanged.
- Hermes remains the default working runtime.
- OpenClaw can be selected through explicit configuration.
- OpenClaw-specific code is isolated in a minimal adapter boundary.
- Browser responses contain only safe metadata and never raw secrets, logs, or memory.
- Missing OpenClaw config degrades gracefully.
- README or adapter docs explain how to enable and verify the OpenClaw adapter.
- Final response includes the real verification commands and outputs.
```
