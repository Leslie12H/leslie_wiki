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

## 2026-12-22 恢复实测

关停请求之后的北京时间 2026-12-09 21:28:29，虚拟机控制台写日志报磁盘空间不足。时间顺序无法证明磁盘写满触发了关停。恢复前先核对宿主机可用空间。

本次普通重启在停止阶段超时。经用户授权重启、确认虚拟机已停且 Docker.raw 无进程占用后，通过 Docker Desktop CLI 的 stop --force 退出旧后台，随后用 start 启动。未重置环境或删除数据。前后数据盘文件 inode 一致，/_ping 正文恢复为 OK，版本、容器、镜像、卷列表以及插件元数据探测均成功。重启前引擎无法提供清单，因此无法逐项比对重启前的数据。
