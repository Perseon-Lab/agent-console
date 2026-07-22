# 05 — Verify private Tailscale access

Copy this prompt into your AI coding agent after Agent Console works locally.

```text
You are helping me verify Agent Console over Tailscale.

Goal:
Open the dashboard from another device through Tailscale/private access.

Safety rules:
- Do not expose Agent Console publicly.
- Do not open cloud firewall ports to the world.
- Use the Tailscale IP or MagicDNS name.

Steps:
1. Stop the local-only Agent Console process if needed.
2. Restart Agent Console bound to 0.0.0.0 on port 4200.
3. Get the server's Tailscale IP.
4. Test /health through the Tailscale IP.
5. Give me the exact private dashboard URL to open.

Commands:

AGENT_CONSOLE_HOST=0.0.0.0 AGENT_CONSOLE_PORT=4200 python3 agent_console.py

tailscale ip -4
curl -s http://<tailscale-ip>:4200/health

Report back with:
- private dashboard URL
- /health result summary
- whether MagicDNS is available
- what device I should open it from
- confirmation that no public exposure was configured
```
```
