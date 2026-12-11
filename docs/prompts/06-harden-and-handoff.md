# 06 — Harden and hand off

Copy this prompt into your AI coding agent after private access works.

```text
You are helping me finish the Agent Console setup.

Goal:
Make the setup clear, safe and repeatable, then hand me the final dashboard URL and operating notes.

Safety rules:
- Do not expose the dashboard publicly unless I explicitly approve it.
- Do not store secrets in git.
- Do not print API keys or tokens.
- Do not claim success until you have real command output.

Steps:
1. Confirm Agent Console is reachable over Tailscale.
2. Confirm /health works.
3. Confirm /agent-config works without leaking secrets.
4. Confirm the selected profile/runtime is correct.
5. Summarize how to start and stop the dashboard.
6. If I want it always on, propose a systemd/user-service or platform-specific service next, but do not install it without approval.
7. List any limitations, missing credentials or runtime features that are not connected yet.

Final report format:
- Dashboard URL:
- Access method: Tailscale/private
- Server machine:
- Runtime connected:
- Health check:
- Start command:
- Stop command:
- Remaining setup:
- Public exposure configured: no
```
```
