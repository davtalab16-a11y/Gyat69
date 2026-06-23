## 2025-02-24 - TCP Fast Open Optimization
**Learning:** In G2Ray (infrastructure-only proxy repository), performance optimization must target the Xray-core configuration rather than application source code. The proxy runs directly in GitHub Codespaces, making `.devcontainer/config.json` the actual production configuration.
**Action:** Utilize kernel-level socket options by setting `tcpFastOpen: true` under `streamSettings.sockopt` in `config.json`. Place explanatory comments in the PR description since strict JSON parsing breaks with inline comments.
