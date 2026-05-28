## 2026-05-28 - Xray Core Performance Optimizations

**Learning:** Xray-core performance can be optimized natively by utilizing socket options without installing dependencies. Specifically, enabling TCP Fast Open (`tcpFastOpen: true`) reduces latency, and selecting `bbr` as the congestion control algorithm (`tcpcongestion: "bbr"`) handles network congestion efficiently, which are highly beneficial for proxies.

**Action:** When configuring Xray, prefer built-in `sockopt` settings such as TCP Fast Open and BBR to optimize stream throughput and latency at the kernel level without relying on external packages.
