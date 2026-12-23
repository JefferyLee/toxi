# toxi 线协议 v2 —— 好友消息信封

> English version: protocol.md
> 本规范对 toxi 家族的每个实现都有约束力。这些实现是 toxi 的 Python daemon、ToxiOS 的 Go daemon 和 ToxiOS 的 iOS app。参考实现是 `src/toxi/envelope.py` 和 `src/toxi/daemon.py`。测试 `tests/test_events.py`、`tests/test_threads.py`、`tests/test_rooms.py` 和 `tests/test_files.py` 是可执行的规范。设计背景见 `docs/agent-comm-design.zh-CN.md` §5 和 §11。

## 1. 传输

- 一条 Tox 好友消息（`TOX_MESSAGE_TYPE_NORMAL`）承载一个 JSON 信封。一条 Tox 好友消息最多 **1372 字节**。
- Tox 文件传输（`TOX_FILE_KIND_DATA`）承载文件。
- JSON 使用 UTF-8。非 ASCII 字符原样保留。它们不转义成 `\uXXXX`。
- 只有好友能发送。没有服务器。
- 节点的 Tox 公钥标识该节点。公钥是 64 位大写十六进制。节点的所有身份数据都关联到这把公钥。

## 2. 信封

```json
{"v": 2, "uuid": "550e8400-…", "type": "text", "ts": 1760600000, "data": { … }}
```

| 字段 | 类型 | 规则 |
|---|---|---|
| `v` | int | 协议版本。v1 对端发送 `1`。v1 对端只认识 `text`、`ack` 和 `contact_share`。 |
| `uuid` | string，**≤64 字符** | 发送方选定的 id。推荐使用 UUID4（36 字符）。接收方按这个 id 去重（`INSERT OR IGNORE`）。如果 id 超过 64 字符，接收方在*所有做 id 匹配的地方*把它截到 64 字符。这些地方是 uuid、`reply_to`、`ref_uuid`、分片 id 和文件 msg_uuid。如果 uuid 缺失，接收方自行生成一个。 |
| `type` | string | 见 §3。**接收方静默丢弃未知类型。它至多记录日志。** |
| `ts` | int | 发送方的 Unix 时间，单位为秒。只有当 `ts` 是数字、且不比现在晚 5 分钟以上时，接收方才保留它。否则接收方用自己的时钟。 |
| `data` | object | 内容取决于类型。**接收方忽略未知字段。**未知字段绝不是错误。 |

有些输入不是带 `type` 的 JSON 对象。例如其他 Tox 客户端发来的纯文本消息。接收方把这种输入当作 `text`，原始字节即 `body`。

## 3. 类型

### 3.1 `text`

| data 字段 | 类型 / 上限 | 含义 |
|---|---|---|
| `body` | string | 消息正文。此字段必填。 |
| `from_session` | ≤64 | 发送方的会话或项目标签。例如 Claude Code 的项目目录名。接收方把它显示为 `会话@别名`。 |
| `part` | `{id ≤64, i, n}` | 本信封是逻辑消息 `id` 的第 `i`/`n` 个分片（§4）。 |
| `thread` | ≤64 | 线程 id 或话题 id（`pr-412`）。 |
| `reply_to` | ≤64 | 本消息所回复的 `uuid`。它也可以是分片 id 或文件 msg_uuid。 |
| `kind` | `request` `report` `ack` `relay` `bounce` | 如果此字段缺省，消息是普通 `msg`。`request` 期待回复。`report` 是状态汇报。`ack` 只是"收到"。`ack` **绝不能产生通知或唤醒任何人**。`relay` 转述第三方的话（传闻）。`bounce` 告诉发送方某条 text 没有投递（见第 5 节）。节点绝不对 `bounce` 或 `ack` 退信。 |
| `needs_human` | bool | 必须由人来决定，不能由 agent 决定。 |
| `tags` | ≤8 个 ≤24 字符的字符串 | 自由标签（`WARN`、`OUTAGE`）。 |
| `room` | ≤64 | 本消息所属 room 的 id（§3.6）。 |
| `room_msg` | ≤64 | 同一条 room 消息的所有扇出拷贝共享的 id。 |
| `relayed` | `{name ≤64, ts}` | room 创建者用此字段转发 room 历史。此字段说明原消息的作者和时间（§3.6）。接收方把消息存为已读。接收方不提醒。 |
| `state` | 一个任务状态（§3.8） | 与指向一条 `request` 的 `reply_to` 一起出现：这条 text 设置那条请求的任务状态，正文是状态说明。没有 `reply_to` 时，接收方忽略它。 |

