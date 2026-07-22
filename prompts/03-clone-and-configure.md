# 03 — Clone and configure Agent Console

Copy this prompt into your AI coding agent after Tailscale is ready.

```text
You are helping me clone and configure Agent Console.

Goal:
Clone the repo, create a local environment file and configure only the minimum settings needed for my runtime.

Safety rules:
- Do not commit secrets.
- Do not print secret values in chat.
- Do not overwrite existing .env files without backing them up or asking me.
- Do not expose the dashboard publicly.

Steps:
1. Clone the Agent Console repo if it is not already cloned.
2. Enter the repo directory.
3. Copy .env.example to .env if .env does not exist.
4. Read .env.example and explain which values need changing for my runtime.
5. Configure the selected profile/runtime paths.
6. Install Python dependencies in a virtual environment.

Default commands:

git clone https://github.com/Perseon-Lab/agent-console.git
cd agent-console
cp .env.example .env
python3 -m venv .venv
. .venv/bin/activate
pip install requests

Verification:
- python3 --version
- . .venv/bin/activate && python -c "import requests; print('requests ok')"
- test -f .env && echo ".env exists"

Report back with:
- repo path
- Python version
- whether .env exists
- dependencies installed: yes/no
- any config values still needed from me, described by name only, not secret value
```
```
