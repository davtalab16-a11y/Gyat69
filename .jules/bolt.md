## 2026-06-04 - Xray-core TCP Congestion in Docker
**Learning:** Setting `tcpcongestion: "bbr"` blindly is highly unsafe in Docker/DevContainer environments and can break the application if the host kernel lacks the BBR module or the container lacks CAP_NET_ADMIN privileges.
**Action:** Utilize kernel-level socket options by setting `tcpFastOpen: true` under `streamSettings.sockopt` in the Xray-core configuration file instead of BBR for network performance optimization in infrastructure repositories.
