## 2024-05-24 - Safely Optimizing Xray-core in Docker
**Learning:** Blindly setting `tcpcongestion: "bbr"` is unsafe in Docker/DevContainer environments and can break the application due to missing BBR modules or CAP_NET_ADMIN privileges.
**Action:** Instead, utilize kernel-level socket options by setting `tcpFastOpen: true` under `streamSettings.sockopt` in the strict JSON configuration file. Never add inline comments to strict JSON.