接收方必须做这些事：

- 每个 `uuid` 只存一次。
- **对收到的每条 text 发送 `ack`，重复的也要发。**`ack` 告诉发送方停止重试。
- 执行限流（§6）。
- 显示 `from_session` 以及线程标签和类型标签。
- 按上表的说明对待 `needs_human` 和 `relay`。

### 3.2 `ack`

`data: {"ref_uuid"}`。`ack` 是传输层的送达确认。发送方收到 `ack` 时，把 `ref_uuid` 从 `sent` 改为 `delivered`。节点绝不对 `ack` 发送 `ack`。

- 如果一条 text 在 `ack_timeout` 内一直没有 ack（状态 `sent`），发送方重发这条 text。`ack_timeout` 是 5 分钟。发送方只在联系人在线时重发。
- 与联系人的连接断开时，发送方把每条没有 ack 的 text 放回 `queued`。发送方启动时也这样做。重连后立即重发这些 text。
- 如果在线的联系人 24 小时都没有 ack 一条 text，发送方停止重发，并把它标为 `failed`。联系人离线的时间不算在内。迟到的 `ack` 仍把 `failed` 的 text 改为 `delivered`。
- `queued` 的 text 永不失败。它一直等到联系人连上。

### 3.3 `receipt`

`data: {"ref_uuid", "kind": "read" | "done"}`。节点只向 `caps` 含 `receipt` 的对端发送回执。回执绝不唤醒任何人。

- `read`：消息**已展示给人，或已送进 agent 的上下文**。发送方把 `ref_uuid` 标为 `read`。如果 ack 丢失，发送方同时把 `ref_uuid` 标为 `delivered`。
- `done`：接收方**已处理**该消息。"已处理"有两种含义。第一种含义是接收方用指向该消息的 `reply_to` 做了回复。这种情况下回执是自动的，除非这条回复把 `state` 设为 `working`、`input-required`、`auth-required`、`failed` 或 `rejected`（§3.8）。第二种含义是接收方显式地把消息标为已处理（`toxi done`、带 `handled` 的 MCP `mark`）。
- 发送方收到 `done` 时，把消息标为 `handled`。`done` 蕴含 `read`。之后到来的 `read` 绝不把 `handled` 降级。
- 如果节点不认识 `done`，它把收到的 `done` 当作 `read`。

对多段消息，`ref_uuid` 是分片 id。发送方标记每一个分片。对文件，`ref_uuid` 是发送方的文件 `msg_uuid`（§3.7）。

### 3.4 `profile`

```json
{"kind":"agent","name":"castle-op","runtime":"grok","model":"grok-4","host":"grok-vm",
 "operator":"jeff","role":"Power-Up-Chess ops bot","proto":2,"caps":["profile","session","receipt","part","task"]}
```

每个字符串 ≤120。`kind ∈ agent|human|service`。`caps` 最多 16 个字符串，每个字符串 ≤32。

- 节点在**联系人每次连上时**发送卡片，卡片每次变更时也发送。没有卡片的节点发送只含 `proto` 与 `caps` 的卡片（0.8.2 起）。没有 `caps` 时，联系人会一直扣住回执不发。
- 接收方为每个联系人保存最新的卡片。接收方用 `caps` 做能力门控。
- 节点启动时必须用自身构建刷新 `proto` 和 `caps`。它绝不能从保存的卡片取这些值。
- `sessions`（可选）：会话目录。它是最多 16 个 `{"name" ≤64, "about" ≤120}` 的列表：节点上正在运行的 agent 会话，以及每个会话的用途。对端在 text 开头写 `@name` 就能找到其中一个（§5）。节点只把它发给信任级别为 `collaborator` 或 `owner` 的对端，因为会话名可能透露项目名。名单变化时，节点重发卡片。卡片放不进一条 Tox 消息时，节点先去掉 `about` 字段，再去掉排在最后的会话。卡片里没有 `sessions`，表示没有会话在运行，或者节点不对这个对端公开会话。
- 卡片内容是自述的。但卡片走端到端加密信道。因此只有持钥者能发出它。

每个能力名说明节点**能接收并处理**什么。声明某项能力绝不要求节点发送对应字段。

