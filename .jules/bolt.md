## 2024-05-24 - Strict JSON configs in DevContainer
**Learning:** In G2Ray, `.devcontainer/config.json` is the actual production config for Xray-core. It is parsed strictly, so inline comments will break it. Also, kernel-level optimizations like BBR are unsafe in Docker, but `tcpFastOpen` is a safe and effective stream socket option here.
**Action:** Apply optimizations like `tcpFastOpen: true` via `streamSettings.sockopt` without inline comments, and document the reasoning in PR descriptions instead.
