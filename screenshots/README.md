# Screenshots

This folder contains public-safe Agent Console screenshots used by the GitHub README.

## Files

- `agent-console-hero.png` - primary README hero, captured from the Nereus cyan demo profile.
- `agent-console-ceo.png` - Perseon CEO green profile variant.
- `agent-console-nereus.png` - Nereus COO cyan profile variant.
- `agent-console-aria.png` - Aria assistant gold profile variant.
- `agent-console-forge.png` - Forge developer blue profile variant.
- `agent-console-astra.png` - Astra researcher purple profile variant.
- `agent-console-quill.png` - Quill content orange profile variant.
- `agent-console-sentinel.png` - Sentinel reviewer red profile variant.
- `perseon-console-full-stack.png` - public-safe Perseon Console dashboard screenshot for the upgrade path CTA.

## Capture source

These images were captured from local demo Hermes profile fixtures under `/tmp/agent-console-all-agent-profiles`. The screenshots show the real Agent Console UI with the normal profile color mechanism. The Perseon Console image was captured from a local read-only Console run and checked for public safety. The images do not use mocked redesigns.

## Screenshot safety rules

Before committing or replacing an image, verify it does not show:

- real private chat content
- internal task names or customer names
- credentials, tokens, keys or QR codes
- local usernames, IP addresses or private hostnames
- production logs or profile memory
- paid product plugin surfaces
- private Perseon agent identities, persona canon or internal operating notes

Recommended capture flow:

1. Run Agent Console against demo or example profiles.
2. Switch profile in Agent Settings or set `agentConsole.profileUrl` in browser local storage.
3. Capture the viewport or crop the result before the workspace path/footer area if needed.
4. Validate with `file screenshots/*.png` and confirm all README image links exist.
