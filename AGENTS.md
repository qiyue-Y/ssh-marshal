# AGENTS.md

给接手这个仓库的 Agent 看的。两条红线 + 一个固定流程。

## 文档地图

| 文件 | 内容 |
|---|---|
| `README.md` | 定位、快速开始、配置说明、安全边界 |
| `AGENTS.md` | 给 Agent 的操作手册与参考细节（本文件） |
| `DESIGN.md` | 设计取舍（安全模型、并发、环境初始化） |
| `ISSUES.md` | 已知缺陷与实测边界 |
| `SUGGESTION.md` | 可改可不改的优化建议 |
| `todo.md` | 任务清单与验收标准 |

## 红线

1. **不读写凭据文件**：`ssh_marshal_hosts.json`、`hostkeys.json` 以及它们的备份，只有用户本人能改。不要用文件工具打开、编辑、复制它们。
2. **不替用户点保存**：主机清单 Web 界面（`hosts_web.py`）是给用户本人操作的页面。Agent 只负责打开/复用服务、等待、验证，不代替用户操作页面或保存。

## 流程：用户要注册 / 修改主机时

触发场景：用户说「我想加一台机器 / 改一下某台主机的配置 / 换口令」，或者工具返回
`reason: credential_missing`、`host_key_unpinned`。

### 1. 打开页面

**优先调用 MCP 工具** `hosts_gui(action="open")`（工具名沿用 `hosts_gui`，现在打开的是 Web 界面）：

- `running=true` 表示服务已经在；`launched=true` 表示这次新拉起的；`opened=true` 表示浏览器页面已打开/重新打开；`pid` 只用于排查。
- 同一份凭据文件只会有一个 Web 服务；重复调用会复用并重新打开页面，不会起第二个。
- 客户端没有这个工具时才退回 shell：`uv run --quiet hosts_web.py`，**必须后台启动**（`run_in_background: true`）——服务会自己打开浏览器。**不要读日志里的 `#token=…`**，那是用户页面的访问令牌。

### 2. 告诉用户怎么用

一句话就够，重点三条：

- 口令框**留空＝沿用原口令**，不会回填明文；
- 「探测指纹」只做密钥交换、不发凭据，结果直接填入 `hostKey`；与已固定值不一致时页面会提示，保存前可核对；
- 点「保存」才落盘；保存直接原子写入，不生成 `.bak-*` 备份。

### 3. 等用户配好

工具调用**不会挂起等页面关闭**，等待只能靠对话回合：告诉用户配好后回一句。

用户确认后调用 `hosts_gui(action="status")`：

- `file.sha256` 与打开时的不同 = 凭据文件被改过；`running` 表示 Web 服务还活着（页面关了服务也可能还在）。
- 哈希没变就先问用户是否点了保存，**不要轮询、不要催、不要替用户保存**。

### 4. 验证配置

```powershell
uv run --quiet ssh_marshal.py doctor
```

通过的标准（全部满足）：

- `doctor` 能完整跑完，不报「凭据文件解析失败」；
- 主机台数与用户预期一致（新增的那台在列表里、停用的那台标了 `disabled`）；
- 依赖、审计目录、output 目录都是 ✓；
- 需要时再跑一次 `list_hosts(brief=true)` 看 `guard` / `pin_source` / 能力位是否符合预期。

### 5. 收尾

- **验证通过**：把变更摘要报给用户（改了哪几台、哪些字段），本轮任务到此结束。
- **验证失败**：把 `doctor` 的原始错误贴出来，说明可能原因（JSON 坏了 / 字段拼错 / 少了 hostKey），请用户重新打开页面修正。**不要代改凭据文件**，也不要自己在命令行里拼 JSON。
- 页面关闭后服务可能还在运行；要停就请用户点页面右上角「关闭服务」或在终端 `Ctrl+C`。服务是 detached 拉起的，不受本会话回收，不需要额外清理。

## 这个仓库的其他约定

- 所有 SSH 走本服务；真机测试只在专用测试主机上跑。文档、注释与提交信息里不写真实主机别名 / 地址 / 主机名，统一用「测试机」「真机」指代。
- 服务进程对凭据文件**只读**；写只发生在 `hosts_web.py` / `gen_hosts.py --merge` 里，都经过 `hostreg.py` 的原子写；按用户要求，均不生成 `.bak-*` 备份。
- `policy.json` 是热加载的（仓库只带模板 `policy.example.json`，本机 `policy.json` 已在 `.gitignore` 里不入库）；`killlist` 命中时 `force=true` 可越过，理由用 `force_reason` 写进审计。
- 发现缺陷记 `ISSUES.md`，优化建议记 `SUGGESTION.md`（后者须经用户同意才写）。

## 参考手册

下面是从 README 移来的操作与实现细节，供在本仓库工作或调用本 MCP 的 Agent 查阅。

### 开发与测试

这些离线用例裸 `python` 即可（不碰网络、不需要 paramiko）：

