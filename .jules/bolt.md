## 2026-06-02 - Enable TCP Fast Open in Xray-core
**Learning:** For Xray-core performance optimization in Docker/DevContainer environments, `tcpFastOpen: true` is safe and effective for reducing TCP connection latency. Setting `tcpcongestion: "bbr"` is unsafe and can break the configuration if the host kernel lacks the BBR module or the container lacks CAP_NET_ADMIN privileges.
**Action:** When optimizing network performance in containerized Xray setups, use `tcpFastOpen` but avoid blindly enabling `bbr`.
