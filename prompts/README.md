# Agent Console prompts

This folder contains actual prompts users can paste into an AI coding agent to do specific Agent Console tasks.

Use prompts when you want an agent to act. Use [`../docs`](../docs/) when you want general documentation or user guides.

## Install prompts

Run these in order when a user wants an AI agent to install Agent Console for them:

1. [`01-understand-agent-console.md`](01-understand-agent-console.md) — understand the repo, runtime and target machine before changing anything.
2. [`02-install-tailscale.md`](02-install-tailscale.md) — install or verify Tailscale/private access.
3. [`03-clone-and-configure.md`](03-clone-and-configure.md) — clone the repo, create `.env` and install the minimal Python dependency.
4. [`04-run-local-dashboard.md`](04-run-local-dashboard.md) — run locally and verify `/health` and `/agent-config`.
5. [`05-verify-private-access.md`](05-verify-private-access.md) — open the dashboard over Tailscale and report the private URL.
6. [`06-harden-and-handoff.md`](06-harden-and-handoff.md) — confirm the setup, document start/stop commands and list remaining work.

## Adapter prompts

Use these when a user wants to adapt Agent Console away from the default Hermes runtime:

- [`adapt-for-claude.md`](adapt-for-claude.md) — adapt Agent Console to a Claude API or Claude CLI workflow.
- [`adapt-for-openclaw.md`](adapt-for-openclaw.md) — adapt Agent Console to an OpenClaw gateway or local OpenClaw workflow.
- [`adapt-for-custom-agent-runtime.md`](adapt-for-custom-agent-runtime.md) — adapt Agent Console to another local or hosted agent runtime.

## Safety rule

Prompts should tell agents exactly what to do, what to verify and what to report back. They should not be vague documentation. Keep public exposure, secrets and destructive operations behind explicit user approval.