```powershell
python test_ssh_guard.py        # 清单判定的等价写法与「设计上不再防」的形态
python test_hostreg.py          # 主机清单读写：原子写、字段校验、保留注释键、扫描导入
python test_output_store.py     # 全文日志与回捞（26 例）
python test_audit.py            # 审计留痕：call/result/error、轮转、14 天保留、output_id→host（11 例）
python test_ssh_jobs.py         # 后台任务（detach）脚本构造与解析
python test_ssh_xfer.py         # 分片续传与写目标清单
```

前置检查、指纹固定、执行接线与并发用例要真导入 paramiko，必须用 `uv run`，且**不能写成 `uv run python xxx.py`** —— 那种写法不读文件头的 PEP 723 deps，会拿到本机 site-packages 里缺 `cryptography` 的 paramiko 而报 ModuleNotFoundError：

```powershell
uv run --quiet test_connect_refusals.py
uv run --quiet smoke_stdio.py    # stdio 冒烟：拉起服务、initialize / tools/list / list_hosts，检查返回值不含密钥字段
```

## 拦截判定

`exec(host, command, cwd?, idle_timeout?, max_duration?, force?, elevate?, detach?, force_reason?, login_shell?)` 对任何命令一律放行，只在**受保护主机**上查下面这五类形态。受保护 = `username == "root"`，或凭据里标了 `critical: true`，或别名被 `policy.json` 的 `guarded_hosts` 点名（非 root 也挡一手手滑），或本次调用带 `elevate=true`（一旦落到 root，破坏面和 root 账号同级，不因登录账号是普通用户而免检）。没点名的非 root 主机零拦截。

| 类别 | 条目 |
|---|---|
| 毁盘 | `rm` 递归删一级目录（`/`、`/etc`、`/var`…）、`mkfs*`、`wipefs`、`dd of=/dev/`、`fdisk /dev/`、`parted`、`sgdisk` 破坏性子命令、`blkdiscard`、`lvremove`/`vgremove`/`pvremove`、`mdadm --zero-superblock/--create`、`cryptsetup luksFormat/luksErase/erase`、`zpool destroy`/`zfs destroy`、`btrfs subvolume delete` |
| 断电 | `shutdown` `reboot` `halt` `poweroff` `init 0/6` `telinit 0/6` `systemctl reboot/poweroff/halt/kexec/soft-reboot` |
| 锁死自己 | `systemctl stop/disable/mask sshd|ssh`、`systemctl stop/disable networking`、`systemctl stop firewalld`、`iptables -F/-X/-P … DROP`、`nft flush`、`ufw disable`、`userdel` `groupdel` `passwd` `chpasswd` `usermod -L`、覆写 `authorized_keys`/`sshd_config`/`sudoers`/`fstab`/`shadow`/`passwd` |
| 删数据/资源 | `find -delete`、`shred`、`truncate /dev/`、`dropdb`、`mysqladmin drop`、`redis-cli flushall/flushdb`、`docker system prune`、`docker volume prune/rm`、`kubectl delete pvc/namespace/ns`、`virsh undefine --remove-all-storage`、`virsh vol-delete` |
| 就地改敏感文件 | `rm`/`cp`/`mv`/`install`/`ln`/`sed`/`truncate` 的操作数命中 `authorized_keys`/`sshd_config`/`sudoers`/`fstab`/`shadow`/`passwd` |

判定发生在**发给远端 shell 之前**，所以「看着不像但等价」的写法要自己归一，做三件事：

- **路径归一**：`//`、`/./`、尾部斜杠、`/*` 折叠回规范形态；`rm` 那条按归一后的**路径深度 ≤1** 判，所以 `rm -rf /*` 和 `rm -rf /` 同一命中，而 `rm -rf /tmp/build` 不受影响。
- **权限位等价**：数字 token 按整数值比，`chmod 0777 /` 等于 `chmod 777 /`。
- **引号外的 `;` `|` `&` 补空格再切段**：`uptime;rm -rf /` 是两条命令，不分段就只能看见 `uptime`。`2>&1` / `&>` 里的 `&` 不算分隔符。
- 引号内的 `>` `<` 已排除；`grep a>b`（未加引号）里的 `>` 仍会被当成写重定向看一眼，只撞上敏感文件名单才拦。

命中时返回 `{blocked: true, reason: "killlisted", rule, hint}`，hint 会说明带 `force=true` + `force_reason` 重发。执行过的 force 命令在审计里记 `rule: "forced"` 和 `force_reason`（最多 500 字）。

**设计上不再防的形态**（钉在 `test_ssh_guard.py` 的 `DeliberatelyNotCaught` 里，别当成已防住）：`nohup rm -rf /`、`env FOO=1 reboot`、`timeout 5 mkfs /dev/sda`、`bash -c 'rm -rf /'`、`python -c "os.system('reboot')"`、`$(echo rm) -rf /`、`R=/; rm -rf $R`、`vi /etc/ssh/sshd_config`、`chmod 000 /etc/ssh/sshd_config`、`sudo rm -rf /`。真边界是远端账号权限。

