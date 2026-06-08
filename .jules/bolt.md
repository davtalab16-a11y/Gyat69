## 2026-06-08 - [Safe Socket Optimizations in Docker]
**Learning:** In DevContainer/Docker environments for Xray-core, enabling `tcpFastOpen` is a safe kernel-level socket optimization, whereas enabling `bbr` TCP congestion control is unsafe. This is because BBR may break the application if the host kernel lacks the BBR module or the container lacks `CAP_NET_ADMIN` privileges.
**Action:** When optimizing Xray-core performance in a Docker environment, utilize `tcpFastOpen: true` under `streamSettings.sockopt` and strictly avoid setting `tcpcongestion: "bbr"`.
