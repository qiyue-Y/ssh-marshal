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

## 需求说明

AI时代，不会还有有人借助 finalshell 这种terminal 来手动管理服务器吧？要我说，直接在自己的 Agent 里直接让AI接管不就得了。所以这个 mcp 的就是为了让用户能在 AI 里管理服务器比较丝滑。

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
| **UI配置** | `hosts_web.py`：开一个网页在浏览器里对服务器做增改删、停用、探测指纹、测试连接、从 known_hosts 导入；Agent 用 `hosts_gui` 工具拉起/复用 Web 服务并打开页面 |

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

## 配置说明

1. `copy ssh_marshal_hosts.example.json ssh_marshal_hosts.json`，填真实凭据；或者直接用浏览器界面维护：`uv run hosts_web.py`。**凭据文件对服务端只读**：AI 与运行中的服务都不会写它，写只发生在你运行 Web 界面 / `gen_hosts.py --merge` 时。
   可用字段：`address` `port` `username` `auth`（`password`/`key`）`password` `key_path` `hostKey` `purpose`，提权三项 `elevate` `elevate_user` `elevate_password`（见「安全边界」），环境初始化 `shell_init`（见 [AGENTS.md](AGENTS.md)），以及能力位 `disabled` `critical` `xfer`。
   `auth: "key"` 时 `key_path` 可省略，缺省按 `~/.ssh/{id_ed25519,id_rsa,id_ecdsa,id_dsa}` 找；**带 passphrase 的文件私钥不支持**（改为问 ssh-agent，只取第一把 key；Windows 的 ssh-agent 服务默认停用，先 `Set-Service ssh-agent -StartupType Manual` 再 `ssh-add`）。
2. `copy policy.example.json policy.json`（首次；仓库只带模板，本机 `policy.json` 已在 `.gitignore` 里不入库）。`policy.json` 只剩三样：`defaults`（超时、输出上限与传输预算）、`killlist`（72 条不可逆动作清单）、`guarded_hosts`（非 root 主机里哪些也要查清单）。凭据里每台还能带能力位：

   | 字段 | 作用 |
   |---|---|
   | `disabled: true` | 临时停用这台：所有工具在**建立连接前**就拒（`reason: host_disabled`），不用删条目 |
   | `critical: true` | 这台**永远查 killlist**，等价于把别名写进 `guarded_hosts` |
   | `xfer: false` | 只执行、**禁止传文件**（`put_file`/`get_file` 直接拒）；`xfer_stat` 只读元数据仍可用 |

## 安全边界

服务只做三件事：**保持 SSH 连接**、**返回日志**、**注入密码**；没有命令白名单、没有审批流。命令过滤挡不住蓄意绕行的 AI，唯一保留的拦截是一张 72 条**不可逆动作清单**，定位是挡手滑，不是挡蓄意。

- **不可逆动作清单**：只在**受保护主机**上查——`username == "root"`、`critical: true`、被 `policy.json` 的 `guarded_hosts` 点名，或本次带 `elevate=true`。分五类：毁盘、断电、锁死自己、删数据/资源、就地改敏感文件。命中返回 `{blocked: true, reason: "killlisted", rule, hint}`；`force=true` + `force_reason` 一步越过，审计记 `rule:"forced"`。
- **敏感文件写前备份**：改 `authorized_keys`、`sshd_config`、`sudoers`、`fstab`、`shadow`、`passwd` 前先备份到远端 `~/.sshmarshal-backups/<时间戳>-<短id>/`；备份失败就不执行（`backup_failed`）。`put_file` 覆盖敏感目标同样走这条。
- **提权**：不开 PTY，`sudo su` / `sudo -i` / `su -` 一律失败；`exec(elevate=true)` 包成 `sudo -S -p '' --user root -- sh -c '<原命令，含 cd 前缀>'`，口令写进 channel stdin，不进 argv、审计、远端 history；提权命令一律查清单。错口令约 2.5s 返回 `exit_code: 1`（喂完口令即关 stdin，代价是提权命令自己读不到标准输入）。凭据里 `elevate: true` 开总开关，`elevate_password` 留空复用登录口令，`elevate_user` 默认 `root`。
- **主机指纹**：`hostKey` 是**唯一还在拦你的东西**，拦的是中间人而非 AI——探测只做到密钥交换、不发凭据，未钉指纹的主机一律拒连。`pin_hostkey(host, trust=true)` 才写 `hostkeys.json`；约定流程是探测 → 把 `pinned` 与 `fingerprint` 报给用户 → 核对后再带 `trust=true`。凭据里已钉且不符时拒绝覆盖（`writable: false`）。
- **已知边界**：清单会被包装器/解释器绕过（`nohup`、`bash -c`、`python -c` 等），`force=true` 一步就过，唯一地板是远端账号权限；指纹两步靠约定、不靠强制；密码解密后常驻服务进程内存；`output/` 原文落盘不脱敏。更多见 [ISSUES.md](ISSUES.md)。

完整清单、判定规则、实现细节见 [AGENTS.md](AGENTS.md)。

## License

MIT