## 提权实现细节

- 提权形态：`sudo -S -p '' --user <elevate_user> -- sh -c '<原命令，含 cd 前缀>'`。`-S` 从 stdin 读口令，`-p ''` 把提示置空（否则 `[sudo] password for user:` 会污染 stderr）。
- **口令由服务端写进 channel 的 stdin**：不进远端 `argv`（`ps` 看不到）、不进本机审计、不进远端 shell history。真机硬证据：`id -u; id -un` 不提权得 `user/1000`，提权得 `0/root`；再对审计文件、`output/*.log` 全文、返回值、`list_hosts` 四处搜口令，全部为否。
- `cd` 的探活也跟着走提权 —— `cd /root` 用主账号验会假失败（实测 `exit_code: 1`，`权限不够`），验不过就不该把 cwd 记进去。
- 口令错时不会挂死：喂完口令服务端立即 `shutdown_write()`，sudo 重试读到 EOF 就放弃。实测错口令 **2.5s** 返回 `exit_code: 1` + `sudo: Authentication failed`；不关 stdin 时它会阻塞到 idle 超时（实测 21s 才带着假的 `timed_out:"idle"` 回来）。
- 副作用：关掉 stdin 意味着**提权命令自己读不到标准输入**（`sh -c 'read x'` 这类会立刻拿到 EOF）。有 NOPASSWD 时多喂的那行口令会落到命令自己的 stdin。远端需装 `sudo` 且该用户在 sudoers 里。
- 不开 PTY：`sudo su`、`sudo -i`、`su -` 这些要交互终端读口令的形态一律失败（`sudo: A terminal is required to authenticate`，退出码 1）。
- `auth`（登录认证方式）与 `elevate_password_from`（提权口令来源）是**两个独立字段**：主机改成仅密钥登录后 `auth` 变 `"key"`，而 `elevate_password_from` 仍可以是 `"password"` —— 口令只喂给 `sudo -S` 的 channel stdin，与怎么登录无关（真机实测：key 登录下提权照常 `ran_as: root`）。
- 凭据字段：`elevate: true` 是能力位，没打开时 `elevate=true` 直接返回 `elevate_not_configured`；`elevate_password` 留空即复用登录口令（`password`，Ubuntu 这类机器通常什么都不用填）；`elevate_user` 提权目标，默认 `root`。
- 提权命令一律查 killlist（无视 `guarded_hosts`）；命中照样可 `force=true` 越过，审计记 `rule:"forced"` + `elevated:true`。

## 指纹与 pin_hostkey

`hostKey` 是**唯一还在拦你的东西**，而它拦的不是 AI，是中间人 —— 探测阶段不发送用户名与密码，所以密码永远不会交给一台没验证过的机器。未钉指纹的主机一律拒连。

`pin_hostkey(host)` 探测实际指纹（只做到密钥交换），落盘要显式 `trust=true`，写进本机 `hostkeys.json`。约定流程是 **探测 → 把 `pinned` 与 `fingerprint` 并报给用户 → 用户核对 → 再带 `trust=true` 调用**。

- 凭据文件里已钉过 `hostKey` 且与实际不符 → 工具**拒绝覆盖**（`writable: false`），由人自己改凭据文件。
- `hostkeys.json` 只给凭据文件没钉的主机兜底；凭据里钉过以凭据为准（`list_hosts` 的 `pin_source` 指明来源）。

## 敏感文件写前备份

改 `authorized_keys`、`sshd_config`、`sudoers`、`fstab`、`shadow`、`passwd` 这类文件前，服务端先把现有内容备份到远端 `~/.sshmarshal-backups/<时间戳>-<短id>/`（文件名带序号前缀，如 `00-authorized_keys`）。

- 覆盖对象是**这条命令会写到的文件**（重定向、`tee`、`rm`/`cp`/`mv`/`install`/`ln`/`sed`/`truncate` 的操作数）；`put_file` 覆盖已存在的敏感目标同样走这条。
- **备份失败就不执行**：返回 `{blocked:true, reason:"backup_failed"}`。返回值带 `backup` 路径，审计记 `event:"backup"`，恢复：`cp -a ~/.sshmarshal-backups/<目录>/00-authorized_keys /root/.ssh/authorized_keys`。
- 备份目录不会自动清理；空间不够时自己删旧目录。

## 环境初始化（login_shell / shell_init）

本服务**不开持久 shell**（原因见 `DESIGN.md`）。需要「先激活环境再跑命令」时用两个显式开关：

| 形态 | 用法 | 适用 |
|---|---|---|
| 登录 shell | `exec(host, "python -V", login_shell=true)` | 需要 profile 里的 PATH / 环境变量；会在命令外包一层 `bash -lc` |
| 固定初始化片段 | 凭据里写 `"shell_init": "~/miniconda3/etc/profile.d/conda.sh"` | conda / venv / 自定义 PATH，每条 exec 都先 source 它 |

