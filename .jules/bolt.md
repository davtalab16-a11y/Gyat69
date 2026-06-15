## 2026-06-15 - Strict JSON Config Requirements
**Learning:** Xray-core configuration files (like `.devcontainer/config.json`) strictly enforce standard JSON format. Adding inline comments (e.g., `//` or `/*`) to explain optimizations will immediately break the parser and cause configuration validation (`xray -test -c`) to fail.
**Action:** When implementing optimizations in strict JSON configurations, document the "why" and impact entirely within the PR description instead of adding explanatory comments to the file itself.
