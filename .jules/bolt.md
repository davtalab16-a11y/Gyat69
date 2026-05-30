## 2024-05-30 - Xray Socket Optimization
**Learning:** For Xray-core performance optimization in this infrastructure-only repository, utilize kernel-level socket options by setting `tcpFastOpen: true` and `tcpcongestion: "bbr"` under `streamSettings.sockopt` in the configuration file.
**Action:** Always add TCP optimizations when setting up an Xray core to improve latency and throughput over unstable networks like those in restricted regions.