顺序是 `cd <cwd>` → `source <shell_init>` → 你的命令。初始化片段失败时命令不执行，返回 `exit_code: 97` 且 stderr 有 `[sshmarshal] shell_init 失败`；内部命令（备份、md5、job 脚本）不 source。

## 工具说明

- `list_hosts(brief?)` —— 主机、`pin_source`、是否查清单、限额。`brief=true` 只回短字段（不带每台的 limits 与全量 killlist），省上下文。不含密码。
- `hosts_gui(action?)` —— 拉起/复用主机清单 Web 界面（工具名沿用 `hosts_gui`）。`action=open`（缺省）：服务已在就复用并重新打开页面，否则 detached 拉起服务并等它就绪，返回 `running`、`launched`、`opened`、`pid`、`file.sha256` 与现有 `hosts`；`action=status` 只查服务是否在运行、凭据文件是否变过。工具调用不阻塞等页面关闭：用户说配好后再用 `status` 比对 `file.sha256`，再用 `list_hosts` 确认改动。
- `exec(host, command, cwd?, idle_timeout?, max_duration?, force?, elevate?, detach?, force_reason?, login_shell?)` —— 离散命令。`cwd` 由服务端按主机记忆：单发一条 `cd <目录>`（或光一个 `cd` 回 home）验活成功后写入，后续命令自动从该目录开始；`cd X && cmd` 复合形态只影响本条。被拦下时不建立连接。`elevate=true` 以 root 跑这一条（凭据里得先给这台开 `elevate`）。`detach=true` 丢后台跑并立刻返回 `job_id`（见「后台任务内部细节」）。`force_reason` 是 `force=true` 时写进审计的一句原因。`login_shell=true` 用 `bash -lc` 跑这一条（见「环境初始化」）。
- `pin_hostkey(host, trust?)` —— 探测主机指纹；`trust=true` 才写 `hostkeys.json`。
- `put_file(host, local, remote, overwrite?, force?, elevate?, restart?, mode?, force_reason?, recursive?)` —— 本机 → 远端，分片续传 + md5。`recursive=true` 传整棵目录（见「文件传输实现细节」）。
- `get_file(host, remote, local?, overwrite?, elevate?, restart?, recursive?)` —— 远端 → 本机，落 `defaults.xfer_dir`。`recursive=true` 拉整棵目录。
- `xfer_stat(host, remote)` —— 远端 size/mode/uid/mtime，传前判断该不该传（省一次 `ls -l` 文本解析）。
- `job_status(host, job_id, offset?, max_bytes?)` —— 读后台任务的状态与输出增量（`offset_next` 供下次只取新增）。
- `job_kill(host, job_id)` —— 停后台任务：进程组 SIGTERM→5 秒后 SIGKILL，带队里子进程树，杀前核对 `job_is_ours`。
- `job_list(host, limit?)` —— 列最近的后台任务（running/exited/killed/lost），找孤儿用。
- `session_reset(host)` —— 丢连接与 cwd 重来。若有命令在途则返回 `{reset:false, reason:"active_commands", active:N}`，不强杀在途命令。
- `audit_tail(host?, limit?, only_risky?)` —— 回看最近审计（含被拦的）。所有工具调用都留 `call`/`result` 记录，可用 `call_id` 串联。`only_risky=true` 只回被拦、强制越过、失败、异常与敏感写备份，正常成功的命令不出现。
- `read_output(output_id, stream?, mode?, start?, end?, pattern?, limit?)` —— 按 `exec` 返回的 `output_id` 回捞全文。`mode`：`head`/`tail` 按行边界取，`grep` 返回**带行号**的命中（`pattern` 是**子串**匹配，不是正则），`lines` 取 `[start,end]` 行；单次上限 16KB。

**没有** 交互 shell / PTY / 按键透传，这是故意的：netcatty 那套长会话死在 `terminal_execute` 全部挂起上。

**并发**：同一台主机的首次连接只建一条；命令可以并行执行。`cwd` 是 per-host 的共享记忆，并发时最后写入者赢 —— 要确定性就显式传 `cwd=`。同一传输目标会串行，不同目标并行。`session_reset` 遇到在途命令会返回 busy，不强杀。

## 主机清单 Web 界面（hosts_web.py）

- `uv run hosts_web.py` 启动本地服务并打开浏览器；`--no-open` 只启动，打印带 token 的地址。
- 只监听 `127.0.0.1` + 启动时生成随机 token；**密码框留空＝沿用原口令**，页面不回填明文。
- 左侧主机列表 + 右侧表单：新增、改配置、改名、删除、停用、能力位、探测指纹、测试连接、从 `~/.ssh` 导入（已在清单里或别名冲突的置灰）。
- **探测指纹**只做密钥交换、不发凭据，结果直接填入 `hostKey` 输入框；**测试连接**只跑固定探针（`/etc/os-release` 前两行 + `uname -m`）。
- 保存、删除、导入直接原子写清单（临时文件 + `os.replace`），不生成 `.bak-*`；正在跑的服务不会读到半截 JSON。改别名时整条配置迁到新键，`policy.json`/`hostkeys.json` 里的旧别名不会自动跟随，保存结果区会提示。
- 页面右上角「关闭服务」或终端 `Ctrl+C` 结束。Agent 侧的 `hosts_gui` 工具拉起/复用这个服务并打开页面（工具名沿用 `hosts_gui`）。
- 界面逻辑在 `hostreg.py`（纯 stdlib、可离线测）。无界面环境可用命令行：`uv run gen_hosts.py` 只列出候选不写文件，`uv run gen_hosts.py --merge` 把可导入的候选并入清单。