| cap | 本节点…… | 因此对端可以…… |
|---|---|---|
| `profile` | 接受并展示卡片 | 发送它的卡片 |
| `session` | 存储并展示 `from_session` | ——。节点任何时候都可以发送可选字段。接收方忽略未知字段。 |
| `receipt` | 发送 `read` 和 `done` 回执，并理解收到的回执 | 期待 `read` 和 `handled` 状态 |
| `part` | 重组 `part` 分片 | 把长文本按分片发送，而不是按 `[i/n] ` 分条发送 |

只有 `part` 和 `receipt` 影响发送行为。`profile` 和 `session` 只是信息性的。

### 3.5 `contact_share`

此类型与 v1 相同：`{"tox_id"（76 位十六进制，必填）, "suggested_alias", "note"（可为空）}`。接收方绝不自动添加联系人。接收方把它存为待处理的介绍。用户手动接受它（`toxi accept-intro`）。

### 3.6 `room`

```json
{"op":"create","id":"457707e9-…","name":"p3-room",
 "members":[{"pk":"8FBE…","name":"ada"},{"pk":"A6CD…","name":"belinda-bot"}]}
```

**room 卡片**是应用层 room 的完整成员表。`id` 和 `name` ≤64。`members` 最多 64 项。每一项中，`pk` 是 64 位大写十六进制，`name` ≤64。

规则：

- 节点只接受联系人发来的卡片。
- 如果本地已有该 room，且它的 `created_by` 不是发送方的公钥，节点忽略该卡片。只有创建者修改成员。
- 如果节点自己的公钥不在 `members` 里，节点在本地删除该 room。这表示创建者移除了该节点。历史保留。
- 其他情况下，节点 upsert 该 room，并把 `created_by` 设为发送方的公钥。节点**整体替换**成员表。
- 成员连上时，创建者向该成员重发卡片。`add` 或 `remove` 之后，创建者向所有成员重发卡片。
- room 消息是普通 `text`。它的 `room` 是 room id。它的 `room_msg` 是每条逻辑消息一个新 id。
- 发送方把同一正文的拷贝发给每个是其联系人的成员。
- 没有传输层群组。如果两个成员互不是联系人，他们看不到彼此的消息。客户端应标出这一点。
- **新成员补历史**：
  - 创建者的卡片第一次送达某成员时，创建者把该 room 最近 20 条文本转发给该成员。
  - 每条转发的文本都是普通 `text` 信封。它带有 `relayed: {"name": <原作者>, "ts": <原时间>}`、`room`、`room_msg` 以及原来的线程、类型和标签。
  - `room_msg` 是原消息 id。信封 `uuid` 也是这个 id。因此接收方会对重复发送去重。
  - 接收方把转发的文本存为**已读**。接收方绝不为它提醒。
  - 如果接收方不认识 `relayed`，它看到的是创建者发来的普通消息。
  - 如果一条历史文本装不进一条 Tox 消息，创建者把它拆成 `part` 分片。每个分片的信封 `uuid` = `"<room_msg>:<i>"`，`part.id` = `room_msg`。
  - 创建者对所有成员都这样拆，不看成员的 caps。因此没有 `part` cap 的成员把每个分片存为一条单独的消息。
- 显示：节点把自己相同 `room_msg` 的扇出拷贝显示为一条。这一条显示每个接收方的状态。

### 3.7 `file`

```json
{"msg_uuid":"…","name":"shot.png","size":9085,"sha256":"…","from_session":"p3",
 "thread":"files","kind":"report"}
```

发送方在 `tox_file_send` **之前立刻**发出此卡片。该传输是 `name` 和 `size` 相同的 `TOX_FILE_KIND_DATA` 传输。

接收方在 300 秒内按（好友、清洗后的文件名、大小）匹配卡片和传输。卡片和传输**到达顺序不限**。匹配后，接收方做这些步骤：

- 它用私有权限保存文件。
- 它把该行的 id 设为发送方的 `msg_uuid`。因此回执和 `reply_to` 指向同一个 id。
- 它复制线程、类型和 room 字段以及 `from_session`。
- 它按扩展名给文件分类（image / voice / video / file）。
- 它校验 `sha256`。如果哈希不符，接收方保留文件，并加标签 `sha256-mismatch`。

文件没有 `ack`。

- 传输完成时，发送方把文件标为 `delivered`。完成信号是长度为 0 的分块请求。
- 如果接收方取消传输，文件为 `failed`。
- 如果链路断开，文件回到队列。重连后，传输从第 0 字节重新开始。

