# Screenshots

This folder contains public-safe Agent Console screenshots used by the GitHub README.

## Files

- `agent-console-coo.webp` - primary README hero, captured from the COO cyan demo role.
- `agent-console-ceo.webp` - CEO green role variant.
- `agent-console-coo.webp` - COO cyan role variant.
- `agent-console-assistant.webp` - assistant gold role variant.
- `agent-console-developer.webp` - developer blue role variant.
- `agent-console-researcher.webp` - researcher purple role variant.
- `agent-console-copywriter.webp` - copywriter orange role variant.
- `agent-console-reviewer.webp` - reviewer red role variant.
- `perseon-console-dashboard-sidebar.webp` - public-safe Perseon Console dashboard screenshot for the upgrade path CTA.
- `perseon-console-with-agent-console-*.webp` - embedded upgrade-path shots (one per role). Public-safe: they show role names only, no persona names.

## Capture source

These images were captured from local demo Hermes profile fixtures. The screenshots show the real Agent Console UI with the normal profile color mechanism. The Perseon Console images were captured from a local read-only Console run and checked for public safety. The images do not use mocked redesigns.

## Screenshot safety rules

Before committing or replacing an image, verify it does not show:

- real private chat content
- internal task names or customer names
- credentials, tokens, keys or QR codes
- local usernames, IP addresses or private hostnames
- production logs or profile memory
- paid product plugin surfaces
- private Perseon agent identities, persona canon or internal operating notes

Role names are OK in public screenshots: CEO, COO, Assistant, Researcher,
Copywriter, Developer, Reviewer, Claude, Codex, Gemini. Persona names are
NOT: Perseon (as an agent), Nereus, Astra, Forge, Quill, Sentinel, Aria.
(Balanco's rule, 2026-08-11.) Vision-check new screenshots against this
before mirroring to the public repo.

Recommended capture flow:

1. Run Agent Console against demo or example profiles.
2. Switch profile in Agent Settings or set `agentConsole.profileUrl` in browser local storage.
3. Capture the viewport or crop the result before the workspace path/footer area if needed.
4. Validate with `file screenshots/*` and confirm all README image links exist.