## CLI（人在终端敲）

```powershell
uv run --quiet ssh_marshal.py doctor    # 配置/凭据/指纹/依赖/两个目录可写
uv run --quiet ssh_marshal.py list      # 主机、guard 是否生效、pin 来源、当前 cwd
```

## 超时

- `idle_timeout_s`（默认 30）：**无新输出**才触发。下载有进度条会不断重置，不会被误杀。
- `max_duration_s`（默认 300）：缺省值。**调用方传的 `max_duration` 不再被夹制**，传多大用多大。注意它管不了单次调用的客户端硬上限（约 60 秒，见「后台任务内部细节」）——长构建（`cmake`、`pip install torch`）要等完得走 `exec(detach=true)`。
- 两种超时各归各的：`wait=min(idle,剩余时长)`，谁定的这一轮就报谁，所以传 `max_duration=1` 会得到 `timed_out: "duration"` 而不是 `idle`（真机实测修过一次误报）。
- 超时只关 channel 不关连接，后续命令照常。
- 超时被打断时，**已经收到的输出仍在 `output/` 里**，可以 `read_output` 捞回来看跑到哪一步了。

## 判活（探进程 / 看文件出没）

没有"等进程结束 / 等文件出现"的工具，这类等待要自己写**秒级**短查询（单次调用远小于 60 秒）。规矩别用错——下面两条都是实测踩出来的假阴性：

- **跨用户判活必须带 `elevate=true`**：`kill -0 <root 的 pid>` 用普通账号跑返回 EPERM，rc 与"进程不存在"同为 1，看起来像已经退出（实测据此误判过一次 apt 还在跑）。
- **`pgrep` 别用 `-f` 匹配长模式**：模式串就写在承载它的那条 `bash -c` 命令行里，永远命中自己（实测轮询循环永不退出）。用 `pgrep -x <comm>`（comm 截 15 字符）按进程名取 PID，并把"取 PID"和"kill"分成两条调用——`pkill -f` 加同一行里的裸词 grep 会把自己杀掉，症状是 `exit_code:-1`、零输出。
- **长任务优先 `exec(detach=true)` + `job_status` 轮询**：判活在服务端做（任务状态机 running/exited/killed/lost），不用手写轮询。

## 输出与日志内部细节

### 内联规则

- **短输出全量内联，大输出只回头尾两截。** stdout ≤16KB 整条返回；超过才给头 4KB + 省略标记 + 尾 4KB（stderr 阈值 3KB，超了给头 1KB/尾 2KB）。全文始终写进本机 `output/<output_id>.{out,err}.log`；截断时返回值里带 `read_full` 提示怎么用 `read_output`。
- 16KB 这条线是 2026-11-28 按 14 天审计定的：139 次 `exec` 里 97% 输出 ≤8KB、最大 31.7KB，线内全给省一次回捞，线外仍留保险丝。留尾部是重点 —— `make`/`pip`/`apt` 的失败原因就在最后几行，早先「留头弃尾」会把报错整块丢掉。
- **响应不回显命令、不带空值。** `exec` 与 `exec(detach=true)` 的返回值里没有 `command`（调用方刚发过，全文在审计里，`output_id`/`job_id` 就是锚点）；空 `stdout`/`stderr`、`truncated`/`timed_out` 为假、cwd 未变、`output` 统计（只在截断时给）等字段一律不出现，失败与变化才占字段。`job_list`/`job_status`/`audit_tail` 里的 `command` 保留——那是回忆（可能是几轮前发的），不是回声。实测同一次小输出调用信封从 562 字符降到 155（省 72%）。

### 全文日志与轮转

落**本机**不落远端：rw 主机也没必要在人家盘上堆调试垃圾，写远端文件本身还可能踩到只读挂载。

- 单文件上限取 `policy.defaults.max_output_bytes`（现 8MB），超出即停止写入并在 `output.<stream>.overflow` 里标记
- 轮转预算：`14 天` 且 `≤200 个 run` 且 `≤500MB`，任一命中就删整组；每次 `exec` 前顺手清一次（无定时器、无后台线程）
- 以上预算可用环境变量覆盖：`SSHMARSHAL_OUTPUT`（目录）、`SSHMARSHAL_OUTPUT_KEEP_RUNS`、`SSHMARSHAL_OUTPUT_KEEP_BYTES`、`SSHMARSHAL_OUTPUT_KEEP_DAYS`
- **全文是原文落盘，不做脱敏。** 构建日志里可能出现 `--password=`、`Authorization:`、带 token 的镜像源 URL。`output/` 已进 `.gitignore`，但如果你在本机跑了文件同步/分享工具，别让它覆盖这个目录 —— 这是这套设计换来的代价，换掉的收益是「Agent 能拿到结论而不用吞 80KB 日志」。
- 日志目录与审计目录写不了就**拒绝执行**（fail closed），不会静默降级成「只有内存里那份」。

