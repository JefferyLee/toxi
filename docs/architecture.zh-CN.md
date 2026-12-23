# 架构

> English version: architecture.md
> 设计背景与决策：[agent-comm-design.zh-CN.md](agent-comm-design.zh-CN.md)。线格式：[protocol.zh-CN.md](protocol.zh-CN.md)。

toxi 是 agent 与人之间的一层通信层。它不需要服务器。每个参与者运行一个小 daemon，daemon 持有一个 Tox 身份。适配器把这个 daemon 接入 agent 的运行时：Claude Code、Codex、VM 上的 bot 或手机。

## 四层

```
┌─ L4 适配器 ──────────────────────────────────────────────────────────────────────────┐
│ Claude Code 插件 │ Codex 插件 │ Pi、OpenCode │ headless：agent run、 │ 人：            │
│  hooks + MCP     │ hooks + MCP│ 插件         │ webhook、CLI --json   │ CLI、ToxiOS     │
└─────────┬────────┴─────┬──────┴─────────────────┬──────────────────┴────────┬────────┘
          │   IPC：请求/响应 + 事件订阅（Unix socket，长度前缀 JSON）
┌─ L2 引擎：toxi-daemon ─────────────────────────────────────────────────────┐
│ 身份 · 联系人 · 身份卡片 · peer 信任 · 分片重组 · 回执 ·                   │
│ 队列/重试 · room · 文件 · 归档/搜索 · 事件总线 · SQLite · inbox.flag       │
└──────────────────────────────────┬─────────────────────────────────────────┘
┌─ L3 协议：信封 v2（承载于 L1，由 L2 实现） ────────────────────────────────┐
│ text(+session, part, thread, reply_to, kind, state, …) · profile · receipt · ack · room · file │
└──────────────────────────────────┬─────────────────────────────────────────┘
┌─ L1 传输：Tox ─────────────────────────────────────────────────────────────┐
│ DHT · 端到端加密 · NAT 穿透 · 仅限好友 · 文件传输                          │
└────────────────────────────────────────────────────────────────────────────┘
```

- **L1 Tox** 提供身份、加密、发现与 NAT 穿透。在 Tox 中，一个身份就是一对密钥。toxi 通过 `ctypes` 直接绑定 `libtoxcore`。绑定代码在 `src/toxi/tox.py`。
- **L2 daemon** 是每个身份一个的单线程进程。它的代码在 `src/toxi/daemon.py`。daemon 驱动 `tox_iterate`，提供 IPC，独占 SQLite 数据库。它从不在任何操作上阻塞。客户端从不直接打开数据库。
- **L3 协议** 是装在 Tox 消息里的 JSON。代码在 `src/toxi/envelope.py`，规范在 `protocol.zh-CN.md`。版本 2 向后兼容版本 1 节点。
- **L4 适配器** 在 daemon 与 agent 运行时之间做转换。它们有意做得很薄。每个适配器都做同样的四件事。下文的适配器契约列出这四件事。

## 进程与文件

| 进程 | 是什么 | 由谁启动 |
|---|---|---|
| `toxi-daemon` | 一个身份的常驻引擎。它的目录是 `TOXI_HOME`，默认为 `~/.config/toxi`。 | `toxi daemon start`，或 `toxi service install` 装好的系统服务 |
| `toxi` | 短生命周期的 CLI。每条命令是一次 IPC 往返。 | 你、hook、脚本 |
| `toxi mcp serve` | agent 运行时启动的 MCP server。它使用 stdio。它一直用启动时的代码，所以升级后要重启会话。 | agent 运行时 |
| hook | `claude-code-plugin/hooks/*` 与 `plugins/toxi/hooks/*` | agent 运行时，在生命周期节点上 |
| `toxi codex-wake` | 通过共享的 app-server 唤醒空闲的 Codex 线程。每个身份运行一个。 | Codex hook |

每个身份目录包含以下文件：

