## 2024-06-20 - Xray-core Docker Optimizations
**Learning:** Setting `tcpcongestion: "bbr"` is unsafe in DevContainer/Docker environments as it can break the application if the host kernel lacks the BBR module or the container lacks CAP_NET_ADMIN privileges.
**Action:** Use kernel-level socket options like `tcpFastOpen: true` under `streamSettings.sockopt` for performance optimization in containerized infrastructure repositories instead.
