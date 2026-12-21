---
name: mysql-server-wrapper-datadir
type: pitfall
created: 2026-12-21
updated: 2026-12-21
tags: [mysql, macos, local-testing, isolation]
links: [mysql8018-locking-reads]
---

# 查询 MySQL 版本前先确认程序身份

**Why**　2026-12-21，一份名为 mysqld 的临时包装脚本丢弃首个参数，导致单独传入的 `--version` 丢失。服务端尝试使用本机默认数据目录，启动失败并退出。即使没有业务 SQL，现场仍出现了新文件，已有 redo 文件的修改时间也发生了变化。多个程序的循环只返回末项退出码，掩盖了前一项的异常。

**How to apply**

1. 从可信安装清单选择程序，先静态检查真实路径、来源、文件类型和校验值。拒绝未知脚本和指向未核实程序的链接。不要遍历临时目录下同名文件逐个执行版本探测。
2. 用隔离环境执行服务端测试，显式指定独立数据目录、socket、日志、PID 和临时目录，禁用网络监听。初始化、启动、就绪确认和停止均核对同一实例。MySQL 的 [`--no-defaults`](https://dev.mysql.com/doc/refman/8.4/en/option-file-options.html)控制选项文件读取，数据目录需要[单独指定](https://dev.mysql.com/doc/refman/8.4/en/multiple-data-directories.html)。
3. 一旦误启动，记录命令、时间、进程和错误码，先只读核对文件元数据。未确认原目录用途和恢复方案前，保留现场，避免重启、修复、删除或回写。没有事前快照时，时间戳只能说明观察到的变化，无法证明业务数据完好或损坏。
