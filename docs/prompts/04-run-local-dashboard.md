# 04 — Run the local dashboard

Copy this prompt into your AI coding agent after configuration.

```text
You are helping me start Agent Console.

Goal:
Run Agent Console locally first, then verify the health endpoint.

Safety rules:
- Bind to 127.0.0.1 for local-only testing.
- Use 0.0.0.0 only when we are ready to access over Tailscale.
- Do not open public firewall ports.

Steps:
1. Activate the virtual environment.
2. Run a syntax check.
3. Start Agent Console on port 4200.
4. Verify /health locally.
5. Verify /agent-config locally.

Commands:

. .venv/bin/activate
python3 -m py_compile agent_console.py
AGENT_CONSOLE_HOST=127.0.0.1 AGENT_CONSOLE_PORT=4200 python3 agent_console.py

In a second terminal:

curl -s http://127.0.0.1:4200/health
curl -s http://127.0.0.1:4200/agent-config

If the app needs my Hermes or runtime environment loaded, use the env-loader command from the README instead of plain python.

Report back with:
- whether syntax check passed
- whether the server started
- /health result summary
- /agent-config result summary
- local dashboard URL
```
```
