# Linux 性能分析

性能分析应先确认现象和时间窗口，再逐层检查 CPU、内存、磁盘、网络和依赖。固定阈值只能作为告警起点，不能替代对业务负载和硬件规格的判断。

## 建立基线

```bash
uname -a
nproc
lscpu
free -h
df -hT
df -i
uptime
vmstat 1 10
```

记录采样时间、请求量、连接数、部署版本和最近变更。没有基线的单次快照很容易误判。

## CPU

### 负载

```bash
uptime
cat /proc/loadavg
```

load average 反映可运行任务和不可中断任务的压力。与逻辑 CPU 数比较时，需要同时看：

- 任务是否都在争用 CPU；
- 是否存在大量 D 状态 I/O 等待；
- 是否绑核、使用 cgroup 配额或运行在虚拟机中；
- 业务延迟和吞吐是否同步恶化。

不存在适用于所有系统的固定“load < 3 即正常”。持续高于 CPU 容量且伴随排队和延迟上升，才说明需要进一步定位。

### 使用率与排队

```bash
top -b -n 1
mpstat -P ALL 1
pidstat -u 1
```

重点字段：

| 指标 | 含义 |
| --- | --- |
| us | 用户态 CPU |
| sy | 内核态 CPU |
| wa | I/O wait |
| st | 虚拟化 steal |
| r | 可运行任务队列 |

单核 100% 不必然异常，关键看是否符合任务模型和是否影响延迟。

## 进程

```bash
ps -eo pid,ppid,state,%cpu,%mem,etime,cmd --sort=-%cpu | head
ps -eo pid,state,cmd | awk '$2 ~ /^[DZ]/'
```

- `R`：运行或可运行；
- `S`：可中断睡眠；
- `D`：不可中断睡眠，常见于等待 I/O 或内核操作；
- `Z`：僵尸进程，子进程已退出但父进程尚未回收；
- `T`：停止或被信号暂停。

不能仅凭进程数判断系统异常。应关注特定进程、线程数、文件描述符、内存和连接量是否偏离基线。

## 内存

```bash
free -h
cat /proc/meminfo
vmstat 1 10
slabtop -o | head
```

`free` 中的 `buff/cache` 可被回收，重点看 `available`。以下现象需要进一步分析：

- available 持续下降；
- swap 频繁换入换出；
- 匿名内存或 slab 无界增长；
- OOM kill、page allocation failure；
- 容器接近 memory cgroup 限制。

```bash
dmesg -T | grep -Ei 'oom|out of memory|killed process'
journalctl -k --since '30 min ago' | grep -i oom
```

不要默认设置 `vm.panic_on_oom=1`。它会让系统在 OOM 时重启，是否适合取决于高可用架构和业务要求。`vm.overcommit_memory=2` 也需要严格容量管理，盲目开启会造成分配失败。

## 磁盘与 I/O

```bash
iostat -xz 1
iotop -o
pidstat -d 1
findmnt
```

| 指标 | 说明 |
| --- | --- |
| `r/s` / `w/s` | 每秒读写操作数 |
| `rkB/s` / `wkB/s` | 每秒吞吐 |
| `await` | I/O 平均等待时间 |
| `aqu-sz` | 平均队列长度 |
| `%util` | 设备忙碌比例，SSD/RAID 多队列下需谨慎解读 |

磁盘满、inode 满、只读挂载和文件句柄未释放是不同问题：

```bash
df -h
df -i
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
lsof +L1
```

`lsof +L1` 可查找已删除但仍被进程打开的文件。

## 网络

```bash
ip -s link
ss -s
ss -lntp
ss -s
ss -tan state time-wait | wc -l
```

需要同时检查带宽、包速率、重传、丢包、连接状态、DNS 和应用延迟：

```bash
ip -s link show <iface>
ss -H -s
cat /proc/net/dev
```

高连接数不一定是泄漏；要结合连接状态、生命周期和应用协议。

## 系统调用与热点

```bash
strace -f -T -p <pid>
perf top
perf record -F 99 -g -p <pid> -- sleep 30
perf report
```

`strace` 会显著增加进程开销，只用于短时定位。`perf` 可能要求调试符号和相应权限。

## 案例：不可中断进程

发现大量 D 状态进程：

```bash
ps -eo pid,state,wchan:32,cmd | awk '$2=="D"'
dmesg -T | tail -100
iostat -xz 1
```

`wchan` 可提示进程等待的内核函数。常见原因包括磁盘路径故障、NFS 不可达、设备或文件系统问题。不要直接假定是应用死锁或贸然重启服务；先确认存储和内核日志，避免扩大数据损坏。

## CPU 亲和性与实时调度

```bash
taskset -pc 0-3 <pid>
numactl --cpubind=0 --membind=0 <command>
```

亲和性可能降低迁移和跨 NUMA 访问，但也可能破坏调度弹性和故障隔离。只有通过测量确认收益后再使用。

```bash
chrt -f 10 <command>
nice -n 10 <command>
```

- 实时调度可能饿死普通进程，需谨慎授权。
- `nice -20` 通常需要特权。
- 不应把提高优先级当作性能优化。

## 排查流程

1. 明确症状：时延、吞吐、错误率还是资源告警？
2. 确认范围和开始时间，对照最近变更。
3. 看整体资源与请求指标，判断是 CPU、内存、I/O、网络还是依赖。
4. 用进程和线程级工具定位责任组件。
5. 保留采样和日志，再进行受控变更。
6. 验证业务指标恢复，并记录根因和容量余量。

性能优化必须同时观察收益、风险和可维护性。调高优先级、关闭 OOM 保护、修改内核参数等操作不应作为默认排查步骤。
