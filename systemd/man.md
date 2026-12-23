systemd 中最核心的三个排查维度：**「开机配了什么」**、**「现在跑着什么」**、以及 **「定时触发什么」**。

先看它们共同的语法结构，再逐一说明各自的用法和适用场景：

### 通用结构拆解

* `echo "=== ... ==="`：仅用于在终端打印分隔标题，方便区分上下两段输出。
* `--system` / `--user`：指定查询作用域。`--system` 是系统级（全局/root，通常也是默认参数），`--user` 是当前登录用户级。
* `--no-legend`：隐藏顶部的表头和底部的统计汇总行（如 `22 loaded units listed.`），让输出更清爽、适合管道处理或截图对比。
* `&&` 与 `;` 的区别：`&&` 表示前一条命令成功（如打印标题）后才执行查询；`;` 表示无论系统级查询结果如何，都继续执行后面的用户级查询。

---

### 1. 查「开机自启动配置」

```bash
echo "=== SYSTEM ===" && systemctl --system list-unit-files --type=service --state=enabled --no-legend; echo "=== USER ===" && systemctl --user list-unit-files --type=service --state=enabled --no-legend

```

* **核心子命令**：`list-unit-files`
* **作用**：扫描硬盘上的单元文件，列出所有状态为 `enabled`（已启用开机自启）的服务。
* **关键参数**：
* `--type=service`：只看 `.service` 服务，排除 `.timer`、`.socket` 等其他类型。
* `--state=enabled`：只筛选已开启自启的项。


* **特点与注意**：
* 它看的是**静态配置**，不管这个服务现在是否在运行。
* 因此结果里会包含很多 `oneshot` 类型的一次性初始化脚本（跑完即退出），看起来数量较多，但并不代表都在后台占内存。


* **常见用途**：排查「哪些服务被设了开机自启」、核对 NixOS 声明的配置有没有正确生成软链接。

---

### 2. 查「当前常驻运行状态」

```bash
echo "=== SYSTEM ===" && systemctl --system list-units --type=service --state=running --no-legend; echo "=== USER ===" && systemctl --user list-units --type=service --state=running --no-legend

```

* **核心子命令**：`list-units`
* **作用**：读取 systemd 内存中的实时状态，列出**此刻正在后台持续运行**的服务。
* **关键参数**：
* `--state=running`：只保留 `ACTIVE=active` 且 `SUB=running` 的常驻进程。


* **特点与注意**：
* 自动过滤掉了所有已执行完毕的 `oneshot` 脚本，也包含那些**没有设自启、但被依赖项或手动临时拉起来**的服务（比如之前看到的 `postgresql.service`）。
* 在纯 SSH 会话下没有图形桌面时，`--user` 部分通常是空的。


* **常见用途**：排查服务器实际在跑哪些后台进程、有没有异常常驻服务在吃资源。

---

### 3. 查「定时任务（定时器）」

```bash
echo "=== SYSTEM TIMERS ===" && systemctl --system list-timers --all --no-legend; echo "=== USER TIMERS ===" && systemctl --user list-timers --all --no-legend

```

* **核心子命令**：`list-timers`
* **作用**：列出所有 systemd 定时器（类似传统 `cron`），并显示**下次触发时间（NEXT）**、**距离触发还剩多久（LEFT）**、**上次触发时间（LAST）**、**过去多久了（PASSED）**，以及它负责拉起哪个 `.service`（`ACTIVATES`）。
* **关键参数**：
* `--all`：连同当前未激活或刚执行完但暂时没有下次计划的定时器也一并显示出来，防止漏查。


* **常见用途**：排查定时任务（如 `gh-trigger.timer`、`nextcloud-cron.timer`）有没有正常工作、下次什么时候跑、有没有漏触发。

---

### 一眼对比速查表

| 命令关键词 | 查看对象 | 包含 `oneshot` 任务吗？ | 典型排查问题 |
| --- | --- | --- | --- |
| `list-unit-files --state=enabled` | 静态配置（硬盘） | 包含 | 「开机配置了哪些自启服务？」 |
| `list-units --state=running` | 实时状态（内存） | 不包含（仅常驻） | 「现在后台实际有哪些进程在跑？」 |
| `list-timers --all` | 定时计划 | 专门看触发器 | 「我的定时脚本还在不在？什么时候执行？」 |

