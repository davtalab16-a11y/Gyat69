## 2026-06-06 - Xray-core Performance in Codespaces
**Learning:** In the G2Ray infrastructure (Xray-core running via Codespaces), utilizing kernel-level socket options like `tcpFastOpen: true` is an effective optimization. However, other options like `tcpcongestion: "bbr"` must be avoided as they will fail in Docker environments lacking proper kernel modules and CAP_NET_ADMIN privileges.
**Action:** When optimizing network infrastructure in Docker-based setups, prefer safe kernel optimizations like `tcpFastOpen` while explicitly avoiding strict kernel module requirements like `bbr`.