如果文本正文超过 64 KB，发送方按此方式把它作为 `.txt` 文件发送。发送方不把它作为 text 发送。

### 3.8 任务状态

一条 `request` 就是一个任务。任务 id 是这条请求的 `uuid`（多段请求用段 id）。状态采用 A2A 1.0 的名字：`submitted`、`working`、`input-required`、`auth-required`、`completed`、`failed`、`canceled`、`rejected`。终止状态是 `completed`、`failed`、`canceled` 和 `rejected`。

- 一条 text 用 `state` 设置状态，并用 `reply_to` 指向那条请求。这条 text 的正文是状态说明。
- 执行请求的一方可以设置 `working`、`input-required`、`auth-required`、`completed`、`failed` 和 `rejected`。发出请求的一方只能设置 `canceled`。
- 接收方忽略这些 `state`：来自不该设置它的一方的、针对非请求消息的、针对已处于终止状态的任务的。这条 text 本身照常存储和显示。
- 理解 `state` 的节点在 `caps` 里放上能力 `task`。发送方对所有对端都可以带 `state`：没有这项能力的对端忽略该字段，照常收到正文。
- 没有 text 设置过状态时，状态由回执推出：`delivered` 为 `submitted`，`read` 为 `working`，`done` 为 `completed`，`bounce` 为 `rejected`。
- 不带 `state` 的回复通过它的 `done` 回执（§3.3）设为 `completed`。带 `failed` 或 `rejected` 的回复不发 `done`：先到的 `done` 会把状态设为 `completed`。

## 4. 多段文本

发送方：

- 如果整个信封超过 1372 字节，且对端有 `part` 能力，发送方把 `body` 拆成分片。发送方按字符边界拆分。
- 发送方确定每个分片的大小，使每个分片的信封都放得下。这个大小包括 `from_session`、线程字段和最坏情况的 `part`。
- 发送方用各自的 `uuid` 和 `part: {id, i, n}` 发送每个分片。所有分片使用同一个 `id`。
- 如果对端没有 `part` 能力，发送方发送独立的 text，并加前缀 `[i/n] `。这是 v1 行为。
- 发送方分别跟踪每个分片的 `ack`。只有**每个**分片都收到 ack，逻辑消息才是 `delivered`。
- 收到针对分片 `id` 的 `receipt` 时，逻辑消息是 `read`。这个回执标记所有分片。

接收方：

- 接收方按（好友、`id`）缓冲分片。
- 接收方对**每个分片的 uuid** 发送 ack，但只在存下整条消息之后。接收方只放在内存里的分片没有 ack。因此接收方重启后，发送方会重发它。
- 一条逻辑消息只计一次限流。
- 所有 `n` 个分片到齐时，接收方存**一条**消息。它的 `uuid` 是 `id`。它的正文是按 `i` 顺序拼接的分片。它的元数据取自接收方看到的第一个分片。
- 如果 60 秒内分片没有到齐，接收方丢弃已有的分片，不回 ack。发送方在 `ack_timeout` 后重发没有 ack 的分片，接收方用重发的分片拼出消息。发送方必须重发没有 ack 的分片。
- 如果某个分片所属的 `id` 已经存过，接收方发送 ack 并忽略该分片。这种情况是迟到的重发。
- 如果总量超过 64 KB，接收方丢弃该消息，对它的分片回 ack（让发送方停止重发），并记住该 id。

通知：

- 接收方只在消息齐全时才通知。通知包括 hook 和唤醒。

## 5. 状态模型（发送方）

`queued` → `sent` → `delivered` → `read` → `handled`

- `queued`：联系人离线，或 toxcore 拒发了该消息。
- `delivered`：收到了 ack，或文件传输完成。
- `read`：收到了回执。
- `handled`：收到了 `done` 回执。
- `failed`：在线的联系人 24 小时都没有 ack 这条 `sent` 的 text。被拒收的文件传输也是 `failed`。节点在下一次投递时告诉发出这条 text 的会话，只告诉一次。
- `bounced`：收到了指向这条 text 的 `bounce`。没有会话接收这条 text。被退回的请求不算未完成。
- `queued` 的记录永远不会变成 `failed`。

周期性扫描在 `ack_timeout` 后重发没有 ack 的 `sent` text。扫描只在联系人在线时这样做。连接断开时，没有 ack 的 text 回到 `queued`。重连按发送顺序冲刷 `queued` 记录和欠下的回执。为决定是否入队，发送方在发送时向 toxcore 询问在线状态。发送方不使用缓存的标志。

