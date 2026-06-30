## 2024-05-15 - Xray-core socket options in DevContainers
**Learning:** Setting `tcpcongestion: "bbr"` blindly is highly unsafe in a Docker/DevContainer environment and can break the application if the host kernel lacks the BBR module or container lacks CAP_NET_ADMIN privileges.
**Action:** For Xray-core performance optimization in this infrastructure-only repository, utilize kernel-level socket options by setting `tcpFastOpen: true` under `streamSettings.sockopt` in the configuration file instead.
