# ssh-marshal

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![M8ven Verified](https://m8ven.ai/badge/mcp/qiyue-y/ssh-mcp?variant=verified)](https://m8ven.ai/mcp/qiyue-y/ssh-mcp?s=readme)

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="ssh-marshal：让 AI 可靠地管理远程主机——常驻连接、全文日志、可回滚；右侧为一次 exec 调用的终端示意">
</p>

> 让 AI 通过 SSH 管理远程主机：常驻连接、全文日志、可回滚的 MCP 服务。

## 它是什么

一个本地 MCP（Model Context Protocol）服务，把「AI 跑一条远程命令」变成可靠操作：连接复用、输出全文落盘、长任务后台化、文件断点续传、敏感改动可回滚；主机清单有浏览器界面维护，凭据文件对服务端只读。

- 面向单人或小团队的少量自有主机，不替代 Ansible，也不做多租户平台。
- 边界是中立的：远端能做什么由那个账号的权限决定；服务端只拦「难以回滚」的手滑。

## 功能一览

| 能力 | 说明 |
|---|---|
| 13 个工具 | `exec` / `put_file` / `get_file` / `xfer_stat` / `job_*` / `session_reset` / `pin_hostkey` / `list_hosts` / `hosts_gui` / `audit_tail` / `read_output` |
| 连接与目录 | per-host 连接池 + keepalive；cwd 服务端记忆；`login_shell` / `shell_init` |
| 提权 | `sudo -S`，口令走 channel stdin（不进 argv、审计、远端 history） |
| 长任务 | `detach=true` + 远端 job 状态机，服务重启/断连后可续查 |
| 文件传输 | 分片续传 + 两端 md5；`recursive=true` 传整棵目录，软链跳过 |
| 输出与审计 | stdout ≤16KB 全量内联，更大只回头尾 + `read_output` 回捞；JSONL 审计带 `call_id`，`only_risky` 只看异常 |
| 安全与回滚 | 72 条不可逆动作清单；敏感文件写前自动备份；`force_reason` 留痕 |
| 浏览器配置 | `hosts_web.py`：增改删、停用、探测指纹、测试连接、从 known_hosts 导入；Agent 用 `hosts_gui` 工具拉起/复用 Web 服务并打开页面 |

## 请求怎么流动

![一次工具调用走完的链路：MCP 客户端 → ssh-marshal（连接池 / killlist 守护 / 写前备份）→ 远端主机；output/ 全文日志与 audit/ JSONL 落在本机](./assets/readme/workflow.svg)

## 快速开始

```powershell
copy policy.example.json policy.json   # 1. 策略文件：超时/限额 + 72 条不可逆动作清单
uv run --quiet ssh_marshal.py doctor   # 2. 自检配置、凭据、依赖与目录
uv run hosts_web.py                    # 3. 浏览器界面配置主机（或手工填 ssh_marshal_hosts.example.json）
```

接入 MCP 客户端（通用 `mcpServers` 写法，具体文件位置看你的客户端）：

```jsonc
"ssh-marshal": {
  "command": "uv",
  "args": ["run", "--quiet", "<仓库绝对路径>/ssh_marshal.py"],
  "env": { "SSHMARSHAL_HOME": "<仓库绝对路径>" }
}
```

重启/重载 MCP 客户端后生效（Qoder 里是 `/mcp reload`）。

## 文档地图

| 文件 | 内容 |
|---|---|
| `README.md` | 定位、快速开始、配置、工具与边界（本文件） |
| `AGENTS.md` | 给 Agent 的操作手册：改主机流程、拦截判定、超时/判活、输出/传输/审计细节、开发与测试 |
| `DESIGN.md` | 设计取舍（安全模型、并发、环境初始化） |
| `ISSUES.md` | 已知缺陷与实测边界 |
| `SUGGESTION.md` | 可改可不改的优化建议 |
| `todo.md` | 任务清单与验收标准 |

## 设计取舍

服务只做三件事：**保持 SSH 连接**、**返回日志**、**注入密码**。命令过滤挡不住蓄意绕行的 AI，却给每条正常命令加一轮往返，所以没有命令白名单、没有审批流。

唯一保留的拦截是一张 72 条的**不可逆动作清单**（`policy.json` 的 `killlist`）：毁盘、关机/断电、删数据、把 ssh 关掉、把自己锁在门外。命中后 `exec(force=true)` 一步就过，理由用 `force_reason` 记进审计。它的定位是「挡手滑」，不是「挡蓄意」；删数据的回滚靠快照或备份，不靠清单。

## 为什么不直接用 ssh / plink

| 之前（plink -batch） | 现在 |
|---|---|
| 每条命令重新握手认证 | 连接池 + keepalive，复用同一 transport |
| 密码出现在本机进程命令行（`-pw`） | 密码只在服务进程内存里 |
| 输出大到看不下，Agent 只能猜 | 全文落本机 `output/`，`read_output` 按行号回捞 |
| 无留痕 | 每条命令落 JSONL 审计，force 越过清单也记一笔 |
| 新主机要在两个文件各点一次头 | 可连 = 凭据文件里有这条（`policy.json` 不再列主机） |

## 配

1. `copy ssh_marshal_hosts.example.json ssh_marshal_hosts.json`，填真实凭据；或者直接用浏览器界面维护：`uv run hosts_web.py`。**凭据文件对服务端只读**：AI 与运行中的服务都不会写它，写只发生在你运行 Web 界面 / `gen_hosts.py --merge` 时。
   可用字段：`address` `port` `username` `auth`（`password`/`key`）`password` `key_path` `hostKey` `purpose`，提权三项 `elevate` `elevate_user` `elevate_password`（见「提权」），环境初始化 `shell_init`（见「环境初始化」），以及能力位 `disabled` `critical` `xfer`。
   `auth: "key"` 时 `key_path` 可省略，缺省按 `~/.ssh/{id_ed25519,id_rsa,id_ecdsa,id_dsa}` 找；**带 passphrase 的文件私钥不支持**（改为问 ssh-agent，只取第一把 key；Windows 的 ssh-agent 服务默认停用，先 `Set-Service ssh-agent -StartupType Manual` 再 `ssh-add`）。
2. `copy policy.example.json policy.json`（首次；仓库只带模板，本机 `policy.json` 已在 `.gitignore` 里不入库）。`policy.json` 只剩三样：`defaults`（超时、输出上限与传输预算）、`killlist`（72 条不可逆动作清单）、`guarded_hosts`（非 root 主机里哪些也要查清单）。凭据里每台还能带能力位：

   | 字段 | 作用 |
   |---|---|
   | `disabled: true` | 临时停用这台：所有工具在**建立连接前**就拒（`reason: host_disabled`），不用删条目 |
   | `critical: true` | 这台**永远查 killlist**，等价于把别名写进 `guarded_hosts` |
   | `xfer: false` | 只执行、**禁止传文件**（`put_file`/`get_file` 直接拒）；`xfer_stat` 只读元数据仍可用 |

## 指纹与 pin_hostkey

`hostKey` 是**唯一还在拦你的东西**，而它拦的不是 AI，是中间人 —— 探测阶段不发送用户名与密码，所以密码永远不会交给一台没验证过的机器。未钉指纹的主机一律拒连。

`pin_hostkey(host)` 探测实际指纹（只做到密钥交换），落盘要显式 `trust=true`，写进本机 `hostkeys.json`。约定流程是 **探测 → 把 `pinned` 与 `fingerprint` 并报给用户 → 用户核对 → 再带 `trust=true` 调用**。

- 凭据文件里已钉过 `hostKey` 且与实际不符 → 工具**拒绝覆盖**（`writable: false`），由人自己改凭据文件。
- `hostkeys.json` 只给凭据文件没钉的主机兜底；凭据里钉过以凭据为准（`list_hosts` 的 `pin_source` 指明来源）。

## 主机配置界面（hosts_web.py）

```powershell
uv run hosts_web.py              # 启动本地服务并打开浏览器
uv run hosts_web.py --no-open    # 只启动，打印带 token 的地址
```

浏览器界面，专门维护主机清单——**不经过 MCP，AI 碰不到**（凭据文件仍然只有你能改）：

- 只监听 `127.0.0.1` + 启动时生成随机 token；**密码框留空＝沿用原口令**，页面不回填明文。
- 左侧主机列表 + 右侧表单：新增、改配置、改名、删除、停用、能力位、探测指纹、测试连接、从 `~/.ssh` 导入（已在清单里或别名冲突的置灰）。
- **探测指纹**只做密钥交换、不发凭据，结果直接填入 `hostKey` 输入框；**测试连接**只跑固定探针（`/etc/os-release` 前两行 + `uname -m`）。
- 保存、删除、导入直接原子写清单（临时文件 + `os.replace`），不生成 `.bak-*`；正在跑的服务不会读到半截 JSON。改别名时整条配置迁到新键，`policy.json`/`hostkeys.json` 里的旧别名不会自动跟随，保存结果区会提示。
- 页面右上角「关闭服务」或终端 `Ctrl+C` 结束。Agent 侧的 `hosts_gui` 工具拉起/复用这个服务并打开页面（工具名沿用 `hosts_gui`）。

界面逻辑在 `hostreg.py`（纯 stdlib、可离线测）。无界面环境可用命令行：

```powershell
uv run gen_hosts.py            # 只列出候选，不写文件
uv run gen_hosts.py --merge    # 把可导入的候选并入清单
```

## 提权（elevate）

本服务**不开 PTY**，`sudo su` / `sudo -i` / `su -` 这类交互形态一律失败。提权走单条命令：`exec(host, command, elevate=true)`，服务端包成 `sudo -S -p '' --user root -- sh -c '<原命令，含 cd 前缀>'`，**口令写进 channel stdin**，不进远端 argv、不进本机审计、不进远端 shell history。

凭据文件里的三个字段（那文件只有你能写）：

| 字段 | 作用 |
|---|---|
| `elevate: true` | 能力位。没打开时 `elevate=true` 直接返回 `elevate_not_configured` |
| `elevate_password` | **留空即复用登录口令**（`password`）；Ubuntu 这类机器通常什么都不用填 |
| `elevate_user` | 提权目标，默认 `root` |

- **提权命令一律查 killlist**（无视 `guarded_hosts`）；命中照样可 `force=true` 越过，审计记 `rule:"forced"` + `elevated:true`。
- `auth` 与 `elevate_password_from` 相互独立：主机改仅密钥登录后，口令仍只喂 `sudo -S`。
- 错口令不会挂死：喂完口令即关 stdin，约 2.5s 返回 `exit_code: 1`；代价是提权命令自己读不到标准输入。

## 拦截边界

`exec` 对任何命令一律放行，只在**受保护主机**上查 72 条不可逆动作清单。受保护 = `username == "root"`，或凭据标了 `critical: true`，或被 `policy.json` 的 `guarded_hosts` 点名，或本次调用带 `elevate=true`。

五类命中：毁盘、断电、锁死自己、删数据/资源、就地改敏感文件。命中时返回 `{blocked: true, reason: "killlisted", rule, hint}`，带 `force=true` + `force_reason` 重发即可越过（审计记 `rule:"forced"`）。

完整清单、判定归一规则（路径/权限位/分段）与「设计上不再防」的形态见 [AGENTS.md](AGENTS.md#拦截判定)。

## 工具

- `list_hosts(brief?)` —— 主机、`pin_source`、是否查清单、限额。`brief=true` 只回短字段（不带每台的 limits 与全量 killlist），省上下文。不含密码。
- `hosts_gui(action?)` —— 拉起/复用主机清单 Web 界面（工具名沿用 `hosts_gui`）。`action=open`（缺省）：服务已在就复用并重新打开页面，否则 detached 拉起服务并等它就绪，返回 `running`、`launched`、`opened`、`pid`、`file.sha256` 与现有 `hosts`；`action=status` 只查服务是否在运行、凭据文件是否变过。工具调用不阻塞等页面关闭：用户说配好后再用 `status` 比对 `file.sha256`，再用 `list_hosts` 确认改动。
- `exec(host, command, cwd?, idle_timeout?, max_duration?, force?, elevate?, detach?, force_reason?, login_shell?)` —— 离散命令。`cwd` 由服务端按主机记忆：单发一条 `cd <目录>`（或光一个 `cd` 回 home）验活成功后写入，后续命令自动从该目录开始；`cd X && cmd` 复合形态只影响本条。被拦下时不建立连接。`elevate=true` 以 root 跑这一条（凭据里得先给这台开 `elevate`）。`detach=true` 丢后台跑并立刻返回 `job_id`（见「后台任务」一节）。`force_reason` 是 `force=true` 时写进审计的一句原因。`login_shell=true` 用 `bash -lc` 跑这一条（见「环境初始化」）。
- `pin_hostkey(host, trust?)` —— 探测主机指纹；`trust=true` 才写 `hostkeys.json`。
- `put_file(host, local, remote, overwrite?, force?, elevate?, restart?, mode?, force_reason?, recursive?)` —— 本机 → 远端，分片续传 + md5。`recursive=true` 传整棵目录（见「文件传输」）。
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

## 文件传输

走 SFTP，`put_file` / `get_file` / `xfer_stat` 三个工具：

- **分片续传**（1MB 片 + 每片 flush）+ 传完两端各算一次整文件 md5；想丢掉 part 从头传带 `restart=true`。
- `recursive=true` 传整棵目录（不新增工具）：逐文件续传 + md5、空目录重建、符号链接/FIFO 跳过、每个目标文件都过敏感路径清单、默认不覆盖已存在文件、不做 `rsync --delete`。
- `elevate=true` 走两段式：暂存 `~/.sshmarshal-xfer/` 再 `sudo install`；`get_file` 默认落 `defaults.xfer_dir`（三级解析：`SSHMARSHAL_XFER` > `policy.json` > 系统下载目录）。
- 预算：`max_transfer_bytes` 4GB、`xfer_chunk_bytes` 1MB、`xfer_timeout_s` 1800；`recursive` 另有 `xfer_max_files`（默认 2000）。
- 边界：远端需有 sftp-server；跨调用没有 job id，中断就重调同一组参数续传；v1 目录传输与 `elevate` 互斥。

**远端文件的原文会落到你硬盘**，和 `output/` 一样不脱敏 —— 建议判断类需求只读结论（`stat`、`grep -c`），别整读口令/私钥文件。

选型与实测（为什么不用 scp/base64、吞吐对照、128KB 请求上限等）见 [AGENTS.md](AGENTS.md#文件传输实现细节)。

## 后台任务（detach）

`exec(..., detach=true)` 把命令丢到远端后台跑，立刻返回 `job_id`；配 `job_status` / `job_kill` / `job_list` 使用。**这是绕开「客户端 60 秒调用硬上限」的唯一出路**——单次 MCP 调用超过约 60 秒必报未完成，`max_duration` 传多大都没用。

- 状态存**远端** `~/.sshmarshal-jobs/<job_id>/`，服务重启/SSH 断连/换会话都能续查；保留 7 天 + 并发上限 8（`policy.json` 可改）。
- `job_status` 给 `offset` 只回新增部分；`out` 是 stdout+stderr 合并；失联任务在 `job_list` 里显示 `lost`，`job_kill` 可回收。
- v1 明确排除：elevate 的 detach、stdout/stderr 分离。判活与回收细节见 [AGENTS.md](AGENTS.md#后台任务内部细节)。

## 输出与日志

**短输出全量内联，大输出回头尾两截。** stdout ≤16KB 整条返回；超过才给头 4KB + 省略标记 + 尾 4KB（stderr 阈值 3KB，超了头 1KB/尾 2KB）。全文始终写进本机 `output/<output_id>.{out,err}.log`；截断时返回值带 `read_full` 提示用 `read_output` 回捞。响应不回显 `command`、不带空值字段（失败与变化才占字段）。

- 轮转：`14 天` 且 `≤200 个 run` 且 `≤500MB`，任一命中删整组；单文件上限 `defaults.max_output_bytes`（现 8MB）。
- **全文是原文落盘，不做脱敏**（构建日志里可能出现口令、token）。`output/` 已进 `.gitignore`，别让文件同步工具覆盖它。日志或审计目录写不了就**拒绝执行**（fail closed）。
- 审计：每次工具调用记 `call` / `result` 两条 JSONL（带 `call_id`），`audit/ssh-marshal*.jsonl` 按天轮转保留 14 天；`audit_tail(only_risky=true)` 只看被拦、强制、失败、异常与敏感写备份。细节见 [AGENTS.md](AGENTS.md#输出与日志内部细节)。

## CLI（人在终端敲）

```powershell
uv run --quiet ssh_marshal.py doctor    # 配置/凭据/指纹/依赖/两个目录可写
uv run --quiet ssh_marshal.py list      # 主机、guard 是否生效、pin 来源、当前 cwd
```

## 已知边界

1. **服务端不再做任何权限判断**（除受保护主机的 killlist，而 `force=true` 一步就过）。同一台机器上「读一眼」和「`rm -rf`」的代价完全相同，唯一的地板是远端账号权限。
2. `hostkeys.json` 与凭据同属当前用户，Agent 用文件工具理论上能直接改它。`pin_hostkey` 的两步靠**约定和向用户回报**，不是强制。
3. 静态分析有地板：包装器与解释器能绕过（`nohup`、`bash -c`、`python -c` 等），这是主动取舍，不是漏匹配。
4. 引号内的 `>` `<` 已排除；`grep a>b`（未加引号）里的 `>` 仍会被当成写重定向看一眼，只撞上敏感文件名单才拦。
5. 密码解密后常驻服务进程内存。长期方案是全量转私钥认证。

更多已知缺陷与实测边界见 [ISSUES.md](ISSUES.md)。

## License

MIT
