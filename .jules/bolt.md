## 2024-05-26 - Xray-core Performance in Docker
**Learning:** In containerized Xray-core deployments, kernel-level optimizations like `tcpFastOpen` can safely reduce handshake latency, but `tcpcongestion: "bbr"` is unsafe and can break the app if the container lacks `CAP_NET_ADMIN` privileges or the host lacks the BBR module.
**Action:** Always prefer safe socket options like `tcpFastOpen` and avoid BBR unless container privileges and host kernel modules are strictly guaranteed and verified.