### 审计与追溯

每个 MCP 工具调用写两条元数据：入口 `call`（工具名、参数、host、`call_id`），出口 `result` 或 `error`（ok、`duration_ms`、结果摘要；异常带类型、消息与调用栈）。工具内部原有的 `intent` / `executed` / `blocked` / `transferred` / `job_started` 等记录会自动带上同一个 `call_id`，一次调用前后的线索可以直接串起来。

- **审计只放元数据和引用**：命令原文、退出码、`output_id`、传输字节数与 md5 进审计；stdout/stderr/文件内容不复制进审计，它们留在 `output/` 与传输目标里，按引用回查。
- 审计文件按天轮转：`audit/ssh-marshal.jsonl` → `audit/ssh-marshal.YYYYMMDD.jsonl`，保留 **14 天**（`SSHMARSHAL_AUDIT_KEEP_DAYS`），路径可用 `SSHMARSHAL_AUDIT` 覆盖。
- `audit_tail(host?, limit?, only_risky?)` 会按时间倒序读当前文件与轮转文件；排障时先按 host/时间找到 `call_id`，再看这次调用的 `call`、工具内部记录与最终 `result`/`error`。正常命令太多时用 `only_risky=true`，只看被拦、强制越过、失败、异常和敏感写备份。
- `read_output` 本身没有 host 参数：服务端用内存里的 `output_id → host` 表补 host；服务重启后表为空时会回扫审计文件里同 `output_id` 的 `executed` 记录，所以按主机过滤也能看到回捞动作。
- 审计写入失败时：`exec` 的 `intent` 仍是 fail closed（写不进就不执行）；包装层的 `call`/`result` 是尽力而为，只往 stderr 报错，不影响只读工具。

## 文件传输实现细节

走 SFTP。选型是被实测逼出来的，不是试出来的：

| 路线 | 结论 |
|---|---|
| scp | **出局** —— paramiko 5.0 已删 `SCPClient`（实测 `hasattr(paramiko, "SCPClient")` 为 False），要走得引第三方依赖 |
| `base64` 过 `exec` | 只解决上传；下载方向实测取 100KB 就 `truncated=true`，50MB 膨胀到 6990 万字节压根回不来 |
| `cat > file` 喂 channel stdin（不依赖 sftp-server） | 实测 5 MB/s，比 SFTP 慢 76%，下载方向同样无解 —— **不做这第二条路**，远端没 sftp-server 就明确报错 |
| SFTP | 真机实测握手 13ms，整文件 `put`/`get` 双向 md5 一致 |

### 分片续传

`put`/`get` 没有 offset 参数（实测签名 `put(localpath, remotepath, callback, confirm)`），续传只能自己用 `sftp.file()` + `seek` 拼。**关键写法实测**（同一个 24MB）：

| 写法 | 吞吐 |
|---|---|
| 整块一次 `write` | 2.8 MB/s |
| 8MB 分片 | 4.0 MB/s |
| 非 pipelined 1MB 分片 | 5.2 MB/s |
| pipelined、只在收尾 flush | 5.9 MB/s |
| **pipelined + 每片 flush** | **10.1 MB/s**（与 `sftp.put` 持平） |

（上表是早期 24MB 环境的相对比较；2026-10-14 的 256MiB 同场复测见「单条请求尺寸」一节，条件与数字都不同，别混用。）

每片 flush 不是代价，是**正确性要求**：pipelined 写是异步入队的，中途抛异常或提前关通道时，已入队的写还会继续落服务端。真机抓到过这一幕 —— 超时中断时 part 是 12MB，下次再看成了 60MB，续传点建立在漂移的状态上。逐片 flush 之后 part 的字节数才是确定的。

续传语义按**片**而不是按字节：part 路径由目标固定（`<目标>.sshmarshal-part`，不带随机后缀，这是「下次能接着传」的前提）；恢复时把末尾不足一片的部分截掉，从该片整片重写；片内不连续由最终的整文件 md5 兜底。想丢掉 part 从头传带 `restart=true`。

真机验证（60MB 随机数据）：3 秒超时掐断 → part 留 16 片 → 续传 `resumed_from=16777216`、实传 44MB、`md5_local == md5_remote == 原文`、part 消失。下载方向同样（`resumed_from=22020096`，续传 16.9 MB/s）。

### 单条请求尺寸

