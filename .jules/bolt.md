## 2026-06-09 - TCP Socket Optimization in DevContainers
**Learning:** In DevContainer/Docker environments, blindly setting `tcpcongestion: "bbr"` is unsafe and can break the application if the host lacks the BBR module or the container lacks CAP_NET_ADMIN. However, `tcpFastOpen: true` is a safe, kernel-level socket option that improves Xray-core connection latency without needing elevated privileges.
**Action:** Always prefer `tcpFastOpen: true` for socket optimizations in containerized proxy setups and avoid BBR unless environment capabilities are guaranteed.
