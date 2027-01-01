---
name: mysql-server-wrapper-datadir
type: pitfall
created: 2026-12-21
updated: 2027-01-02
tags: [mysql, macos, local-testing, isolation, explain, locking]
links: [mysql8018-locking-reads]
---

# 查询 MySQL 版本前先确认程序身份

**Why**　2026-12-21，一份名为 mysqld 的临时包装脚本丢弃首个参数，导致单独传入的 `--version` 丢失。服务端尝试使用本机默认数据目录，启动失败并退出。即使没有业务 SQL，现场仍出现了新文件，已有 redo 文件的修改时间也发生了变化。多个程序的循环只返回末项退出码，掩盖了前一项的异常。

**How to apply**

1. 从可信安装清单选择程序，先静态检查真实路径、来源、文件类型和校验值。拒绝未知脚本和指向未核实程序的链接。不要遍历临时目录下同名文件逐个执行版本探测。
2. 用隔离环境执行服务端测试，显式指定独立数据目录、socket、日志、PID 和临时目录，禁用网络监听。初始化、启动、就绪确认和停止均核对同一实例。MySQL 的 [`--no-defaults`](https://dev.mysql.com/doc/refman/8.4/en/option-file-options.html)控制选项文件读取，数据目录需要[单独指定](https://dev.mysql.com/doc/refman/8.4/en/multiple-data-directories.html)。
3. 一旦误启动，记录命令、时间、进程和错误码，先只读核对文件元数据。未确认原目录用途和恢复方案前，保留现场，避免重启、修复、删除或回写。没有事前快照时，时间戳只能说明观察到的变化，无法证明业务数据完好或损坏。

## 逐项确认测试实际使用的实例

**Why**　2026-12-21 复查 Sisyphus 联合测试时发现，脚本起了指定版本的临时库，个别测试却会自行选库。[归档恢复测试的连接选择](https://github.com/world-sim-dev/sisyphus/blob/8d451dabf9b8e0a9cd53ca6c4afa09c4d5daa4e3/backend/internal/bootstrap/runtime_0023_oss_hydration_mysql_test.go#L120-L158)只从通用测试连接中提取 TCP 地址。仅设置通用 Unix socket 时，macOS 上可能另启 Homebrew 临时实例。外层脚本打印的版本不足以给该项结果标注内核版本。

**How to apply**　先确认每个子测试的连接选择顺序。[联合验证脚本](https://github.com/world-sim-dev/sisyphus/blob/8d451dabf9b8e0a9cd53ca6c4afa09c4d5daa4e3/backend/scripts/verify-version-joint.sh#L48-L75)核对服务端返回的 `@@socket`，再让 `SISYPHUS_TEST_RUNTIME_0023_ROOT_DSN` 指向同一个可丢弃私库。这个测试会管理测试账号，安排在其他四池用例后独立执行，保留前序失败的退出状态。缺少实际实例证据的旧结果需要重新验证，不能用另一个子测试的通过记录补足。

## EXPLAIN 能解码却找不到表节点

**Why**　`EXPLAIN FORMAT=JSON` 的结果能解码，结构仍可能与解析器预期的路径不符。没读到表节点时，无法判断实际选用了哪个索引，更不能据此断定索引不存在。即使各条点查计划都符合预期，完整操作仍可能被无关行的锁阻塞。

**How to apply**

1. 保留首错的语句序号、实际服务端版本、可见的 JSON 格式版本、失败阶段与缺失路径。后续未核验的语句单列，换格式复核的结果另记，不覆盖首错。
2. 在同版本隔离实例上保持原权限、会话设置、SQL、绑定参数和索引提示，显式指定 `EXPLAIN FORMAT=TRADITIONAL`，逐句按列名读取。对预期只有一行计划的单表等值查询，检查行数、目标表、实际 `key`、访问类型 `type` 和各键列对应的 `ref`，不能只看 `possible_keys`。
3. 要验证完整复合索引，按 `information_schema.statistics` 的 `SEQ_IN_INDEX` 核对列名、顺序和总数，确认各列 `SUB_PART IS NULL`。按当前表定义逐列算字节数，定长数值看类型宽度，字符列看声明长度和字符集最大字节数，再计入变长与可空开销。用合计值核对 `key_len`，不套用别表的数值。
4. 用两个独立会话验证分组写入是否受无关行影响。甲锁住目标行，乙执行原操作，应收到服务端锁等待超时（1205），客户端超时不算。再让甲分别只锁同组、其他组的无关行，乙应在甲释放锁前完成原操作。每轮结束释放锁并还原数据。跨组通过不能排除同组干扰，其他内核或版本须分别实测。