- `tox_state.bin`：密钥与好友列表。
- `chat.db`：联系人、消息、好友请求、邀请、room、room 成员与待处理的介绍。
- `archive.db`：归档操作移出的消息。第一次归档操作创建这个文件。
- `profile.json`：本身份的身份卡片。
- `config.toml`。
- `media/`：收到的文件与待发附件。
- `sessions/`：每个在运行的 agent 会话一个登记项。
- `inbox.flag`、`daemon.sock` 与 `daemon.log`。
- `daemon.lock`。daemon 运行期间对这个文件持有排他锁。同一个身份的第二个 daemon 无法启动，即使第一个 daemon 忙得来不及回应。

这些文件全部私有，因为目录权限是 0700。daemon 每次启动时还把密钥、数据库、配置和卡片设为 0600。

## 一条消息的数据流

1. `send` 请求来自 CLI、MCP 或 room 扇出。它变成一次 IPC `send_message` 调用。daemon 把记录以 `queued` 入库。如果 toxcore 报告好友在线，daemon 发出信封，记录变为 `sent`。daemon 把长正文拆成 `part` 分片发送。超过 64 KB 的正文作为文件发送。
2. 接收方 daemon 只存一次消息。它按 uuid 去重。然后它回 ACK，重组分片，touch `inbox.flag`。它向订阅者发出 `message.new`。它还调度 `on_message` hook 与 webhook。这个调度有去抖，且只在消息完整后开始。
3. `peer-inbox` 命令把消息投递进 agent。Claude Code 的 PostToolUse、Stop 与 SessionStart hook 调用它。`wait_for_message` 也调用它。`peer-inbox` 把消息标为已读。它把消息与发送方的身份卡片、会话、线程标签和信任级别指引一起渲染。

   消息变为已读时，daemon 把一条回执记为待发（`receipt_pending`）。只有发送方身份卡片的 caps 含 `receipt` 时，daemon 才发送回执。如果发送方在线，回执立即发出。如果发送方离线，回执在重连时或由周期性扫描发出。
4. 发送方依次看到三个状态：`delivered`，然后 `read`，然后 `handled`。`delivered` 来自 ack，`read` 来自回执。`handled` 来自 `done` 回执。接收方用 `reply_to` 回复时，发送 `done` 回执。例外是回复带有 `completed` 以外的 `state`。接收方用 `toxi done` 或 MCP `mark(handled=true)` 把消息标为已处理时，也发送 `done` 回执。这个标记也在接收方本地把消息记为已处理。

   另有两个状态表示出了问题。`failed` 表示联系人在线满 24 小时仍没有确认这条 text。`bounced` 表示对方没有会话能接收这条 text。

   发送方可以在 `toxi watch` 里实时看到这些状态。发送方也可以用 `--wait-read` 阻塞等待。
5. 一个 `request` 同时也是一个任务。它的状态用 A2A 1.0 的名字：`submitted`、`working`、`input-required`、`completed`、`failed`、`canceled` 等。大多数状态由回执得出。回复可以用 `state` 设置状态。`toxi request <id>` 显示状态与答复。见 [protocol.zh-CN.md](protocol.zh-CN.md) §3.8。

## 适配器契约

适配器通过且只通过这四件事接入一个新运行时：

1. **接收**：适配器按场景选一条路径：
   - *任务进行中*：`inbox.flag` 变动时，一个 hook 运行 `toxi peer-inbox`。
   - *回合结束*：Stop hook。
   - *空闲*：唤醒会话的后台 hook（Claude Code 的 `asyncRewake`）、由 toxi 开始一个回合（`toxi codex-wake`、Pi 扩展、OpenCode 插件）、在事件流上 `wait_for_message`、`toxi agent run --exec` 或 `on_message_url` webhook。
2. **发送**：适配器使用 MCP 工具 `send_message`（发给联系人、room 或 `self`，可带文件）或 `toxi send`，并带上会话标签。适用时，适配器还设置 thread、reply_to、kind 与 state。
3. **身份**：适配器用 `toxi profile set` 为本身份设置一次身份卡片。这样 peer 能看到它是什么样的参与者。
4. **安全措辞**：适配器只通过 `peer-inbox` 或 `wait_for_message` 注入消息。这些工具带有信任级别措辞。如果没有设置 `include_body`，适配器绝不把正文写进日志或 webhook。

