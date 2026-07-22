# Public Release Checklist

Run this checklist before making Agent Console public on GitHub.

## Repo hygiene

- [ ] `git status --short` contains only intentional source/docs changes.
- [ ] `git ls-files` contains no certs, keys, logs, `.env` files, SQLite state or private profile files.
- [ ] `.gitignore` covers runtime artifacts.
- [ ] `README.md` is current and does not mention private infrastructure.
- [ ] `SECURITY.md`, `CONTRIBUTING.md`, `LICENSE` and `.env.example` are present.

## Product boundary

- [ ] Free tier stays single-agent.
- [ ] No plugin marketplace is exposed.
- [ ] No paid Full Stack plugin architecture is included.
- [ ] No private Perseon personas, memory, prompts or internal canon are exposed.
- [ ] No customer data or host-specific secrets are exposed.

## Screenshots

- [ ] Screenshots use example data only.
- [ ] No terminal paths, hostnames, IPs, customer names, private logs or secrets are visible.
- [ ] Main README screenshot exists at `screenshots/agent-console-hero.png` or the placeholder remains explicit.

## Verification

```bash
python3 -m py_compile agent_console.py
AGENT_CONSOLE_HOST=127.0.0.1 AGENT_CONSOLE_PORT=4200 python3 agent_console.py
curl -s http://127.0.0.1:4200/health
curl -s http://127.0.0.1:4200/agent-config
```

If browser-facing code changed, open the page and check the browser console.

## GitHub settings

- [ ] Description set from `docs/repository-surface.md`.
- [ ] Topics added from `docs/repository-surface.md`.
- [ ] Social preview uploaded after screenshot redaction.
- [ ] Branch protection or required review enabled if collaborators are added.