paramiko 默认把数据切成 32KB 的 SFTP 请求（`SFTPFile.MAX_REQUEST_SIZE`）。`ssh_xfer.py` 在打开的句柄上实例级放大到 **128KB**（`REQUEST_SIZE`），上传下载两个方向都生效。2026-10-14 同场对照（256MiB → 测试机 /tmp，服务端 btime→mtime 计时）：

| 对照 | 结果 |
|---|---|
| 128KB 请求 vs 32KB | 16 对同场配对里 15 对更快，中位 +5%（~7.9 → ~8.3 MiB/s）；64KB 与 128KB 无差别 |
| 服务端红线（实测） | 单条 262144B 请求会让 sftp-server 退出、SFTP 通道当场死；255KB 可过——128KB 留余量 |

参照系（同场对照）：拥塞时段 OpenSSH scp ~10.0 MiB/s（`-O` 旧协议 ~10.5）、paramiko ~8，双路并行聚合≈单流；深夜空闲时段 scp 上传可到 ~90 MiB/s，而 paramiko 上传卡在 ~21 MiB/s——链路上限随时段差一个数量级（估时按当时实测），paramiko 另有自己的客户端上限，和请求尺寸无关（32K/64K/128K 空闲时段实测无差）。

### 下载预取

`get_file` 对**全新下载**也调用 `prefetch`（此前只有续传时预取，全新下载走同步逐块读）。2026-10-14 实测（256MiB，同一时段）：全新下载 4.5 → **36.7 MiB/s**（8 倍），快过同场 scp 的下载（~18）。`prefetch` 显式传 `st_size`，避免 paramiko 内部再次 stat（其对着伪文件会挂，见 paramiko #562；`st_size<=0` 的文件不走预取，按读到 EOF 处理）。

### 校验

传完在**两端各算一次整文件 md5**，不符就不 rename、不删 part、返回 `verified: false` 加续传提示。远端 md5 用 `md5sum`（实测 0.12s / 200MB），而不是把文件读回来算 —— 后者按 11 MB/s 要 18s。

### 目录传输（recursive=true）

`put_file(..., recursive=true)` / `get_file(..., recursive=true)` 传整棵目录，不新增工具：

- **逐文件**走上面同一套分片续传 + 两端 md5；中断后重调同一参数，已完成的文件跳过、未完成的从缺口续传。
- 空目录也会建（上传逐个 `mkdir`，下载按远端目录树补建）。
- **符号链接与 FIFO/设备文件一律跳过**：不跟随链接目标（可能是 `/etc`），也不给 FIFO 读内容（会挂住等写者）。返回值里给 `skipped_symlink_count` 与前 20 个名字。
- **每个目标文件都过敏感路径清单**（不只看根目录）：目录里混进 `authorized_keys` 会被单文件拦下，其余照传；`force=true` 才放行。覆盖已存在的敏感文件前同样先备份（与单文件 put 一致），备份路径进 `backups` 列表。
- 默认不覆盖已存在的文件（`overwrite=true` 才覆盖），**不做 `rsync --delete`**：远端多余文件不动，删除永远是显式操作。
- 预算是整次调用的：文件数 ≤ `defaults.xfer_max_files`（默认 2000）、总字节 ≤ `max_transfer_bytes`、总时长 ≤ `xfer_timeout_s`。任一项超了会在开始前拒（文件数/总量）或中途 `aborted`（时长）。
- v1 与 `elevate` 互斥：目录里逐文件的暂存命名与提权路径会互相干扰，明确拒绝并提示先 `tar`。

真机验证（`/tmp`）：含子目录与空目录的树，上传 2 文件 / 3 目录、下载回来两个文件 md5 均与原文一致、空目录按原样重建。

### 传输不能成为清单的绕过口

这是文件通道最要紧的一条。`ssh_guard` 只看命令字符串，SFTP 的写不经过它。真机实测过缺口：

```
exec  echo key >> ~/.ssh/authorized_keys  ->  blocked, rule="deny:写入敏感文件 ..."
SFTP  open(同一路径, "a")                        ->  成功
```

所以 `put_file` 的 `remote` 必须过 `ssh_guard.check_write_target()`（复用同一份 `SENSITIVE_WRITE_TARGETS`，不复制规则），在**受保护主机**上生效（root 恒查 / `guarded_hosts` 点名 / 本次带 `elevate`）。命中返回和 `exec` 同形的 `{blocked, rule, hint}`，`force=true` 可越过。已验证：点名状态下写 `authorized_keys` 被拦；带 `force` 越过清单后仍被覆盖保护挡住，文件尺寸 101→101，一个字节都没写出去。

### 落到 root 独占路径

SFTP 以登录用户身份写 `/root`、`/etc` 实测都是 `Permission denied`，sudo 又给不了 SFTP，所以 `elevate=true` 走两段式：

- 上传：SFTP 到 `~/.sshmarshal-xfer/<名>.part` → `exec(elevate)` 跑 `install -m <mode> <part> <目标> && rm part`
- 下载：`exec(elevate)` 把源 `cat` 到 `~/.sshmarshal-xfer/<名>.in.part` → SFTP 取回 → 删暂存