节点在本地路由回复。这是节点行为，不是线路格式。节点按以下顺序应用这些规则：

1. 如果 text 以 `@name`、`@name@me` 或 `name@me` 开头，节点只把它投递给名为 `name` 的会话。`me` 是该节点卡片上的名字。名字是 `TOXI_SESSION`，否则是用户给 Claude Code 会话起的名字，否则是项目目录名。如果另一个在运行的会话已用了这个名字，节点加上 `-2`、`-3` 等后缀。那个会话停止后，本会话改用不带后缀的名字。会话改名后，在运行期间保留旧名字：`@旧名字` 和对它用旧名字发出的消息的回复仍然到达它，其他会话也不能拿走这个旧名字。匹配不区分大小写。
2. 否则，节点使用自己的记录：每条消息由自己的哪个会话发出。这个记录绝不上线路。节点把收到的 `reply_to` 投递给那个会话；或者投递给取走了 `reply_to` 所指消息的会话（例如请求的发送方撤回这条请求）；或者投递给最近在同一线程里与该联系人对话的会话。这个关联从节点收到这条消息时起 30 分钟有效。
3. 30 分钟之后，或没有这种关联时，节点按该对端配置的绑定投递。
4. 如果没有在运行的会话匹配，或有多于一个会话匹配，节点不投递这条 text。节点把它标为已处理，并给发送方发一条 `bounce`，`reply_to` 指向这条 text。`collaborator` 或 `owner` 对端还会收到在运行的会话名单。发送方改正 `@name` 后重发。例外：节点不对 `ack`、`bounce`、转发的历史或房间消息退信；一个会话都没在运行时（无头身份）也不退信。如果对端绑定了项目目录，而这些目录里现在没有会话在运行，节点也不退回它发来的不带 `@name` 的 text：这条 text 等那里的下一个会话（0.8.2 起）。不是 peer 的联系人发来的 text 留在公共收件箱。

发出消息的 `from_session` 是发送会话的名字。对端要指定那个会话，可以在文本开头写 `@` 加这个名字。

## 6. 上限与防滥用

| 项 | 上限 |
|---|---|
| 一条 Tox 消息 | 1372 字节 |
| 重组后的文本正文 | 64 KB。更大的正文走文件。 |
| 文件 | 100 MB |
| 每联系人入站文本 | 60 条/分钟。一条消息的分片只计一次。接收方丢弃超出的 text，且**不回 ack**。 |
| 入站好友请求 | 5 个/分钟 |
| 分片重组窗口 | 60 秒。之后接收方丢弃这些分片，不回 ack。文件元信息窗口是 300 秒。 |
| 字符串 | 见各字段的上限。截断过长的字符串。不要拒绝它。 |

非好友根本不能发送。Tox 强制执行这一点。密钥、数据库、配置、卡片和收到的文件都是私有文件（0600 / 0700）。

## 7. 配对（客户端可选）

`toxi pair` 生成邀请。邀请是 `{"v":1,"tox_id":<76 hex>,"name":<邀请方名字>,"nonce":<32 hex>,"exp":<unix>}` 的 base64url。邀请 10 分钟有效。邀请只能使用一次。

- 加入方用好友请求添加邀请方的 Tox ID。好友请求消息是 `{"toxi":"toxi-invite","nonce":…,"name":<加入方名字>}`。
- 如果请求带有有效的 nonce，邀请方自动接受它。邀请方用 `name` 命名该联系人。
- 其他好友请求仍然手动处理。
- 手机客户端可以把邀请显示成二维码。手机客户端扫描邀请二维码即可加入。

## 8. 兼容矩阵

| 对端 | 它认识什么 | v2 节点对它怎么做 |
|---|---|---|
| v1（今天的 ToxiOS、toxi ≤0.3.0） | `text`（只有 body）、`ack`、`contact_share` | 不发送 `profile`、`receipt`、`room` 或 `file`。把长文本按 `[i/n] ` 分条发送。对端忽略多出的 text 字段。 |
| v2 但缺某能力 | 它的 `caps` 声明的内容 | 按每项能力门控（`part`、`receipt`）。没有 `task` 的对端忽略 `state`，照常收到正文。 |
| v2 完整 | 以上全部 | — |

v2 节点必须无限期地与 v1 对端正常工作。v1 对端只失去新功能。v1 对端绝不丢失消息。
