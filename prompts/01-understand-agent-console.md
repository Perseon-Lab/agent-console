# 01 — Understand Agent Console before installing

Copy this prompt into your AI coding agent first.

```text
You are helping me install Agent Console.

Before you run commands, read the repo README, SECURITY.md, .env.example and docs/tailscale-setup.md.

Goal:
Get Agent Console running as a private dashboard for my AI agent runtime.

Important safety rule:
Use Tailscale/private access by default. Do not expose this dashboard publicly unless I explicitly approve a public deployment.

Your tasks:
1. Explain back what Agent Console is in simple terms.
2. Identify what runtime I am using or ask me if you cannot tell.
3. Identify the target machine where Agent Console should run.
4. Confirm whether Tailscale is installed on that machine.
5. Do not change code yet unless a setup step requires it.
6. Give me the exact next step before you proceed.

Report back with:
- target machine
- operating system
- agent runtime detected or assumed
- whether Tailscale is installed
- any missing credentials or paths
- the next prompt/file you will follow
```
```
