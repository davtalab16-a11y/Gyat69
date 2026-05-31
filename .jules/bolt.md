## 2026-05-31 - Kernel-Level Socket Optimizations in Xray-core
**Learning:** In infrastructure-only repositories like G2Ray where there's no application code to optimize, performance can be significantly improved by leveraging kernel-level socket options like TCP Fast Open (tcpFastOpen) and BBR congestion control (tcpcongestion) in the proxy configuration.
**Action:** When working on proxy tools like Xray-core, check for missing `sockopt` settings in the `streamSettings` to apply lower-level network optimizations without modifying source code.
