## 2023-10-24 - Xray-core Codespaces Optimization
**Learning:** Setting `tcpcongestion: "bbr"` in Docker/DevContainer environments is highly unsafe and can break the application if the host lacks the BBR module or CAP_NET_ADMIN privileges.
**Action:** For infrastructure-only G2Ray optimization, exclusively utilize kernel-level socket options by setting `tcpFastOpen: true` under `streamSettings.sockopt` in `inbounds` and `outbounds`. Also, inline comments must be avoided since `.devcontainer/config.json` is parsed as strict JSON.
