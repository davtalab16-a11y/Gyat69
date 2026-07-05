## 2024-05-24 - [Strict JSON in Xray-core config]
**Learning:** The `.devcontainer/config.json` for Xray-core is strict JSON. Inline comments will break the parser and cause configuration failures.
**Action:** Always place explanatory comments for optimizations in the PR description instead of the file itself.
