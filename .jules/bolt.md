## 2024-05-24 - Strict JSON and Docker Privileges in Xray-core
**Learning:** Xray-core configuration files must be strict JSON without comments, or the parser will fail. Also, using `tcpcongestion: "bbr"` in a DevContainer is unsafe without `CAP_NET_ADMIN` and host support.
**Action:** Avoid inline comments in `config.json` and use `tcpFastOpen: true` for safe, kernel-level socket optimization instead of `bbr`.