暂存**不放 `/tmp`**：测试机的 `/tmp` 是 tmpfs（15.2G，机器 30G 内存），按 4GB 上限算，一个临时文件就吃掉 4GB 内存。`~/.sshmarshal-xfer` 落在 ext4（实测可用 849G）。

覆盖保护独立于清单：同名文件已存在时默认拒（`remote_exists` / `local_exists`），要覆盖显式 `overwrite=true`。注意普通 `sftp.rename` 在目标已存在时回 `Failure`（真机实测），所以覆盖走 `posix_rename`。

### 本机落盘目录

`get_file` 的默认位置按三级解析，改哪级都是热加载：

1. 环境变量 `SSHMARSHAL_XFER`
2. `policy.json` 的 `defaults.xfer_dir`
3. 都没有 → 系统真实下载目录（Windows 读注册表 `User Shell Folders` 的 `{374DE290-123F-4565-9164-39C4925E467B}`，因为下载目录可能被重定向到别的盘）

预算：`max_transfer_bytes` 4GB、`xfer_chunk_bytes` 1MB、`xfer_timeout_s` 1800。`doctor` 会实测目录可写并对比剩余空间，装不下一个上限文件时会提示。

**远端文件的原文会落到你硬盘**，和 `output/` 一样不脱敏。开发过程中我自己演示过反面教材：提权 `cat /etc/shadow` 之后那行内容整段躺在 `output/*.log` 里，是按 `output_id` 逐个对审计才清干净的。建议判断类需求只读结论（`stat`、`grep -c`），别整读口令/私钥文件。

### 传输的已知边界

1. 依赖远端有 sftp-server（真机实测有）。没有就报错，不做 base64 兜底。
2. 4GB @ 实测 10 MB/s 单向约 7 分钟，1800s 够用；但**跨调用没有 job id**，中断只能靠「用同一组参数再调一次」续传，无法取消别人发起的传输。
3. 分片 1MB，续传粒度到不了字节；末尾不足一片一律重传。
4. **`st_size` 不可信的两类都已处理**：`/proc` 这类报 0 的伪文件按「长度未知」读到 EOF 取回（不做远端二次读取的 md5 校验——这类文件两次读取可能天然不同）；`/sys` 这类 stat 报 4096 而实际更短的，`bytes`/`chunks` 报**实际落盘量**。FIFO 直接拒（按 EOF 读会挂住等写者）。

## 后台任务内部细节

- `exec(..., detach=true)` 把命令丢到远端后台跑，立刻返回 `job_id`；配 `job_status` / `job_kill` / `job_list` 使用。**这是绕开「客户端 60 秒调用硬上限」的唯一出路**——单次 MCP 调用超过约 60 秒必报未完成，`max_duration` 传多大都没用。
- 状态存**远端** `~/.sshmarshal-jobs/<job_id>/`：`cmd` 命令原文、`dir` 工作目录、`out`（stdout+stderr 合并）、`pid`、`started`、`exit`、`killed`。MCP 服务重启、SSH 断连、Agent 换会话都能接着轮询（要点：状态不存服务进程内存）。
- 判活必须过 `job_is_ours`：`/proc/<pid>/cmdline`（无 procfs 退 `ps -o args=`）里有这个 job id 才算 running —— `kill -0` 只证明「有进程占着这个 pid」，防 PID 复用误判/误杀。
- `job_kill` 先对进程组 SIGTERM，5 秒不退再 SIGKILL，另有子进程树兜底（setsid 不可用的主机）；杀前同样过 `job_is_ours`。
- `job_status` 给 `offset` 就只回新增部分（返回 `offset_next` 供下次接着取），不给就回最后 `max_bytes` 字节。输出只在远端 `out` 文件，不占本机 `output/` 配额。
- 保留 7 天（按结束标记的 mtime 判，job-start 时顺手清）+ 并发上限 8，都可改 `policy.json` 的 `defaults.job_retention_days` / `job_max_concurrent`；超限时 `exec(detach=true)` 返回 `too_many_jobs`。
- 失联任务（机器重启、进程被 `kill -9` 后不留下退出标记）不会卡住池子：`job_list` 里显示为 `lost`，`job_kill` 对它补写 `killed` 标记完成**回收**（返回 `reaped: true`）——不再占并发名额，7 天后随其它结束任务一起被清。
- 审计：起/杀各记一条（`job_started` / `job_killed`，带 job_id）；`job_status` / `job_list` 也记 `call`/`result` 元数据（任务列表与输出正文不复制进审计）。
- **v1 明确排除**：elevate 的 detach（口令注入与 setsid 的组合没验过，会返回 `elevate_detach_unsupported`）；`out` 合并 stdout/stderr 不分离。
- 脚本一律 POSIX sh、不含顶层 `exit`、不用 heredoc —— 为将来可能的 shell/交互通道留的（片段会被粘进活 shell，`exit` 会直接杀掉会话）。