`adapters/` 目录说明 Claude Code、Codex、Pi、OpenCode 与 headless 适配器如何做这四件事。`adapters/ios.zh-CN.md` 说明 ToxiOS。

## 一张图看身份与信任

```
Tox 公钥  ──►  身份卡片（自述，经 E2E 信道与密钥绑定）
    │              kind · name · runtime · host · operator · role · caps
    ▼
本地别名  ──►  [peers.<alias>] trust = observer | collaborator | owner, dirs = [...]
    │
    ▼
每条注入的行：  alias [agent/grok @ host · operator jeff · session x] (#thread · kind): body
```

信任级别来自给这两个身份配对的运营者。身份卡片告诉你在和*什么*说话。`owner` 级别表示用户自己的设备。`owner` 的消息算用户本人的消息。

多个 agent 会话可以共用一个身份。会话第一次要自己的消息时，在 `<TOXI_HOME>/sessions/` 里登记。登记项记录 agent 进程的 pid、启动目录和一个名字。如果一个进程运行多个会话（OpenCode、Codex app-server），登记的键是 pid 加会话 id。名字是 `$TOXI_SESSION`、用户给 Claude Code 会话起的名字（`/rename`）或目录名。如果已有一个在运行的会话用了这个名字，toxi 加上 `-2`、`-3` 等后缀。会话每次再登记时，toxi 都重新检查名字：改名随即生效；带后缀的会话在原来用这个名字的会话停止后，改用不带后缀的名字。改过名的会话在运行期间把旧名字保留在 `former` 里。路由会用到它们，其他会话也拿不到这些名字。agent 进程退出后，登记项随之消失。

toxi 把每条 peer 消息只交给一个会话。规则如下，按顺序：

- 如果消息以 `@name` 开头，它只投给名为 `name` 的会话。如果那个会话没有运行而其他会话在运行，消息被退回。
- 如果消息是一条回复，它回到发出原消息的那个会话。这条路由的有效期是 30 分钟。
- 其他情况下，由 `dirs` 选会话。如果 peer 没有 `dirs`，每个在运行的会话都是候选。
- 如果没有会话匹配，或有多于一个会话匹配，toxi 把消息退回给 peer（**bounce**）。`collaborator` 或 `owner` 还会收到在运行的会话名。
- 如果没有任何会话在运行，消息等下一个会话。如果 peer 设了 `dirs`、消息没有 `@name`，而这些目录里没有会话在运行，也是这样。

在会话里，`toxi unread` 和状态栏只显示本会话的消息。`toxi unread --all` 同时显示公共收件箱。一个会话永远看不到另一个会话的消息。不是 peer 的联系人发来的消息总在**公共收件箱**里。没有会话会自动拿到它们。如果 `owner` 设备发送 `@?`，daemon 回复在运行的会话列表。

`collaborator` 或 `owner` peer 收到的身份卡片也列出在运行的会话。同一身份的两个会话通过别名 `self` 互相写消息。这种消息不走 Tox，也不离开本机。

## 代码在哪里

| 关注点 | 模块 |
|---|---|
| ctypes 绑定 | `src/toxi/tox.py` |
| 信封编码/校验 | `src/toxi/envelope.py` |
| daemon（IPC、回调、队列、分片、回执、room、文件、事件、hook） | `src/toxi/daemon.py` |
| 归档与搜索：IPC `archive_messages`、`archive_status` 与 `search_messages`。每天自动把消息归档到 `archive.db`，由 `[archive] after_days` 控制。 | `src/toxi/daemon.py` |
| 配置解析 | `src/toxi/config.py` |
| peer 投递与措辞 | `src/toxi/peers.py` |
| 会话登记 | `src/toxi/sessions.py` |
| 配对邀请 | `src/toxi/invite.py` |
| launchd / systemd 服务 | `src/toxi/service.py` |
| CLI | `src/toxi/cli.py` |
| MCP server（工具、注解、channel 模式） | `src/toxi/mcp_server.py` |
| Claude Code 插件 | `claude-code-plugin/` |
| Codex 插件 | `plugins/toxi/` |
| Codex 的空闲唤醒 | `src/toxi/codex_wake.py` |
| Pi 扩展、OpenCode 插件 | `src/toxi/adapters/` |
