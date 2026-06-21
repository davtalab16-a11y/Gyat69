## 2024-06-21 - Strict JSON Configuration Limitation

**Learning:** The `.devcontainer/config.json` for Xray is strict JSON. Attempting to fulfill the generic "add comments explaining the optimization" requirement by adding inline comments (`//`) breaks the Xray configuration parser, causing the application to fail.
**Action:** When making optimizations to strict JSON configuration files in this repository, document the optimization, its impact, and its reasoning entirely within the PR description instead of adding inline file comments.

## 2024-06-21 - Safe Kernel Socket Optimization

**Learning:** For Xray-core in a DevContainer/Docker context, kernel socket optimizations are highly effective. While `tcpcongestion: "bbr"` is often recommended, it is unsafe because Docker containers typically lack `CAP_NET_ADMIN` privileges or the host lacks the BBR module. `tcpFastOpen: true` is a much safer, robust alternative that still improves connection latency.
**Action:** Default to `tcpFastOpen: true` for safe socket-level optimizations in containerized Xray setups.
