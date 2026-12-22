---
name: docker-desktop-stale-backend
type: pitfall
created: 2026-12-22
updated: 2026-12-22
tags: [macos, docker-desktop, orca, timeout]
links: [mysql-server-wrapper-datadir]
---

# Docker Desktop 虚拟机停止后查询挂起

2026-12-22 在 macOS Docker Desktop 4.56.0 复现。北京时间 2026-12-09 21:28:26 引擎从 running 切到 stopping，21:28:33 虚拟机停止。复查时后端仍持有本机套接字，未见虚拟机运行或后续引擎就绪记录。未确认谁触发了关停。

**Why:** 本机套接字对 /_ping 和 /version 返回 HTTP 200，正文均为空。docker info 等待插件元数据，docker ps 和 docker image ls 没有插件子进程也超时。仅清理查询进程会让 Orca 会话恢复空闲，后续查询仍会卡住。

**How to apply:** 先用 docker context inspect 确认目标。对本机 Unix socket 限时检查 /_ping 正文为 OK、/version 存在有效版本字段。对照 ~/Library/Containers/com.docker.docker/Data/log/host/com.docker.backend.log 和 log/vm/console.log，核验引擎状态与虚拟机进程。自动查询使用独立进程组和硬超时，超时后仅回收本次查询及其子进程。确认跨工作区影响和容器重启策略后优先通过 Desktop 的 Restart 恢复，保留数据。恢复后复查响应正文、容器列表、镜像列表和 info，并在空闲后复测。
