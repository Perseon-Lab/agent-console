# 02 — Install or verify Tailscale

Copy this prompt into your AI coding agent after prompt 01.

```text
You are helping me set up private access for Agent Console with Tailscale.

Read docs/tailscale-setup.md before running commands.

Goal:
Make sure the machine running Agent Console is reachable over Tailscale, not exposed directly to the public internet.

Safety rules:
- Do not open public firewall ports unless I explicitly approve it.
- Do not set up a public reverse proxy yet.
- Do not publish Agent Console on a public IP.

Steps:
1. Check whether Tailscale is installed.
2. If Tailscale is installed, run a safe status check.
3. If Tailscale is not installed, tell me the exact install command for this operating system and wait for approval if sudo/admin rights are needed.
4. After login, verify the device appears in Tailscale.
5. Get the server's Tailscale IP or MagicDNS name.

Verification commands, where available:
- tailscale status
- tailscale ip -4

Report back with:
- Tailscale installed: yes/no
- Tailscale connected: yes/no
- server Tailscale IP
- MagicDNS name if available
- whether it is safe to continue to Agent Console install
```
```
