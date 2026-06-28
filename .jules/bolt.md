## 2026-06-28 - Strict JSON parsing in config
**Learning:** `.devcontainer/config.json` is the production configuration for G2Ray running directly in GitHub Codespaces. It uses a strict JSON parser, which means any inline comments (e.g. `//` or `/*`) will break the configuration.
**Action:** When adding performance optimizations to Xray-core config files, never use inline comments. Instead, place any explanatory comments in the PR description to ensure the config remains valid strict JSON.
