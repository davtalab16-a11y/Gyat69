## 2024-05-24 - Xray-core DevContainer Optimization
**Learning:** In DevContainer/Docker environments for Xray-core, blindly enabling `tcpcongestion: "bbr"` can break the application due to missing host kernel modules or CAP_NET_ADMIN privileges.
**Action:** Always prefer safer kernel-level optimizations like `tcpFastOpen: true` under `streamSettings.sockopt` in the configuration file, and never add strict JSON-breaking inline comments to configuration files.
