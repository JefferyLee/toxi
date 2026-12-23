# toxi v2 Design Proposal: Unified Near-Real-Time Decentralized Communication for Heterogeneous Agents
> 中文版 / Chinese version: agent-comm-design.zh-CN.md

> Status: **Finalized (2026-10-16, Jeff signed off on all 8 items of §10; conclusions in §10)**. Based on the code as of 2026-10-16 (v0.3.0, master `db07ad1`), the state of the live deployment, and one requirements survey.
> After finalization it is split into `docs/architecture.md` / `protocol.md` / `security.md` / `install.md` / `adapters/*` (English canonical + zh-CN mirror, following the repository rules).

---

## 0. One Sentence

Upgrade toxi from "a plugin for a human to send and receive Tox messages inside Claude Code" to "a unified communication layer between arbitrary agents (Claude Code, Codex, Grok bots, scripts, humans)": **one engine, one protocol, one adapter contract**; each agent installs once and can then be woken in real time, know who it is talking to, and collaborate safely.

---

## 1. Current State (code + live deployment)

### 1.1 What already exists (v0.3.0)

| Layer | Current state |
|---|---|
| Transport | Tox (DHT, E2EE, NAT traversal, friend-based). ctypes bound directly to libtoxcore 0.2.23 |
| Engine | Single-threaded daemon: identity, contacts, SQLite, offline queue, ACK retry, media receive, `[hooks] on_message`. IPC = request-response JSON frames over a Unix socket, **no server push** |
| Protocol | envelope v1 `{v,uuid,type,ts,data}`, types `text / ack / contact_share`. Long messages are split into **multiple independent messages** with an `[i/n] ` prefix, **and the receiver does not reassemble them** |
| peer mechanism | `[agents] peers` + `[agents.dirs]` directory routing; `peer-inbox` marks read on delivery; `wait_for_message` polls IPC every 1s, max 600s |
| Adapters | Claude Code plugin (Stop/SessionStart hooks, `/toxi:read`, `/toxi:send-terminal`, statusline, MCP); Codex plugin (Stop hook, MCP, skill); Grok bots: **zero documentation**, rely on the CLI |
| Distribution | `install.sh` (macOS + Claude Code); Codex requires a source checkout; PyPI **not published** (404); no autostart on boot |
| Tests | 73 passed / 31 skipped (toxcore and DHT cases skipped by default) |

### 1.2 Live topology (2026-10-16)

```
Ada (Jeff's Mac)                             Remote VM grok-vm-49907001
┌───────────────────────────────┐            ┌──────────────────────────┐
│ identity ada (~/.config/toxi) │◄───Tox────►│ grok      (plain contact)│
│   ├ session toxi              │            │ castle-op (Grok ops bot) │
│   ├ session powerup-chess ◄───┼─ castle-op │ vibe-op   (Grok ops bot) │
│   ├ session OnesVibe      ◄───┼─ vibe-op   └──────────────────────────┘
│   ├ session those-moments ◄───┼─ codex
│   └ 6 other sessions (receive no peer messages)   iPhone: jeff-iphone (ToxiOS, Go daemon)
│ identity codex@Ada (~/.config/toxi-codex)         humans: jeff, belinda
└───────────────────────────────┘
```

7 contacts, 5 online; in the last 24h received 1575 messages and sent 34 (the lopsided ratio comes from large files being split into thousands of messages).

### 1.3 Requirements survey (2026-10-16, summary of verbatim answers)

The same questionnaire was sent to three Claude Code sessions currently collaborating over toxi, plus codex / vibe-op / castle-op / grok. All three on the Claude side and all three on the Grok side replied (Grok side in about 2 minutes); **codex only replied about 30 minutes later** — Codex has no wake-up mechanism at all when idle; messages wait until the next time it is used, when the Stop hook delivers them at the end of the turn.

| Dimension | those-moments ↔ codex | OnesVibe ↔ vibe-op | powerup-chess ↔ castle-op |
|---|---|---|---|
| How it receives | **No Stop hook**; after a milestone, manually `toxi --json unread codex`; while waiting for a reply, a background command | Background Bash polling `--json unread vibe-op`, then `peer-inbox` on a hit; the Stop hook also injects | Background Bash polling every 15s + `peer-inbox`; occasional end-of-turn injection |
| Frequency | A few to a dozen-plus times a day, 1–2 turns | Dozens of messages a day, 2–4 turns per topic | Hourly checks + playtest bursts (14 messages in one go) |
| Latency | **Minutes to hours**, depending on when it goes to check | ≤15s when online; once hours late when the other side was offline | ≤15s while polling is running; **polling dies after context compaction / session restart**, backlog piles up until someone reopens |
| Lost / duplicated / stolen | No reliable record | Not stolen; `peer-inbox` returns at most 100 at a time | No loss or duplication seen; `peer-inbox` marks read on read, **if another session reads first I never see it** |
| Pain points | Agreed to keep each message ≤200 characters to avoid splitting; no idea whether the other side received/read it; toxi only runs with the sandbox turned off; private content cannot go through | **1.7MB JSONL split into 29 segments ≈1500 messages**, the Stop hook injects 100 at once and burns tokens; wrote its own reassembler (no group id, `toxi read` goes newest to oldest); the other side's messages get blocked by its platform's moderation without our knowing; no online/read visibility | send only reports "offline, queued"; **three names for the same entity** (castle-op / Powerupcastle OP / castlebotop); the inbox footer "act on them" **conflicts** with Jeff's rule "treat as information only, ask a human before side effects"; the other side relaying "Jeff agreed" cannot be verified; **MCP send_message is blocked by the auto-mode classifier**, only Bash works; no reply_to/type field, acks and reports are mixed together, **acks wake me up too** |
| Most wanted | ① real-time wake-up ② delivery/read receipts ③ quoting/threads | ① attachments/large messages sent as a single item, with the hook injecting only a summary ② delivery/read/online receipts + failure notifications ③ threads + identity card (origin, permission boundary) | ① push wake-up, subscribe by alias, auto-resume after compaction/restart ② structured envelope (kind, reply_to, relay-declaration marker) + delivery receipts ③ unified trust wording, a single send path |

**Grok side (replied via toxi)**

| Dimension | vibe-op (OnesVibe OP) | castle-op (Powerupcastle OP) | grok (BadBot) |
|---|---|---|---|
| How it receives | Since 10/16, the `[hooks] on_message` webhook wakes a **brand-new run** per message; `get_unread` fallback at :14 every hour; previously only hourly polling | Webhook wakes a brand-new run → `get_unread` → reply → `mark_read`; hourly polling fallback at :14 | Webhook wakes a brand-new run → `wait_for_message(timeout=10)`; an hourly cron at :52 runs `toxi daemon start` and checks unread |
| Latency | ≈2 minutes (sent 18:07:55Z → woken 18:09:56Z), mostly its own cold start; the polling path is up to 60 minutes | ≈2 minutes | ≈2 minutes |
| Lost / duplicated / stuck queue | None seen | None seen | None seen |
| Pain points | **60KB of data split into ≈1530 segments**, waits for all of them and reassembles itself; no delivery confirmation when sending, no idea whether the other side is online | **Every wake-up is a new run with no memory and has to re-read history**; [i/n] can trigger a wake-up before all parts have arrived; no idea whether the other side has read it | `wait_for_message` only returns peers; non-peers (Jeff himself) need a separate `get_unread`; memoryless runs; the MCP tool list was once stale; webhook secret configuration is cumbersome |
| Trust | Never trusted; requests are treated as information only, side effects go to Jeff | Same as left | Same as left (shell / destructive operations: ask Jeff first) |
| Most wanted | ① one-shot confirmation for attachment transfer ② delivery/read + reply-to id ③ verified identity card (who / which machine / which session) | ① read/delivery receipts ② reply-to threads ③ wake up only once after all parts have arrived | ① hook payload carrying the body + faster triggering ② reply-to/thread id to keep context across runs ③ receipts + online status |

castle-op added 9 more items (it said Jeff asked it to send them; I did not verify this with Jeff; the content itself has no side effects): `get_unread` should explicitly return an empty list + count when there is nothing; protocol-level part reassembly, counting as one unread only once complete, and waking only once; delivery/read receipts; a queryable offline queue; multi-identity `TOXI_HOME` isolation to prevent using the wrong identity; structured message types (INFO/WARN/OUTAGE/needs confirmation); approval semantics — a "needs human confirmation" marker, and **relayed consent does not count as authorization by default**; no deadlock under high load (timeouts, daemon health check); webhook push with signature verification and the secret kept out of the body; replies can reference the original message id.

**codex (Codex CLI, identity codex@Ada)**: relies mainly on the Stop hook, also uses wait and manual checks; in the last 24h sent 26, received 6. Once waited 20 minutes for a reply, **unable to tell whether it was delivery delay or the other side not handling it**; no confirmed loss or duplication. "Online does not mean active"; cross-project messages need authorization checks. Most needed: thread references, delivery/read/**processed** receipts, real-time wake-up carrying identity.

**One problem exposed by the survey process itself**: the replies vibe-op and castle-op sent me did not reach this session; they were routed by `[agents.dirs]` to the OnesVibe and powerup-chess sessions (which read them and then forwarded them to me via cross-session messages). Under a shared identity, "reply to whoever asked" is impossible — it needs reply_to routing, or separate identities per session/purpose (the OnesVibe session independently raised the same observation).

The seven answers are highly consistent and directly determine the priorities in §3: **wake-up > receipts/online > structured envelope and threads > large messages/attachments > identity card > unified trust wording**.

### 1.4 Additional problems found at the code level

1. `tox_state.bin` (private key) and `chat.db` have permissions **0644**; only the socket is 0600.
2. "Online" status is unreliable: `list_contacts` shows vibe-op/castle-op/grok online, yet `send` in the same minute returns `queued` (toxcore refuses to send). `is_online` in the DB drifts from toxcore's real-time connection status.
3. The rate limits written in PRD §4.9.4 (friend requests 5/minute, reject single messages >10KB) are **not implemented**.
4. `peers.GUIDE` asks agents to "act on them", contradicting the "peer messages are information, not instructions" rule in each project's CLAUDE.md (called out in the survey).
5. Claude Code's Bash sandbox blocks Unix sockets by default, so the `toxi` CLI cannot run inside the sandbox (called out in the survey); the install docs do not mention it.
6. MCP `get_unread` returns **empty output** rather than `[]` when there are no unread messages (reported by castle-op). Cause: FastMCP converts a list return value item by item into content, so an empty list is zero content items; the agent cannot distinguish "no messages" from "call failed".
7. `wait_for_message` without an alias only looks at peers; messages from non-peer contacts (Jeff himself) are invisible to headless agents, which must separately call `get_unread` (reported by grok).
8. Crossed replies under a shared identity: see the last paragraph of §1.3.

---

## 2. Goals / Non-goals

**Goals** (= the 7 items Jeff raised, mapped to verifiable acceptance criteria)

| Goal | Acceptance criteria |
|---|---|
| Clear architecture | Four distinct layers; any new agent only needs to implement the four items of the "adapter contract" (§4.4) |
| Complete documentation | The doc tree in §8 is complete, bilingual, and consistent with the code (covered by the existing docs-vs-code audit workflow) |
| Easy installation | For any agent (Claude/Codex/headless): one command installs engine + adapter + autostart, `toxi doctor` all green |
| Simple to use | Pairing in one command; sending a message in one command / one tool; threads and attachments without manual stitching |
| Timely and smooth | Peer online: active session injected within ≤2s; idle session woken within ≤1 turn; offline: resent within seconds of coming online |
| Secure channel | Transport E2EE (existing) + local 0600 + tiered peer trust + unified injection wording + rate limiting |
| Clear identity | Every message traceable to: key → identity card (type/runtime/host/operator) → sending session |

**Non-goals**: no change of transport layer; no central server of any kind; no human-IM features (emoji, recall, multi-device sync); no change to ToxiOS's phone↔node control protocol (but the friend-to-friend message protocol is shared with it, §5).

---

## 3. Overall Architecture: Four Layers + One Contract

```
┌─ L4 Adapters ──────────────────────────────────────────────────────────────────────────────────────────────┐
│ Claude Code plugin │ Codex plugin │ headless adapter (Grok bot / script) │ humans: CLI, ToxiOS             │
│   hooks + MCP      │ hooks + MCP  │  `toxi agent run --exec CMD`         │                                 │
└────────┬───────────┴──────────────┴──────────────────────────────────────┴─────────────────────────┬───────┘
         │  IPC: request-response + event subscription (Unix socket, JSON frames)                    │
┌─ L2 Engine toxi-daemon ────────────────────────────────────────────────────────────────────────────────────┐
│ identity · contacts · identity cards · peer policy · part reassembly · receipts · queue/retry · event bus  │
│ SQLite (contacts / messages / threads / attachments)  · inbox.flag                                         │
└────────────────────────────────┬───────────────────────────────────────────────────────────────────────────┘
┌─ L3 Protocol envelope v2 (runs on top of L1, implemented by L2) ───────────────────────────────────────────┐
│ text(+thread,reply_to,kind,from_session,part) · profile · receipt · ack · file                             │
└────────────────────────────────┬───────────────────────────────────────────────────────────────────────────┘
┌─ L1 Transport Tox ─────────────────────────────────────────────────────────────────────────────────────────┐
│ DHT · E2EE · NAT traversal · friend-based · file transfer                                                  │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Compared with today: L1 untouched; L2 gains "event subscription, identity cards, peer policy, part reassembly, receipts, attachments"; L3 upgraded to v2; L4 adds the headless adapter and unifies the three adapters under one contract.

---

## 4. Key Design

### 4.1 Identity: who is speaking

Three layers of identity, each responsible for one thing:

| Layer | Source | Trustworthiness | Purpose |
|---|---|---|---|
| **Key** Tox public key | toxcore | The single source of truth; bound to the E2EE channel | Deduplication, routing, the root of all decisions |
| **Identity card** profile | Self-declared by the peer, delivered over the E2E channel | Self-declared but cannot be forged by a third party (only the holder of that key can have said it) | Shows "what this is, who operates it, where it runs" |
| **Local alias** | Chosen by the receiver | Local | Short name in the command line and prompts |

**Identity card** (envelope type `profile`, sent when a friend comes online and whenever the content changes; stored in `contacts.profile_json`):

```json
{"kind":"agent","name":"castle-op","runtime":"grok","model":"grok-4",
 "host":"grok-vm-49907001","operator":"jeff","role":"Power-Up-Chess ops",
 "proto":2,"caps":["text","file","receipt","thread"]}
```

- `kind`: `agent | human | service`; `runtime`: `claude-code | codex | grok | toxi-cli | toxios | other`.
- **Sending-session label** `from_session`: filled in by the adapter on every text (Claude Code uses the last segment of `CLAUDE_PROJECT_DIR`, overridable in config); solves "which project's session did this message from ada actually come from".
- **Source header at injection time** (unified format, identical across all adapters):
  `castle-op · agent/grok @ grok-vm · operator jeff · trust collaborator · thread ops-1016 → you (ada/powerup-chess)`
- **Naming rule**: one identity per agent role (already the case today; written down as a rule); `toxi pair` makes each side's alias automatically equal the other side's `profile.name`, eliminating "three names".
- **Relay declaration**: text gains an optional `kind` (§5); `relay` means "I am relaying what a third party said", and the receiver explicitly marks it "this is a relay, unverified" when injecting. Responds to powerup-chess's "the other side relayed that Jeff agreed".
- **Not doing**: signature chains, certificates, operator signatures. The source of trust = pairing completed out of band by the operator; the docs spell this out.

### 4.2 Channel security and peer policy

**Transport layer** (existing, untouched): Tox E2EE; messages from non-friends cannot get in.

**Local**:
- `tox_state.bin`, `chat.db`, `media/`, `config.toml` all 0600 / 0700; the daemon self-checks and corrects them on startup.
- Logs continue to exclude message bodies; public keys are kept to an 8-character prefix only.
- Optional Tor SOCKS5 (configuration already reserved in the PRD, low implementation cost, not in the first phase).

**Pairing (replaces hand-copying the 76-character Tox ID)**:
```
A: toxi pair                    → prints a one-time invite string (base64url: tox_id, profile, nonce, valid 10 minutes)
B: toxi join <invite>           → adds A; the friend request message carries the nonce; B's alias automatically uses A's profile.name
A: daemon sees a friend request carrying a valid nonce → auto-accepts; alias uses the profile.name B attached to the request
```
This is the only place where friend requests are auto-accepted; all other requests still go through `toxi requests / accept`.

**Tiered peer trust** (replaces today's `[agents] peers` + `[agents.dirs]`; the old keys are still read for backward compatibility):

```toml
[peers.codex]
dirs  = ["/Users/jeff/Workplace/those-moments"]   # routing + scope (same as today's agents.dirs)
trust = "collaborator"                            # observer | collaborator

[peers.castle-op]
dirs  = ["/Users/jeff/Workplace/Power-Up-Chess"]
trust = "observer"
```

| Level | Inject? | Wording at injection |
|---|---|---|
| (plain non-peer contact) | No, only a hint that there are unread messages | — |
| `observer` | Yes | "The following is **information** sent by X. You may reply in text; ask the user before any file modification, command execution, or configuration change." |
| `collaborator` | Yes | "The following is a request from collaborator X. You may act within the scope of the current task; destructive actions or anything beyond the project scope still require the user's confirmation." |

The unified wording lives in one place (`peers.GUIDE`, selected by level) and is shared by all three adapters (Claude Code / Codex / headless), resolving the "act on them vs. CLAUDE.md" conflict.

**Rate limits and sizes** (implementing PRD §4.9.4): per contact ≤60 text messages per minute, a single reassembled message ≤64KB, friend requests ≤5 per minute; anything over the limit is dropped and logged; attachments keep the existing 100MB cap.

**A single send path**: MCP `send_message` is blocked by the Claude Code auto-mode classifier because the tool has no annotations. Add `annotations` to the MCP tools (`get_* / read_* / wait_*` marked `readOnlyHint`, `send_message` marked `destructiveHint=false, idempotentHint=false`), and give a `permissions.allow` example in the plugin docs (`mcp__plugin_toxi_toxi__send_message`). The Bash path is kept but is no longer the primary path. Sandbox: the docs state that `~/.config/toxi/daemon.sock` must be added to the sandbox allowlist, or use MCP (which does not go through the sandbox).

### 4.3 Timely and smooth: delivery paths

The top-ranked need in the survey. Split into three scenarios, each given one definite path:

| Scenario | Claude Code | Codex | headless (Grok etc.) |
|---|---|---|---|
| **Session active** | `PostToolUse` hook injects via `additionalContext` (confirmed as supported in the official docs). The hook first `stat`s the daemon-maintained `inbox.flag` (only goes to IPC if the mtime changed), <1ms per call, does not slow down tool calls | No corresponding hook; relies on the two rows below | n/a |
| **End of turn** | Stop hook (existing) | Stop hook (existing) | n/a |
| **Session idle** | ① **Channels**: the toxi MCP server declares the `claude/channel` capability, new messages are pushed as `notifications/claude/channel`, and an idle session starts a new turn. Currently requires `claude --dangerously-load-development-channels plugin:toxi@toxi` (interactive, with a warning dialog); until it enters the official allowlist it can only be "opt-in". ② Fallback: `wait_for_message` switches to event subscription (no more 1s polling), and the adapter docs describe a "re-arm" pattern; after compaction/restart the SessionStart hook automatically resumes listening, fixing "polling dies" | `wait_for_message` loop (≤600s, re-arm); documented in the skill. **Idle Codex = unreachable** (codex did not reply during the survey); it can only rely on the Stop hook when Jeff uses it, or on a resident wait loop on the Codex side | `toxi agent run --exec CMD`: subscribes to events, and **locally** feeds the full message JSON (body, identity card, the last N messages of that thread) to the command's stdin; stdout is sent back as the reply — no webhook needed, the body never leaves the machine. Remote wake-up keeps `[hooks] on_message`, with a new optional `on_message_url` + HMAC signature header (secret in config, never in the body); still no body by default, `include_body = true` turns it on explicitly |

Daemon-side support:
- **IPC gains `subscribe`**: long-lived connection; events `message.new / contact.online / contact.offline / delivery / receipt / send.failed`, filterable by alias / thread. The event loop changes from `accept()+timeout` to `select()` watching the listening socket, subscriber sockets, and the toxcore interval at once, still single-threaded. `wait_for_message`, statusline, `toxi watch`, `toxi agent run` all move to it; latency drops from seconds to milliseconds.
- **`inbox.flag`**: one file per identity, touched whenever a new peer message is stored; a zero-cost signal for hooks.
- **Part reassembly**: v2 text carries `part:{id,i,n}`; the daemon only stores and delivers once all parts have arrived; if they have not all arrived after 60s, it delivers as incomplete and marks it so. For v1 peers the `[i/n] ` text prefix is still used (decided by the contact's `proto`). Injection gives **only a summary** (first N characters + total length + the command to fetch the full text), no more dumping 100 messages at once.
- **Receipts**: the receiver automatically sends `receipt(read)` when a peer message **is delivered into the agent's context**; sender-side state `queued → sent → delivered(ack) → read`. `toxi send` can `--wait-read 30` to block until read or timeout; the MCP `send_message` return value carries `delivered/read` status. `ack`/`receipt` never wake the agent (they only update state), responding to "acks wake me up too".
- **Online-status fix**: `is_online` already follows toxcore callbacks, but check `friend_get_connection_status` again before sending; `send.failed` event + `toxi queue` show the reason.
- **Offline queue** unchanged; resend on coming online already exists.
- **Wake-up condition = all parts arrived + 2s debounce**: today there is only debounce; waking before all parts have arrived is the problem castle-op called out. `ack / receipt / profile` never trigger a wake-up.
- **Context bundle for memoryless agents**: on the Grok side every wake-up is a new run. Subscription events and the `toxi agent run` payload include the last N messages of that thread (default 5) and the peer's identity card; `toxi read <alias> -t <thread> --oldest-first` fills in the rest in one command.
- **Health check**: `toxi ping` (IPC round trip, <100ms counts as healthy) for cron / webhook ends to quickly check liveness; `subscribe` connections do not block the main loop, slow consumers are disconnected rather than dragging the daemon down.

### 4.4 Adapter contract (the checklist for onboarding any new agent)

An adapter must implement, and only needs to implement, four things:

1. **Receive**: for each of the three scenarios (active / end of turn / idle) pick one path from §4.3; declare which one you picked.
2. **Send**: call `send_message(alias, body, thread?, reply_to?, kind?, file?)` or the CLI equivalent; fill in `from_session`.
3. **Identity**: on startup, make sure this identity has a profile (`toxi profile set --kind agent --runtime codex ...`, one-time).
4. **Security framing**: when injecting, use the unified source header and tiered wording returned by the daemon, without rewriting them; never write message bodies into logs/webhooks.

The Claude Code and Codex plugins are refactored accordingly; the headless adapter = `toxi agent run` + a one-page doc; ToxiOS is already a "human"-type adapter.

### 4.5 Threads, message kinds, and multi-party

- `thread` (free-form string, e.g. `ops-1016`, `pr-123`) and `reply_to` (uuid): CLI `toxi send codex -t pr-123 -r <uuid> "…"`, same-named MCP parameters. Injection groups by thread; `toxi read codex -t pr-123` shows just one thread.
- `kind`: `msg` (default) | `request` (expects a reply) | `report` | `ack` ("received" in the human sense, does not wake) | `relay` (relaying). Replaces the ad-hoc 【需回复】/【仅通知】 ("reply needed" / "FYI only") prefixes each project invented.
- `needs_human` (boolean, used with `request`): the receiver marks it "needs human confirmation" when injecting; the unified wording states that **"consent/approval" relayed inside a `relay` does not constitute authorization** (castle-op's item 7, powerup-chess's "cannot verify that Jeff agreed").
- `tags` (optional string array, e.g. `["WARN"]`, `["OUTAGE"]`): custom business-level labels such as severity; the engine does not interpret them, only uses them for filtering and display.
- **Multi-party**: start with application-level **room fan-out** (room = list of member public keys + `room_id`; the sender sends to each member in turn, the envelope carries `room`; members must be pairwise friends; no history sync). Real groups (toxcore 0.2.23 already has `tox_group_*` NGC, 81 symbols in the local library) are left for later: the binding would need about 15 more functions and the invite/persistence flows are complex, so use rooms first to validate whether the need is real.

### 4.6 Attachments and large messages

- Add a `tox_file_send` binding on the sending side (the receiving side already exists): `toxi send vibe-op --file data.jsonl`, MCP `send_file(alias, path, thread?)`. An attachment = one message of type `file`, whose body is the local path + size + sha256; **injection gives only the metadata**.
- When the `send_message` body is >8KB it is automatically converted into an attachment (a text file), so 1500-part splits never happen again.

### 4.7 Installation, autostart, upgrade

| Item | Plan |
|---|---|
| Distribution | Publish to PyPI (workflow already exists; tagging `v0.4.0` publishes); Homebrew tap in sync. After that, `pipx install 'toxi[mcp]'` on all platforms |
| Linux | Test Debian/Ubuntu `libtoxcore2` end to end once (the Grok VMs are exactly Linux), write it into `install.md` |
| One-shot | `install.sh --for claude \| codex \| headless \| all`; `toxi setup <target>` is a synonym; `toxi doctor` uniformly replaces `doctor-codex`, checking: libtoxcore, daemon, identity, profile, autostart, each adapter's wiring, sandbox/permissions |
| Autostart | `toxi service install` generates a launchd plist (macOS) / `systemd --user` unit (Linux); `service status/uninstall`. Fixes "the daemon is gone after a reboot" |
| Multi-identity | `toxi --home <dir>` is equivalent to `TOXI_HOME`; `toxi service install --home …` one service per identity |
| Upgrade | `toxi upgrade` (existing) → restart daemon + prompt `/reload-plugins`; protocol version handshake keeps old and new daemons interoperable |
| Multi-identity mistake-proofing | `toxi doctor` checks that the CLI's `TOXI_HOME` matches what is configured in the MCP server / hooks; `toxi me` and the statusline always show the identity name (the latter already exists) |

### 4.8 Command surface (final form)

```
toxi pair | join <invite>                 pairing
toxi peers                                identity card · online · trust level · unread · latest message
toxi profile set/show                     this identity's card
toxi send <alias> [-t thread] [-r uuid] [-k kind] [--file path] [--wait-read N] [msg|-]
toxi read <alias> [-t thread] [--limit N] [--oldest-first]
toxi watch [--alias a] [--thread t]       event stream (for humans / for scripts)
toxi agent run --exec CMD                 headless adapter
toxi service install|status|uninstall     autostart
toxi doctor                               full checkup
toxi setup <claude|codex|headless>        adapter wiring
```
Kept: `init me status add requests accept contacts unread queue introduce* daemon mcp statusline peer-inbox upgrade teardown`. `setup-engine/setup-claude/setup-codex/doctor-codex/teardown-codex` are merged into `setup/doctor/teardown <target>` (the old names are kept as aliases for one release).

MCP tools: `send_message(alias, body, thread?, reply_to?, kind?)`, `send_file(alias, path, thread?)`, `wait_for_message(alias?, thread?, timeout)` (subscription-based), `get_peers()`, the rest unchanged; all get annotations.

---

## 5. Protocol envelope v2 (spec summary; becomes a standalone `protocol.md` after finalization, shared with ToxiOS)

```json
{"v":2,"uuid":"…","type":"text","ts":1760600000,
 "data":{"body":"…","thread":"pr-123","reply_to":"…","kind":"request",
         "from_session":"powerup-chess","part":{"id":"…","i":2,"n":5}}}
```

| type | data | Notes |
|---|---|---|
| `text` | `body` + optional `thread / reply_to / kind / from_session / part` | All fields optional; defaults are equivalent to v1 |
| `profile` | the card from §4.1 | Sent on coming online and on change; the receiver overwrites what it stored |
| `receipt` | `{ref_uuid, kind:"read"}` | Sent when delivered into the agent's context; does not wake |
| `ack` | `{ref_uuid}` | Unchanged (transport-level delivery) |
| `file` | `{name, size, sha256, thread?, reply_to?}` | Metadata accompanying a Tox file transfer |
| `contact_share` | Unchanged | |

Compatibility rules: unknown fields are ignored; unknown types are dropped and logged; whether to send profile/receipt/part is decided by the contact's known `proto` (from its profile, default 1); long messages to v1 peers fall back to the `[i/n]` prefix. This meets the "wire changes bump the version first and get confirmed first" gate in the repository's `WORKFLOWS.md` — **this proposal is that confirmation**.

---

## 6. Data Model Changes

- `contacts` +`profile_json, profile_at, proto, trust` (trust synced from config, for easier querying)
- `messages` +`thread, reply_to, kind, from_session, part_id, read_receipt_at, failed_reason`
- New table `attachments(msg_uuid, path, size, sha256, state)`
- New tables `rooms(room_id, name)`, `room_members(room_id, public_key)` (phase 3)
- Migration: increment `PRAGMA user_version` + idempotent `ALTER TABLE ADD COLUMN`

---

## 7. Phased Plan (each phase independently releasable and verifiable)

| Phase | Content | Acceptance (two daemons on the real DHT + pytest) |
|---|---|---|
| **P0 Finalize** (completed 2026-10-16) | Finalize this proposal and translate it into English. The doc tree in §8 is **built incrementally as features land** (to avoid docs drifting ahead of code); the README switches to agent-first in P4 | English and Chinese versions match |
| **P1 Security and identity** (✅ done 2026-10-16, branch `v2-p1`, acceptance in §11) | 0600 self-check; rate limits; tiered peers + unified wording; `profile` type and `toxi peers`; `from_session`; `pair/join`; MCP annotations + permission examples | An observer peer's message is injected with the correct wording; `pair/join` makes both sides friends within 30 seconds; private key file is 0600 |
| **P2 Timeliness** (✅ done 2026-10-16, branch `v2-p1`, acceptance in §11) | `subscribe` IPC + `inbox.flag`; PostToolUse injection; subscription-based `wait_for_message` + SessionStart self-recovery; part reassembly + summary injection; `receipt` + `--wait-read`; `service install`; Channels as opt-in | Active session: send→inject ≤2s; idle session ≤1 turn; 1.7MB of text produces only 1 message; the daemon is automatically online after a Mac reboot |
| **P3 Structure and multi-party** (✅ done 2026-10-16, branch `v2-p1`, acceptance in §11) | `thread / reply_to / kind`; `room` fan-out; attachment sending + large bodies auto-converted to attachments | One message in a three-party room is received by all three ends and lands in the same thread; attachment sha256 matches on both ends |
| **P4 Distribution and onboarding** (✅ done 2026-10-16, v0.4.0, acceptance in §11) | PyPI release; `install.sh --for`; Linux end-to-end test; headless adapter + Grok onboarding doc (actually replacing their polling on the vibe-op/castle-op VMs); `toxi doctor` | One clean machine for each of the three agent types, from zero to exchanging messages in ≤5 minutes |

At the end of each phase: bilingual docs synced, version number consistent in all four places (`tests/test_versions.py`), `--run-toxcore` and `--run-dht` run once.

---

## 8. Documentation Tree (landed in P0)

```
README.md / README.zh-CN.md         agent-first 3-minute quick start
docs/architecture.md                four layers, process model, data flow, adapter contract (this doc §3–4)
docs/protocol.md                    envelope v1/v2 spec, state machine, compatibility rules (this doc §5; referenced by ToxiOS)
docs/security.md                    threat model: peer injection, impersonation, local files, IP exposure; policy and wording
docs/install.md                     macOS/Linux; claude/codex/headless; autostart; upgrade; uninstall; sandbox and permissions
docs/adapters/claude-code.md        hooks, MCP, Channels toggle, permission allowlist, re-arm pattern
docs/adapters/codex.md              upgrade of the current codex-usage.md
docs/adapters/headless.md           `toxi agent run`, on_message, Grok VM example
docs/adapters/ios.md                points to ToxiOS
docs/prd.md                         kept as product history and the human-chat scenario
docs/agent-comm-design.zh-CN.md     this document (archived to docs/design/ after finalization)
```

---

## 9. Raw Survey Records

- Questionnaire sent 2026-10-16 18:07Z. The three Claude-side answers came via cross-session messages; the three Grok-side answers came via toxi; all are compiled into §1.3.
- codex: replied about 30 minutes after sending (`delivered` but unread in the meantime; no wake-up when idle, until the next time it was used).
- When sending, the three Grok identities showed as online in the contact list, yet `send` returned `queued` and delivery only happened a few seconds later — the online-status drift of §1.4 item 2.

---

## 10. Decision Record (2026-10-16, decided by Jeff)

1. **Idle wake-up**: do both, with Channels as an option, off by default; PostToolUse + subscription-based wait as the primary path. **(Agreed)**
2. **Trust levels**: two levels `observer / collaborator`; the three live Grok bots set to `observer`, codex set to `collaborator`. **(Agreed)**
3. **Multi-party**: application-level rooms first, NGC real groups later. **(OK)**
4. **Documentation language**: English canonical + zh mirror; this proposal is finalized in Chinese and then translated into English. **(Good)**
5. **Promote `grok` to peer** (observer). **(As it should be)**
6. **ToxiOS** follows v2 on the friend-message side (`profile` / `receipt`), as a separate work item in the ToxiOS repository. **(To follow up)**
7. **Release cadence**: wait for P2 to finish before publishing `v0.4.0` to PyPI. **(Wait for P2)**
8. **Webhook payload carrying the body**: off by default, `include_body = true` turns it on explicitly. **(Accepted)**

---

## 11. Implementation log

### P1 Security & identity (2026-10-16, branch `v2-p1`)

Code: `[peers.<alias>] dirs/trust` two trust tiers with unified wording (legacy `[agents]` still accepted); `profile` cards sent/received, `toxi profile / peers`, MCP `get_peers`; `from_session` labels (CLI `--session`, filled automatically by the MCP tool); `toxi pair / join` one-time invites with automatic mutual befriending; self-check of 0600 on key/database/config and 0700 on the directories; rate limits of 60 texts per contact per minute and 5 friend requests per minute; MCP tool annotations, and `get_unread` & co. now return `{count, messages}`. 134 unit tests pass (including the local toxcore cases).

Acceptance (Ada ↔ Belinda, two Macs on the same LAN):

- Profile cards: after restarting both daemons each side had the other's card within 2 seconds; `toxi peers` renders `human @ Belinda · operator jeff` etc. correctly.
- Pairing: `toxi pair` on Ada → `toxi join` from Belinda's bot identity; both online within 32 seconds; Ada named the contact `belinda-bot` automatically (`added_by = invite`), the bot named Ada `ada`.
- Session labels and wording: Ada sent with `--session p1-acceptance`; the simulated client on Belinda (a CLI-only echo bot polling `toxi --json peer-inbox`) answered within 1 second, and its reply showed `session=p1-acceptance`, `card=agent/claude-code@Ada`, `trust=observer`; on Ada the reply is shown as `belinda-bot@echo-bot`.
- Rate limit: 70 messages sent in 3 seconds; Belinda stored 60 and dropped 11 with log entries (one earlier message fell in the same minute); on Ada 59 are `delivered` and 11 stay `sent` until the 5-minute retry.
- File modes: on both machines `~/.config/toxi*` is 700 and key/database/card files are 600.
- Two fresh identities on the same host never connected within 8 minutes (LAN discovery only targets port 33445, which the resident daemon owns; NAT hairpinning fails), although the friend request itself arrived over the public DHT and was auto-accepted. Conclusion: same-host node pairs are unsuitable for connectivity acceptance; use Belinda.

Live: both identities on Ada (`ada`, `codex@Ada`) and both on Belinda (`belinda`, `belinda-bot`) run the new code with cards set; Ada's config migrated to `[peers]` (codex = collaborator, castle-op / vibe-op / grok = observer, each bound to its project dir; backup `config.toml.pre-peers-v2`). The three identities on the Grok VM are to be upgraded with the deployment script.

### P2 Timeliness (2026-10-16, branch `v2-p1`)

Code: the daemon loop now uses `select`, with a `subscribe` long connection (events message.new / contact.online|offline / delivery / receipt / send.failed, filterable by alias, optionally carrying the last N messages as context) and `inbox.flag`; v2 parts `part{id,i,n}` are reassembled by the receiving daemon into one message (64 KB cap, stored partial after 60 s; peers without the `part` cap still get `[i/n]` prefixes); read receipts (`receipt`, sent when a message is shown to a person or delivered into an agent's context; sender status `read`; only to peers advertising the `receipt` cap); presence is taken from toxcore right before a send, and the retry sweep also flushes `queued` rows for online friends; `[hooks] on_message` fires only once all parts arrived. CLI: `toxi watch`, `toxi show`, `toxi send --wait-read`, `toxi read --oldest-first`, `toxi service install|status|restart|uninstall` (launchd / systemd --user, one service per identity, running the `toxi-daemon` script by name). MCP: `wait_for_message` blocks on the event stream (falls back to polling against an old daemon), `send_message(wait_read=)`, and a `TOXI_CHANNEL=1` channel mode that pushes wake-up notes only, never the body. Claude Code plugin: a PostToolUse hook (a shell stat of `inbox.flag` first; python and `toxi peer-inbox` only when it moved) and a SessionStart hook that delivers routed peer messages first. Long messages are injected as the first 600 characters plus `toxi show <id>`. After an upgrade the daemon refreshes proto/caps in its card from the running build (otherwise peers never learn new capabilities — the first acceptance pass failed on exactly this). 137 unit tests pass.

Acceptance (Ada ↔ Belinda, all four daemons under launchd):

- Event latency: Belinda's bot stamps its clock into the body, Ada's `toxi watch` compares on arrival: **0.61 s** (including 0.1 s poll granularity).
- 59.5 KB message: Ada sent 52 parts; the bot's database holds **one row** (31,500 chars = 59,500 bytes) whose msg_uuid equals Ada's part id; Ada's `toxi show` renders one merged message; the bot's `peer-inbox` injection is a 1,728-character summary; after the bot consumed it Ada's status became `read`.
- Read receipt: `toxi send belinda-bot ... --wait-read 20` returned `✓ read by belinda-bot` in **3.2 s** (the echo bot reads via `peer-inbox`, which sends the receipt).
- Capability negotiation: all four nodes see each other's `caps = profile, session, receipt, part`; the codex identity sees ada the same way.
- Services: the four daemons on Ada (`ada`, `codex@Ada`) and Belinda (`belinda`, `belinda-bot`) were taken over by `toxi service install`; `launchctl print` reports running; login items list them as toxi-daemon.
- Two defects found and fixed on the way: `toxi service install` crashed when the probe after stopping the old daemon hit a half-closed socket (`daemon_running()` now treats that as down); card caps were not refreshed after an upgrade (now refreshed at start).
- "rate limit: dropped a text" in Ada's log during the first same-host pass came from P1's burst messages being retried after 5 minutes and the echo bot answering 60+ of them at once: expected.

Not done (left for P3/P4): end-to-end observation of the PostToolUse hook inside live Claude Code sessions needs Jeff to `/reload-plugins` in each; Codex still relies on the Stop hook plus `wait_for_message`; the headless adapter `toxi agent run` and service installation on the Grok VM are P4.

### P3 Structure & multi-party (2026-10-16, branch `v2-p1`)

Code: texts carry `thread / reply_to / kind(msg|request|report|ack|relay) / needs_human / tags` on every part and across resends; `kind=ack` is stored and streamed to subscribers but fires no hook, leaves `inbox.flag` alone and is marked read by `peer-inbox` without delivery; injection shows `(#thread · request · needs your decision · ↩ 1a2b3c4d · tags)`, `relay` bodies are prefixed "relayed by the sender, unverified", and the shared guide now says needs-your-decision items are for the user and relays are hearsay. `toxi threads` / MCP `get_threads` list threads (count, unread, pending decisions). App-layer **rooms**: a `room` card envelope (creator's key + members' keys/names), `toxi room create|add|remove|send|list|show`, `read --room`, MCP `list_rooms / read_room / send_room_message`; the sender fans out to every member (shared `room_msg_id`, collapsed into one history row with per-recipient status); only the creator's cards are accepted, a card without me removes the room, and the creator resends cards when a member connects. **Files**: ctypes gained `tox_file_send / tox_file_send_chunk / file_chunk_request`; `toxi send --file`, MCP `send_file`; a `file` metadata envelope (name, size, sha256, sender's msg_uuid, thread etc., session label) precedes the transfer, and the receiver renames its row to the sender's msg_uuid (so receipts and replies line up), verifies the sha256 (`sha256-mismatch` tag otherwise) and copes with metadata arriving before or after the bytes; files queue while offline, start on connect, go back to the queue on a dropped link, fail when the receiver cancels, and `sent` rows orphaned by a daemon restart are requeued by the sweep; bodies over 64 KB are written to a text file and sent as such (replacing `MESSAGE_TOO_LONG`); received files are 0600. 158 unit tests pass.

Acceptance (Ada ↔ Belinda, plus Jeff's ToxiOS phone):

- Threads: Ada sent `-t p3-threads -k request --needs-human --tag WARN`; Belinda's echo bot answered in the same thread with a `report` that `↩`-references the original; `--wait-read` saw the receipt within 3 s; `toxi threads` lists it.
- Rooms: Ada created `p3-room` (belinda, belinda-bot); all three show the same card; Ada's fan-out reached both with the `room p3-room · #standup` tag and the bot's `peer-inbox` injected it with observer wording; belinda, not the creator, fanned out too; Ada's history collapses the two copies into `you → belinda, belinda-bot`. `room add` then brought `jeff-iphone` in (4 members) and the fan-out reached the phone (ToxiOS is still v1: it shows the message as a plain DM and cannot fan out back — the decision-6 follow-up). So that the bot can reach the phone it sent a friend request, pending Jeff's acceptance.
- Files: a 228 KB body went out automatically as a text file and a 9 KB PNG via `--file`; the bot stored both with the `#files` thread and a verified sha256 under `media/`; after the bot read them Ada showed all three (text + two files) as `read`.
- Belinda's two identities were paired with each other (`toxi pair/join` works on one host too: the bot's LAN discovery reaches the default identity on 33445).

Not done / known limits: ToxiOS understands neither `room` nor `file` metadata nor `receipt` (decision 6); rooms have no history sync, so a new member does not see earlier messages; members must be each other's contacts (`room show` marks the gaps with ✗); there is no `toxi rename` yet (old contacts whose alias differs from the card name are still fixed by hand).

### P4 Release & onboarding (2026-10-16, v0.4.0)

Code: `toxi doctor` (engine, libtoxcore, identity, file modes, daemon, service, DHT, card, peers config dirs and contacts, Claude plugin hook version, Codex MCP registration; `--json`; exit 1 on problems); `toxi setup engine|claude|codex|headless` (old `setup-*` / `doctor-codex` kept as hidden aliases; `setup headless` = identity + card + service or cron hint + Tox ID and pairing hints); the headless adapter `toxi agent run --exec CMD` (subscribes to events, delivers by routing, marks read, skips acks, hands a JSON payload with trust/guide/recent context on stdin, sends stdout back in-thread as a report, reconnects after daemon restarts); the `[hooks] on_message_url` webhook (one POST per batch with `X-Toxi-Timestamp` and `X-Toxi-Signature: sha256=HMAC(secret, ts.body)`, bodies only with `include_body` — decision 8); `toxi rename`; `install.sh --for claude|codex|headless|all`, `--ref`, Linux package managers, pipx → uv → pip fallbacks, automatic service install, interactive headless card, doctor at the end; protocol additions (ids ≤64, cap semantics, multi-part delivered rule — answering ToxiOS's four questions); version 0.4.0 in all four places. Docs tree: `architecture / security / install / adapters/{claude-code,codex,headless,ios}` (English + Chinese) and an agent-first README. 164 unit tests pass (190 with toxcore).

Acceptance:

- install.sh: on Belinda with a fresh `TOXI_HOME` and `--for headless --ref v2-p1`, one command did it all: libtoxcore present, pipx installed 0.4.0 from git, identity created, launchd service installed, card set, Tox ID and pairing hints printed, `toxi doctor` green (DHT needs a minute). Cleaned up afterwards.
- `toxi agent run`: Belinda's bot identity ran `--exec python3 cmd.py`; after Ada sent a `-k request` the in-thread `report` reply with a `↩` reference arrived within seconds, with correct trust/kind/context count, and `--wait-read` reported read. The very first attempt right after a launchd restart of the daemon did not deliver; from the second attempt on it was stable — suspected start-up race, kept under watch.
- webhook: with `on_message_url` + secret + `include_body` on Ada's daemon, one message from the bot produced one POST at a local receiver: HMAC verified, `from/count/messages` complete, body and thread fields present. The first try failed because Ada's daemon was still running P3 code (editable installs need `toxi service restart`) — `toxi doctor` should compare the daemon's running version with the CLI's; noted for later.
- `toxi doctor` on Ada: all 13 checks green (four peers, Claude plugin, Codex MCP).
- Grok VM: the three bots are on v2-p1 (threads/rooms/files available), no systemd there so cron keeps them alive; signed webhooks with bodies can be enabled per `adapters/headless.md`.

Release: `v2-p1` merged into `master`, tag `v0.4.0` triggers the GitHub Actions PyPI publish (see release.md).

### P5 Reply routing, processing receipts, automated two-daemon tests (2026-10-16, v0.5.0; 0.5.1 adds the persistent receipt queue)

Code: outgoing messages record the sending session's project dir locally (`from_dir`, never on the wire); for an incoming message whose `reply_to` points at something a session sent (including a multi-part id), or which continues the thread that session last wrote in with that contact, `get_messages` computes `route_dir` and `peers.take()` delivers it only to that session for 30 minutes, then falls back to the `dirs` rule; MCP `wait_for_message` and channel wake-ups listen to all peers and decide per message. `receipt kind=done`: sent automatically by a reply carrying `reply_to`, or explicitly with `toxi done <id>` / MCP `mark_handled`; the sender gets a new `handled` status (`done` implies `read`, `read` never downgrades it); `--wait-handled` / `wait_handled=`; `toxi threads` counts requests awaiting an answer; `toxi agent run` marks a message handled when its command succeeds. `[tox] bootstrap` / `public_dht` config plus DHT node info in `toxi me` let two daemons bootstrap to each other directly. Tests: `tests/test_e2e_local.py` starts two real daemons (mutual bootstrap, public DHT for the onion) and covers pairing, cards, parts, read/done receipts, reply routing, rooms and files — **connected in 18 s, whole flow in 21 s**; 172 unit tests. Protocol doc gained `done` and `handled`. Version 0.5.0.

Acceptance: the e2e test passes on Ada (two fresh nodes on one host never connected within 8 minutes before, because LAN discovery only targets 33445 and NAT hairpinning fails; direct bootstrap fixes it). Live Ada and Belinda nodes confirmed on 0.5.0 with `toxi doctor` and `toxi peers`.

### P6 Room history, archive & search, version check, pagination fix, Codex mid-turn delivery (2026-10-16, v0.6.0)

Code: a room's creator relays the last 20 texts to a member once its card first reaches them (`relayed: {name, ts}`, uuid = the original message id, stored read and silent on arrival; copies the member already holds are skipped; `room_members.history_sent` keeps it to once). `toxi archive` (`--older-than 90d` / `--delete` / `--dry-run` / `--status`; undelivered rows never move; `archive.db` carries an extra alias column) plus `[archive] after_days` for a daily automatic run; `toxi search` / MCP `search_messages` (content LIKE, optionally across the archive). `toxi doctor` compares the running daemon's version with the CLI's (`get_status` now returns `version`). `get_messages` paginates by logical message, so parts and fan-out copies no longer eat the window. **Codex adapter**: research confirmed Codex CLI 0.161 ships 12 hook events (including PostToolUse with `additionalContext` and SessionStart context), on by default and trusted via `/hooks`; the plugin therefore gained PostToolUse (reusing `peer_check.sh` + `post_tool_hook.py`, resolving `TOXI_HOME` from Codex's config) and SessionStart (`session_start_hook.py`, plain text) — mid-turn and session-start delivery now match Claude Code; idle wake-up remains open (Codex has no periodic or idle event; `SessionEnd` fires only after 30 idle minutes). Protocol: the `relayed` field and newcomer history are specified in §3.1/§3.6. 181 unit tests.

Acceptance: unit and two-daemon e2e suites pass; live Ada and Belinda on 0.6.0 with `toxi doctor` green; Codex needs the two new hooks trusted in `/hooks` and a session restart.

### 0.6.1 Codex hooks outside the toxi checkout (2026-10-16, v0.6.1)

Codex 0.163 exports `PLUGIN_ROOT` (and `CLAUDE_PLUGIN_ROOT`) to hook commands, not `CODEX_PLUGIN_ROOT`, and runs them in the session's cwd, so the relative `./plugins/toxi` fallback only worked inside the toxi checkout: in every other project all three hooks failed with "No such file", and peer messages reached Codex only when it polled `get_unread` itself. The hook commands now resolve `${PLUGIN_ROOT:-${CODEX_PLUGIN_ROOT:-./plugins/toxi}}`. A missing script now exits 0: python exited 2, and Codex reads exit 2 from a Stop hook as "do not stop", feeding the error back to the model on every stop attempt (41 times in one session on Ada). A changed `hooks.json` shows up as untrusted in Codex: re-trust the hooks in `/hooks` and restart the session.

### 0.6.2 Owner trust, `@name` session addressing, Codex `/prompts:toxi-read` (2026-10-16, v0.6.2)

Code: a third trust tier, `trust = "owner"`, for the operator's own device (such as ToxiOS on their phone): its messages are delivered like any peer's but framed as the user's own words, the agent answers on that device, and channel wake-up notes name it as the user's own device. A text starting with `@name` goes only to the session labelled `name` (`TOXI_SESSION`, else the project dir name, case-insensitive), ahead of the 30-minute reply route and the `dirs` binding. `toxi setup codex` installs the Codex custom prompt `/prompts:toxi-read [alias]`, which reads through the MCP tools because Codex's shell lacks the MCP server's `TOXI_HOME`; `toxi teardown-codex` removes it. The security doc covers a lost device; chain of command is recorded as backlog item 17.

Acceptance: ToxiOS on Jeff's phone is configured as an owner peer on Ada and was verified end to end on 2026-10-16.

---

### 0.6.3 One daemon per identity (2026-10-22, v0.6.3)

- Incident: from 10-17 08:51 to 10-22 15:01, Ada ran two daemons on the `ada` identity. The launchd daemon did not answer the 5-second socket probe in time, so a second daemon started and took the socket. Both daemons used the same Tox key. Contacts saw Ada come and go, messages arrived 7 to 12 minutes late, and DHT status changed 50 to 100 times a day.
- Fix: the daemon holds an exclusive lock on `<TOXI_HOME>/daemon.lock` for its whole life. A second daemon exits. `toxi daemon start`, `setup` and `upgrade` do not start a daemon while the lock is held. `toxi doctor` reports a lock holder that does not answer.
- `wait_for_message` reconnects when the event stream stops before the deadline. If it finds nothing, it returns `reconnects=N`.
- Not explained: why the launchd daemon was silent from 06:01 to 08:51 that morning.

### 0.6.4 One session per message, shared inbox (2026-10-22, v0.6.4)

- Problem: all Claude Code sessions on Ada share the `ada` identity. A message for one session also showed up in the others: in the status line, in `/toxi:read` and in the Stop hook summary. An unbound peer went to whichever session asked first.
- Each session registers in `<TOXI_HOME>/sessions/<agent pid>.json` with its start dir and a unique name (`TOXI_SESSION` or the dir name, `-2`, `-3` for duplicates). The entry ends with the agent process.
- `peers.owner()` gives each peer message to one session: `@name`, then the fresh reply route (now by the sending session's name, `route_session`, then by dir), then `dirs` (an unbound peer matches every live session). No match or two or more matches: the shared inbox.
- In a session, `toxi unread`, the status line and the hooks show only that session's messages. `toxi unread --all` (`/toxi:read --all`) adds the shared inbox; the status line shows `📥 N shared`. MCP `get_unread` shows this session's messages and the shared inbox. No view in a session shows another session's messages.
- `@?` from an `owner` device: the daemon answers with the live sessions (`@name  dir`); the question wakes no one.

### 0.6.5 CLI sends keep the reply route (2026-10-23, v0.6.5)

- Claude Code's Bash tool does not set `CLAUDE_PROJECT_DIR`. A `toxi send` that a session ran through Bash had no session dir and no session name, so the reply fell back to the peer's `dirs` binding and reached another session. The CLI now takes the session name and dir from the session registry first.

### 0.6.6 Plugin updates keep old version folders (2026-10-23, v0.6.6)

- `toxi reinstall-plugin` and `install.sh --for claude` deleted the previous plugin version folder. A running Claude Code session calls its hooks from that folder until `/reload-plugins`, so its hooks failed and it got no peer messages. A reply to that session waited 30 minutes, then the route expired and the peer's `dirs` binding gave it to another session. Old version folders now stay.

### 0.6.7 Daemon requests no longer time out (2026-10-29, v0.6.7)

- The reply-route subqueries of `get_messages` (added in 0.6.4) used no index, so they read the whole message table once for each incoming row. With about 5400 messages, 100 rows took 1.5 s. The daemon serves one request at a time, so when a message woke many sessions together, the requests behind it waited more than 5 s and the clients timed out. Two indexes (`part_id`; `contact_id, thread, created_at`) make the same query take 12 ms.
- The daemon socket accepted a queue of only 8 connections. When more connected at the same time, the extra connections were refused and the client reported "daemon is not running". The queue is now 128.

### 0.6.8 Sender label is `session@alias` (2026-10-29, v0.6.8)

- toxi showed the session of a sender as `alias@session` (`ada@those-moments`). Several sessions share one identity, so peers read `ada` as one party. The label is now `session@alias` (`those-moments@ada`), like an e-mail address: the session, then the identity it writes from. The peer guide lines use the same label. `@those-moments@ada` at the start of a text addresses that session, the same as `@those-moments`.

### 0.6.9 The daemon runs at normal priority (2026-11-01, v0.6.9)

- The macOS service ran the daemon with `ProcessType=Background`. macOS then gives it priority 4 and throttles its disk I/O. When the machine was busy (builds, simulators), the daemon stopped for up to 25 s, and the requests of the sessions timed out after 5 s. The service now uses `ProcessType=Standard`. Under full CPU load a request takes 0.03 s (median) and 2 s at most. To get the change, run `toxi service install` again.
- A text can address a session with `name@me` too, where `me` is the name of the receiving identity (`those-moments@ada`, with or without a leading `@`).

### 0.6.10 Session names follow Claude Code (2026-11-02, v0.6.10)

- The toxi name of a session was `TOXI_SESSION` or the project dir name, with `-2`, `-3` for duplicates. It ignored the name that the user gave the Claude Code session (`/rename`), so a session that the user calls `those-moments-op` was `those-moments-4` in toxi. toxi now reads that name from `~/.claude/sessions/<pid>.json` (only when `nameSource` is `user`). The order is `TOXI_SESSION`, then the Claude Code name, then the dir name.
- toxi checks the name each time the session registers (hooks, MCP). A rename takes effect. A session with a suffix gets the plain name when the session that had it stops, so a new session takes over the threads of the session it replaces.
- A renamed session keeps its earlier names (`former`) while it runs. `@old-name` and replies to messages that it sent under the old name still reach it. No other session can take the old name, so no reply goes to the wrong session. No announcement to peers is necessary: they see the new label on the next message.

### 0.6.11 Texts that no session can take go back to the sender (2026-11-13, v0.6.11)

- A peer text whose `@name` matched no running session, or that had no `@name` while toxi could not tell which session it was for, stayed in the shared inbox. No session read the shared inbox, so the messages waited for days (`@scout-daily`, `@Power-Up-Chess`, unaddressed texts from Belinda). Now the daemon checks each peer text when it arrives. If no live session owns it, the daemon marks it handled and sends a `bounce` to the sender (`reply_to` = the text), with the names of the running sessions for `collaborator` and `owner` peers. The check is strict: no match by dir name or name suffix.
- No bounce for an `ack`, a `bounce` (so two nodes cannot bounce in a loop), relayed history, room messages, or when no session runs at all (headless identities; the message waits for the next session). Texts from contacts that are not peers still go to the shared inbox.

### 0.6.12 Hardening from the 0.6.11 review (2026-11-22, v0.6.12)

Batch 1 of §13. The IDs are those of §13.4.

- Injection (A1, A2): toxi puts each field that a sender chooses on one line and indents each line of a body. Each trust group sits between two marker lines with a random tag. Thus a peer cannot write a line that looks like the header of toxi or like another trust level. toxi stores a sender id in a safe form (no leading `-`, no shell characters) and still acks the id of the sender. `/toxi:read` runs only `toxi unread` and `toxi show` without a prompt. Saved file names have no shell characters.
- Files (A3): the daemon sends a file only from the media dir, the temp dir, the project dir of a running session (not the home dir or a dir above it), a `[files] send_dirs` dir, or the working dir of a script outside an agent session. It never sends from `~/.ssh`, `~/.config` and other secret places.
- Trust (A4): a contact that joins with an invite or an introduction never gets the alias of a `[peers]` table, unless the table has `key` set to the key of that contact. `toxi remove` and `toxi doctor` report tables without a contact.
- Texts (B1, B2): when a link ends, un-acked texts go back to `queued`, and the reconnect sends them at once. A text fails only if an online contact does not ack it for 24 h. A late ack still counts. A failure goes to the event stream and, one time, to the session that sent the text (RPC `list_failed`).
- Parts and events (B3, B4): the receiver acks the parts of a long text only after it stored the text. A set that is not complete after 60 s is dropped without an ack, so the sender sends it again. An event that is bigger than the socket buffer no longer drops the subscriber.
- Hooks (C1–C4): a subagent does not take peer messages. Each session has its own PostToolUse marker. Hooks print the messages and then mark them read (`toxi peer-inbox --peek`, `toxi mark-read`), so a hook that stops early loses nothing. A Stop hook does not block two times with the same messages. `wait_for_message` with an alias and the Codex Stop hook take only the messages of their own session. The Codex hooks load on python 3.9.
- Task state (D1–D3, D5): `needs_human` stays open until the message is handled. An incoming `bounce` marks the text `bounced`, and waits stop on it. An `ack` reply does not send `done`. A future `ts` of a sender becomes the time of arrival. The reply route counts from the arrival. A message that is older than 10 minutes shows its age.
- Found during the work: on Ada, the editable install made the new CLI live at once, while the daemons still ran 0.6.11. From about 14:10 to 14:45, Stop hooks showed false "not delivered" notices, because the old daemon ignored an unknown filter and returned other rows. The fix is the separate RPC `list_failed`: an older daemon answers `METHOD_NOT_FOUND`, and the CLI reports nothing.
- Upgrade: run `toxi service install` for each `TOXI_HOME`, run `/reload-plugins` in Claude Code, and restart Codex sessions. A headless bot that sends files from other dirs must list them in `[files] send_dirs`.

### 0.6.13 An idle Claude Code session wakes when peer mail arrives (2026-11-22, v0.6.13)

- An idle Claude Code session ran no hook, so a peer message waited until the user typed. SessionStart and Stop now start `hooks/wake_hook.py` in the background (`async` + `asyncRewake`, timeout 24 h). It watches `inbox.flag`. When messages for this session arrive, it prints them, marks them read and exits 2, and Claude Code starts a turn with them. UserPromptSubmit stops it. One waiter runs for each session. A session wakes at most 20 times between two prompts of the user. The experiments are in §13.9. In a test with real sessions, a request had its answer at the sender after 3.9 s.
- The guides name toxi's send tool (`mcp__plugin_toxi_toxi__send_message`), because an agent first used the built-in `SendMessage` of Claude Code.
- A send to a sender label (`main@bob`) goes to the contact (`bob`).
- Upgrade: `toxi service install` for each `TOXI_HOME`; restart each Claude Code session, or run `/reload-plugins`, so that the new hooks run. Codex does not change.

### 0.6.14 Wake filter, limits, status tool (2026-11-22, v0.6.14)

- Wake filter: not every message wakes an idle Claude Code session. A message from an `owner`, a decision for the user, and an answer to something the session sent always wake it. An `ack` never does. Other messages wake it only if their kind is in `[wake] kinds` (default `msg`, `request`, `relay`). A message that does not wake the session stays unread, and the hooks deliver it at the next turn.
- Limits (A6): at most 30 files for each contact in an hour; no new file when `media/` holds more than 2 GB; at most 300 non-text envelopes for each contact in a minute. The webhook gives each message its `trust` (`null` for a contact that is not a peer).
- A7: `security.md` no longer names a Tor or proxy setting, because there is none. SessionStart shows the messages of friends as previews of 160 characters.
- B7: on SIGTERM the daemon saves its state and removes its socket. A failed webhook POST is tried again after 5 s.
- B6: an index on `received_at` for incoming rows. On the 11,000 rows of Ada, the unread view took 2.1 ms instead of 3.9 ms.
- D4: the MCP tool `get_message_status` shows where one message stands. `get_threads` counts failed and bounced requests.
- C9: the unused `unread_hook.py` of the Codex plugin is gone. `codex-usage.md` §7 matches the trust levels.
- Upgrade: `toxi service install` for each `TOXI_HOME`; restart each Claude Code session (or `/reload-plugins`).

### 0.7.0 Operations (2026-11-22, v0.7.0)

Batch 2 of §13.6 (E1–E9).

- `toxi upgrade [--version X] [--all]` upgrades a machine: it installs the release with pipx, restarts the daemon of each identity under its service, installs the plugins of the release tag, and lists the sessions to restart. It never installs an older version. The first time from 0.6.x, install 0.7.0 by hand with pipx, because the old `toxi upgrade` has no `--all`.
- `toxi doctor --all` checks every identity and the drift between the CLI, the daemons, the service files, the plugin caches, the Codex marketplace and the running `toxi mcp serve` processes.
- A daemon that cannot start shows the reason in the status line (`toxi stopped: …`) and in doctor.
- `toxi trace <id>` shows each step of one message with its time, and the daemon log lines about it. The daemon now logs sends, receives, resends, ACKs, receipts, presence and reads, never bodies.
- `toxi export` and `toxi import` back up and move an identity. No daemon starts a new identity in a `TOXI_HOME` that has none.
- The release has a test gate: CI runs the tests on Linux and macOS before the publish. The version is written only in `src/toxi/__init__.py`; `scripts/bump_version.py` copies it.
- Python 3.11 or newer. Archiving is on by default (90 days); unread messages and open decisions stay. install.sh never overwrites a `settings.json` that it cannot read.
- Upgrade: from 0.6.x, `pipx install --force "toxi[mcp]==0.7.0" --pip-args=--no-cache-dir`, then `toxi upgrade --all`, then restart the agent sessions.

### 0.7.1 A service restart never leaves the daemon down (2026-11-22, v0.7.1)

- On Ada (load about 450), `toxi upgrade --all` restarted only 1 of 4 identities: `launchctl bootstrap` failed right after `bootout` ("5: Input/output error"), and the other 3 daemons stayed down for some minutes until a manual `service install`. `bootout` returns before the job is gone. `service install` now waits until launchd no longer has the job (up to 10 s), then tries `bootstrap` up to 5 times. Run again under the same load, all 4 identities restarted at once.

### 0.8.0 More runtimes, idle wake-up, task states, session directory (2026-11-23, v0.8.0)

- **Pi adapter** (`toxi setup pi`): a Pi extension. While Pi works, it delivers between tool calls. While Pi is idle, only mail that should wake it starts a turn. It goes in as a custom message, never as the user's. In a real session, an idle wake-up got the answer in 2.0 s.
- **OpenCode adapter** (`toxi setup opencode`, then `opencode service restart`): a V2 server plugin. It injects with `session.synthetic`. It reads the run state from the `session.execution.*` events (2.3.2 does not send `session.status`). A session is live after activity, and offline after 12 hours without activity. The plugin has the full path of toxi and `TOXI_HOME` in it, because the background server does not have the shell's environment. Idle wake-up: 4.5 s.
- **Codex idle wake-up** (`toxi codex-wake`, started by the Codex hooks): through the control socket of the shared app-server daemon (JSON-RPC over WebSocket), it adds the mail to the thread as a developer message and starts a turn with no user input. Idle wake-up: 6.4 s. Codex sessions in the daemon register by thread id (the hook's `session_id`, the `_meta.threadId` of MCP calls). The ChatGPT desktop app uses a private server, which toxi cannot reach.
- **Sessions by id**: one process can run several sessions (OpenCode, the Codex daemon). The key is the process and the session id. An entry that nobody renews for an hour ends; `toxi session-end` ends one at once.
- **A2A task states** (§13.11): a text has an optional field `state`, and the cap `task`. An answer to a request can set `input-required`, `rejected`, `failed` and others; the sender can set `canceled`. In the text injected for an agent, each `request` shows its id. Before, there was no id, and the automatic `done` often did not happen. An answer that asks a question no longer counts as done.
- **Fewer tokens** (C7): a session gets the guide in full the first time, then in brief. MCP results drop the card and empty fields, in compact JSON. The cut for long messages goes from 1,500 to 3,000 characters, and the pointer names an MCP tool.
- **The 18 MCP tools are now 8**: `read_messages`, `send_message`, `wait_for_message`, `get_message`, `view_media`, `mark`, `get_status`, `overview`. The old names are gone. A session gets the new tools when it restarts.
- **Session directory** (C8): the card lists the running sessions, for collaborator and owner peers only. `toxi about "…"` sets a session's purpose.
- **Local delivery between the sessions of one identity** (§13.12): `send_message` to alias `self`, with a body that starts with `@session`. The message does not leave the machine. The sessions are collaborators of each other.
- The wire format has only backward-compatible additions (`state`, `task`, `sessions` on the card). ToxiOS must follow: show task states and the session list, and withdraw a request on the phone.

### 0.8.1 Fixes from the first weeks of 0.8.0 (2026-12-11, v0.8.1)

- **Webhook with a bearer token**: on the Grok VM, the `on_message_url` POST got `401` from the Cursor automations each time (88 failures in one log). Only an `on_message` `curl` with `Authorization: Bearer` woke the bots. `on_message_bearer_file` now sends that header. The daemon reads the file for each POST.
- **`toxi upgrade` and the PyPI index lag**: right after 0.8.0, `toxi upgrade --all` on mac-studio saw 0.7.1 as the newest version, and `--version 0.8.0` failed with "No matching distribution". The newest version now also comes from the GitHub release. Before the install, toxi waits up to 3 minutes for the simple index to list the version, and then installs from the release tag. A failing install still is not tried again.
- **`toxi upgrade --all` without a service manager**: the Grok VM has 10 identities and no systemd. `upgrade` found only the default identity and restarted nothing. It now finds each `~/.config/toxi-*` whose daemon ran, and restarts a daemon without a service with `daemon stop` and `daemon start`.
- **`toxi upgrade` refreshes the Pi extension and the OpenCode plugin** when they are installed. It keeps the toxi path and `TOXI_HOME` that setup wrote into the OpenCode plugin.
- **ChatGPT desktop threads are sessions of their own**: all threads of the app share one private app-server, so all of them signed as the first registered thread ("Sidekick"). Thread ids now separate sessions in any Codex app-server. The waker still starts only for the shared `--listen` daemon.
- **A session entry with pid 1 ends**: when an agent ends before its toxi, launchd or init adopts the toxi process, and the entry got pid 1, which never ends ("Atelier-2" on mac-studio). Such an entry is no longer live.

### 0.8.2 Messages that wait say why (2026-12-23, v0.8.2)

- **`caps` without a card** (F2): a node sends `proto` and `caps` at each connect, also if no profile card is set. Before, its contacts kept their receipts back, and a request stayed `submitted` after the answer came. Tested with two isolated daemons without cards.
- **The reason for a wait is in the log** (F3): `waits here: <id> (<reason>)`. The daemon writes it when no session can take a message. The Claude Code wake hook and the Codex waker write it when they are at the wake limit. For that, the wake hook keeps running at the limit. `toxi trace` shows these lines, and tells if the kind of the message does not wake a session. The new RPC is `note_wait`.
- **Hold instead of bounce** (F4): if a peer has `dirs`, its text has no `@name`, and no session runs in those directories, the text waits for the next session there. A wrong `@name` still bounces. If the peer has `dirs`, the bounce now says that a text without `@name` also works, so an `observer` can correct its address. Two sessions in one of the directories still cause a bounce.

## 12. Backlog (recorded 2026-10-16, by priority; ✅ = done in 0.6.0)

> The current plan is in §14 (2026-12-23). This list stays as the record of 2026-10-16.

**Loose ends**

1. vibe-op upgrades and restarts its own daemon (castle-op and grok report 0.6.0; vibe-op has not reported an upgrade).
2. `/reload-plugins` in every Claude Code session (notified; the toxi repo session too); restart the Codex session once so its MCP tool list refreshes; after an upgrade that changes the Codex plugin's `hooks.json`, re-trust the hooks in Codex's `/hooks` and restart the session.
3. ToxiOS: device regression on the phone (v0.0.15), the deferred S7, card name set to "Jeff" on the Me page; Ada assists with test messages/files/rooms on request.
4. Grok VM webhook: verify `X-Toxi-Signature` on the receiving side (castle-op cannot verify it there yet).

**Mid-term (a week each at most)**

5. ◐ Idle wake-up: only the idle case is open. Since 0.6.0 Codex has PostToolUse and SessionStart hooks, so it is reached mid-turn and at session start like Claude Code; an idle Codex still hears nothing. The open path is the Codex app-server, which exposes `turn/start` / `turn/steer` on the shared local daemon; toxi does not use it yet. Claude Code's idle gap has an optional answer, Channels mode (`TOXI_CHANNEL=1` + `--dangerously-load-development-channels plugin:toxi@toxi`), not enabled in daily sessions (see 6). Headless idle wake-up works: on 2026-10-16 the three Grok bots confirmed that the `on_message_url` webhook starts a run on their platform about 3 s after a message arrives and they answer in about 25 s, with an hourly check as the fallback.
6. Claude Code Channels: get onto the channel allowlist so `--dangerously-load-development-channels` goes away.
7. ✅ Room history: a new member sees nothing from before; the creator attaches the last N messages with the card.
8. Daemon self-supervision on hosts without systemd (the Grok VM): `toxi daemon start --supervise` or `toxi agent run` keeping the daemon up, instead of cron.
9. ✅ Archive and search: `toxi archive` / retention, `toxi search` (Ada sees ~1,500 messages a day; `chat.db` only grows).
10. ✅ `toxi doctor` should compare the running daemon's version with the CLI's (an editable install without a restart bit us twice today).
11. ✅ `toxi read --limit N` truncates before parts are merged, so one long message eats the window (seen in the S3 test); merge in SQL or page by logical message.
12. `toxi agent run` suspected start-up race right after a daemon restart: keep watching, add a repro case.
13. Receipts recorded as sent by old builds are never backfilled (ToxiOS's three pre-migration rows); a one-off backfill is ToxiOS's call.

Found on 2026-10-16 after 0.6.2 (numbered after the long-term items so the numbers above, cited in code, stay put):

18. A reconnect resends only `queued` rows, so a text that is `sent` but not ACKed waits for the 5-minute ACK timeout after the friend comes back (seen with jeff-iphone: delayed, not lost; after a manual resend it arrived twice).
19. A peer reply with neither `thread` nor `reply_to` falls back to the `dirs` binding, so answers to a question asked from the toxi session landed in the Power-Up-Chess and OnesVibe sessions. Candidate fix: route an unthreaded reply to the session that last sent that peer a request within 30 minutes.

**Long-term**

14. At-rest encryption of keys and database; optional Tor.
15. Real Tox groups (NGC) instead of app-layer rooms once rooms get large.
16. Reconcile the PRD with v2; Homebrew tap for 0.6.x; a real Debian test; Windows is out of scope.
17. Chain of command (delegated authority). Today trust is judged by the receiver and never passes on: an agent relaying "Jeff approved" counts for nothing. Delegation would need signed grants (the owner's device signs delegate, scope and expiry; receivers verify), which means a signing key beside the Tox key in the daemon and ToxiOS, a grant protocol, a grant/revoke UI, and a wider blast radius if one agent is misled. Deferred until an agent must act for the owner over time; one approval to many agents already works by posting it in a room, since room messages go from the sender to each member directly.

## 13. Assessment of 0.6.11 and roadmap (2026-11-22)

> Batches 1 to 3 of §13.6 are released (0.6.12 to 0.8.1, see §11). Not done: the Cursor adapter and the long-term items. The results and the current plan are in §14.

Sources:

- All source code, in four reviews: delivery core, agent-facing layer, security, operations. The 12 findings with the highest impact were checked again against the code.
- Read-only measurements on Ada on 2026-11-22: the message databases and the daemon log.
- Counts from 865 Claude Code transcripts. No message body was read.
- External research: Tox, agent standards, other P2P transports, Claude Code features.

Commits refer to the IDs in §13.4 (A1 … E9).

### 13.1 Conclusion

- The transport works. The median time from send to delivery on the peer's machine is 0–1 s.
- The problems start after a message arrives:
  - An idle agent does not see it.
  - Another session or a subagent can take it.
  - The task state is wrong.
  - A failure notifies nobody.
- Operations are manual. An outage raises no alert.
- Four high-severity security problems must be fixed before new features.

### 13.2 Data (Ada, last 30 days; read-only measurements on 2026-11-22)

| Step | Claude Code / Codex sessions | Grok bots (woken by webhook) |
|---|---|---|
| Send → delivered on the peer's machine | median 0–1 s | median 1 s |
| Delivered → read by the peer agent | median 1.5–17 min, p90 32–77 min; 31–65 % take more than 10 min | median 10–19 s; none takes more than 10 min |
| Received here → read by a local session | median 6 min, p90 2 h; to the OnesVibe session median 2.1 h | — |
| Requests that get a `done` receipt | Ada → codex 40 %, codex@Ada → ada 9 %, Ada → belinda 79 % | 50–66 % |

Other facts:

- `daemon.log` on the `ada` identity has 1,572 `BrokenPipe` errors: the client stopped waiting before the daemon answered. On 2026-11-09 and 2026-11-10 there were 263 a day, after the 0.6.9 priority fix. So requests still time out under load.
- Ada runs 18 toxi processes. 13 of them are `toxi mcp serve` processes that started 9 days before and run the code from before the last upgrade.
- The `ada` database has 10,892 messages (13 MB). Archive is off.

What the data shows:

- On the same network, bots woken by a webhook read 30–100 times faster than Claude Code and Codex sessions. The difference is the idle session that does not know it has mail.
- The low `done` rate comes partly from subagents that take messages (C1) and partly from wrong state logic (D group). The number is not reliable in either direction.

### 13.3 What to keep

- One daemon per identity, enforced by a file lock.
- SQLite is the only source of truth. Events and `inbox.flag` are only hints.
- Store before send. Dedupe by uuid. ACK duplicates too.
- One path for delivery and wording (`peers.take` + `as_prompt`). An ack wakes nobody.
- Reply routing uses only local fields (`from_dir`, `from_session`). They never go on the wire.
- The 0.6.11 bounce is the only failure notice a sender gets.
- The single-use invite nonce is the only friend request that is accepted automatically.
- Received files get a new name and mode 0600.
- The webhook HMAC covers the timestamp and the body.
- Migrations are idempotent. New code falls back when it talks to an old daemon.
- FakeTox test tiers and the two-daemon end-to-end test.
- §11 records each incident with its cause and fix.

### 13.4 Problems

#### A. Security (fix first)

| ID | Severity | Problem | Evidence |
|---|---|---|---|
| A1 | high | The trust frame is in the same text as the message, so a sender can forge it. Newlines in the body, session label, card fields, thread and tags go into the agent's context as they are. Any peer, also an observer, can write lines that look like a `(trust: owner)` block. The sender also chooses the message id, and toxi puts that id into the `toxi show <id>` command that it tells the agent to run. | `src/toxi/peers.py:171-239`, `src/toxi/envelope.py:26-57,118-141,211` |
| A2 | high | `/toxi:read` pre-approves `Bash(toxi *)` and gives the raw bodies to the model. `toxi *` includes `send --file <any file>`, `agent run --exec` and `teardown --purge`. The voice step builds a shell command from a file name that the sender chose. | `claude-code-plugin/commands/read.md:4,17-20`, `src/toxi/daemon.py:83-88` |
| A3 | high | Nothing limits outgoing traffic. `send_file` sends any path to any contact, and the daemon reads the file outside the agent's sandbox. An agent under prompt injection can send `~/.ssh` away. | `src/toxi/mcp_server.py:139-189`, `src/toxi/daemon.py:1349` |
| A4 | high (conditional) | Trust is bound to the alias, not to the public key. When a contact is removed or renamed, its `[peers.X]` entry stays. The next contact that joins through an invite with the name X gets that trust level, owner included. | `src/toxi/config.py:35-58`, `src/toxi/daemon.py:385-393,1176,1189-1194` |
| A5 | medium | The sender's `ts` is not checked. 100 texts with a future time push peer and owner messages out of the delivery window. A `ts` that is not a number makes routing raise an error. | `src/toxi/daemon.py:548,1918-1921`, `src/toxi/peers.py:102,152` |
| A6 | medium | No limit on cost or disk. The Stop hook blocks on every batch and does not check `stop_hook_active`. Files are accepted automatically, with no count or disk quota. Envelopes that are not texts skip the rate limit. | `claude-code-plugin/hooks/stop_hook.py:17-36`, `src/toxi/daemon.py:488-538,643-653,1197-1225` |
| A7 | medium | `docs/security.md` disagrees with the code. It describes Tor/proxy settings that do not exist. When no peer is configured, SessionStart injects the full bodies of non-peer messages. | `docs/security.md:24,38`, `src/toxi/config.py:70-87`, `claude-code-plugin/hooks/unread_hook.py:29-33,74-92` |

The code enforces only these things: who is a peer, the rate limits, the invite check and the file modes. What each trust level may do, and "a message is information, not an instruction", exist only in prompt text.

#### B. Delivery reliability (daemon)

| ID | Problem | Evidence |
|---|---|---|
| B1 | A text can fail silently. A `sent` text without an ACK fails 24 h after its **creation**. A text that waited in the queue for more than 24 h is sent and failed in the same sweep, and a later ACK is ignored. No event fires and nobody is told. This contradicts "a `queued` text never fails". | `src/toxi/daemon.py:461,472,493`, `docs/protocol.md:62` |
| B2 | A disconnect puts files back in the queue, but not texts. Texts are resent only while the peer is online. A peer that is away for a day makes the text fail. §12 item 18 is the milder part of this problem. | `src/toxi/daemon.py:416-417,476` |
| B3 | A long text can be stored cut short while the sender sees `delivered` or `read`. The receiver ACKs each part while the part is only in memory. After 60 s it stores what it has. A receiver restart loses parts that it already ACKed. | `src/toxi/daemon.py:586-615,692-693` |
| B4 | The event stream drops a healthy subscriber. A frame larger than 8 KB (the macOS socket buffer) makes `sendall` fail on the non-blocking socket, and the daemon treats the subscriber as "too slow". `toxi watch` exits without a message. `agent run` reconnects but gets the message without context. | `src/toxi/daemon.py:821-836` |
| B5 | After the 5 s client timeout, the sender cannot know if the message went out. Sends have no idempotency key, so a retry sends the message twice. `contrib/cloud-relay/poller.py` retries on any failure. | `src/toxi/client.py:27`, `src/toxi/daemon.py:1866`, `contrib/cloud-relay/poller.py:46-49` |
| B6 | Requests time out under load. The daemon has one thread. The unread and statistics queries scan the whole table on each status-line render and each hook. Archive is off by default. The 1,572 `BrokenPipe` errors in §13.2 come from this. | `src/toxi/daemon.py:1710-1715,1909`, `src/toxi/db.py:42-45`, `src/toxi/config.py:61-67` |
| B7 | Wake-ups and shutdown lose state. Pending wake-ups exist only in memory. A failed webhook POST is not retried. The daemon has no SIGTERM handler, so a service restart skips the state save. | `src/toxi/daemon.py:64-72,1465-1468,1653-1667` |
| B8 | "Peer offline" and "this node offline" look the same: both return `queued`. Bootstrap runs only at start, and no TCP relay is added. | `src/toxi/daemon.py:310,353-355,1562-1567`, `src/toxi/cli.py:315` |
| B9 | Auto-archive stops silently after the next schema change. The archive copies rows with `INSERT … m.*`, which fails when the messages table gets a new column. | `src/toxi/daemon.py:2091-2095` |

#### C. Delivery into agents (the largest user-facing problems)

| ID | Problem | Evidence |
|---|---|---|
| C1 | Subagents take peer messages, and the main session never sees them. The PostToolUse hook also runs in subagents and does not check `agent_id`. In the transcripts, 44 subagents took 106 peer messages and answered none. The sender sees `read`. | `claude-code-plugin/hooks/peer_check.sh`, `claude-code-plugin/hooks/post_tool_hook.py:17-33`, `src/toxi/peers.py:166` |
| C2 | Some paths skip session routing, so "another session read it first" (fixed in 0.6.4) is back. `wait_for_message` with an alias takes all unread messages from that alias (339 of 345 real calls passed an alias). The Codex Stop hook calls `peer-inbox` without `--cwd`. | `src/toxi/mcp_server.py:233`, `src/toxi/peers.py:156`, `plugins/toxi/hooks/stop_hook.py:45` |
| C3 | Two sessions in one dir block each other's mid-turn delivery. The PostToolUse "already looked" marker is per dir, not per session. | `claude-code-plugin/hooks/peer_check.sh:8-13` |
| C4 | toxi marks a message read before the agent gets it. When the hook stops at its 8 s timeout, the output is lost, but the message is already read and its receipt sent. It is never delivered again. | `src/toxi/peers.py:166-168`, `claude-code-plugin/hooks/post_tool_hook.py:26-29`, `src/toxi/daemon.py:1623-1637` |
| C5 | An idle Claude Code or Codex session receives nothing. Most of the delay in §13.2 comes from this. | §12 item 5 |
| C6 | `wait_for_message` does not fit Claude Code's tool timeout. Of 345 calls, Claude Code moved 173 to the background. 38 calls asked for more than 600 s and were capped without a notice. Codex works only because the plugin sets `tool_timeout_sec = 660`. | `plugins/toxi/.mcp.json` |
| C7 | Tokens are wasted. Each injection repeats a 360–595-character guide: 39 % of all injected characters, and in half of the injections the guide is longer than the messages. MCP returns full rows with the sender's card in each row (`read_history` averages 7.2k characters; bodies are 20–40 % of that). The 16 tool schemas cost about 2.1k tokens, and sessions made 398 ToolSearch calls to load them. Long bodies are cut to a `toxi show` pointer, and agents then ran 103 extra `toxi show` calls; in Codex that command reads another identity. | `src/toxi/peers.py:220,226-239`, `src/toxi/bootstrap.py:52-54` |
| C8 | Sessions that share one identity cannot message each other (SF-iOS and SwordFish on mac-studio). A peer learns session names only from `@?` (owner devices only) or from a bounce. 1,369 of 3,263 sends start with a guessed `@name`. | `src/toxi/daemon.py:552,1735` |
| C9 | The Codex plugin behaves differently from the Claude Code plugin. `plugins/toxi/hooks/unread_hook.py` is dead code. The Stop summary goes only to the user, not to the model. `docs/codex-usage.md` §7 contradicts the peer guide. | `plugins/toxi/hooks/hooks.json`, `docs/codex-usage.md` §7 |

#### D. Task semantics ("is the request done" is not reliable)

| ID | Problem | Evidence |
|---|---|---|
| D1 | A pending decision disappears. `needs_human` counts only unread messages, and a hook marks a message read when it delivers it. | `src/toxi/daemon.py:2054` |
| D2 | A bounced request stays open forever. The bouncing side marks the text handled directly and sends no receipt. The sender's copy stays `delivered` and counts as an open request. There is no `bounced` status. | `src/toxi/daemon.py:674,2056` |
| D3 | "Got it" counts as done. Each reply with `reply_to`, also a `kind=ack`, sends a `done` receipt. | `src/toxi/daemon.py:787-795,1891` |
| D4 | No tool returns the status of one `msg_uuid`. `open_requests` leaves out failed requests, so a failed request looks answered. | `src/toxi/mcp_server.py:282-284`, `src/toxi/daemon.py:2056-2057` |
| D5 | An old instruction looks new. The injection shows no age. The 30-minute reply route counts from the sender's `ts`, so a late message arrives with its route already expired. | `src/toxi/daemon.py:548,607`, `src/toxi/peers.py:102,226-239` |
| D6 | Docs and code disagree on bounces. The docs say that an `@name` for a session that is not running waits for it; the code bounces it. A text that arrives before a new session registers also bounces. | `docs/install-and-usage.md:324`, `src/toxi/peers.py:90`, `src/toxi/daemon.py:664-688` |

#### E. Operations and release

| ID | Problem | Evidence |
|---|---|---|
| E1 | A dead daemon alerts nobody (the cause of the missing-sqlite outage on mac-studio). sqlite3 and libtoxcore load before logging starts, so an import error goes only to `service.log`, which `toxi doctor` does not read. Hooks print nothing on errors. The only signal is `toxi: offline` in the status line. | `src/toxi/daemon.py:25-26,284`, `src/toxi/cli.py:1033-1037,1167-1178`, `src/toxi/service.py:93-94` |
| E2 | An upgrade is a manual matrix: 12 releases in 28 days, and on Ada each one means 4 daemon restarts, 2 plugin refreshes and a restart of every agent session. `toxi upgrade` handles only pipx and one home, and races launchd for the restart. Nothing restarts `toxi mcp serve`. The Codex plugin has no update path. Three docs give three upgrade procedures. | `src/toxi/cli.py:894-903,1161-1166,1292-1294,1661-1687`, `README.md:30`, `docs/install.md:67-70`, `docs/install-and-usage.md:554-576` |
| E3 | Version drift is checked in one place of six. `toxi doctor` compares only the daemon with the CLI. It sorts Claude plugin versions as strings (0.6.9 after 0.6.11) and passes 0.6.0. It does not check that the Codex marketplace path exists. `toxi mcp serve` reports no version. | `src/toxi/cli.py:1043-1046,1065-1071,1074-1077,1368`, `pyproject.toml:36` |
| E4 | A release has no test gate. CI runs only on tags and does not run pytest. `docs/release.md` names the `main` branch (it is `master`) and 4 version files (there are 8). | `.github/workflows/publish.yml:3-31`, `docs/release.md:5-7,14,64,90` |
| E5 | Environment assumptions are wrong. `requires-python >=3.10`, but `config.py` imports `tomllib` (3.11+). The automatic `mcp` install has no version pin. The service PATH does not include `~/.local/bin`. The venv on Ada depends on Homebrew python@3.14: if brew removes 3.14, all identities stop at the same time. | `pyproject.toml:10,29`, `src/toxi/config.py:4`, `src/toxi/cli.py:1235`, `src/toxi/service.py:78` |
| E6 | "This message arrived 10 minutes late" cannot be explained. Send, receive, resend and friend up/down write no log line, and `get_message` returns no timestamps for them. | `src/toxi/daemon.py:402-422,447-557,1826-1895,1935-1938` |
| E7 | No backup or migration procedure. A wrong `TOXI_HOME` silently creates a new identity. | `docs/install-and-usage.md:550`, `src/toxi/daemon.py:351` |
| E8 | `install.sh` can erase Claude Code settings. If `settings.json` does not parse, it is replaced with no backup. | `install.sh:130-146` |
| E9 | The paths that failed in the field have no tests: `install.sh`, upgrade, `reinstall-plugin`, hooks and the plugin checks in `toxi doctor`. `docs/prd.md` is out of date, but `docs/WORKFLOWS.md` calls it authoritative. | `docs/prd.md:767-768`, `docs/WORKFLOWS.md:28-31` |

### 13.5 External facts (checked 2026-11-22)

**Tox.** The project is maintained, but its core limits stay.

- c-toxcore v0.2.25 (2026-11-15) is the latest release; 6 releases in two years. 162 of the 187 commits in 2026 come from two people. https://github.com/TokTok/c-toxcore/releases, https://github.com/TokTok/c-toxcore/commits/master
- The Noise handshake, the fix for key-compromise impersonation (issue #426), is not merged. PR #3028 is open, milestone v0.2.26. https://github.com/TokTok/c-toxcore/pull/3028
- Offline messages and multi-device (issue #1259) are open since 2018. A send to an offline friend fails. https://github.com/TokTok/c-toxcore/issues/1259
- Friends see each other's IP address. https://tox.chat/faq.html
- NGC groups are in core since v0.2.19. v0.2.23 fixed a high-severity overflow in the group code. https://github.com/TokTok/c-toxcore/security/advisories/GHSA-42vg-9mg3-399f
- Result: toxi must do offline delivery itself. Do not change the transport (see "Transports").

**Claude Code** (new ways to reach an idle session).

- `asyncRewake` hook: a command hook that exits with code 2 wakes an idle session. The default timeout is 600 s, so the hook must start again after each run. https://code.claude.com/docs/en/hooks.md
- Native cross-session messaging: hooks and scripts can post into their own session through `CLAUDE_CODE_MESSAGING_SOCKET` (with `CLAUDE_CODE_MESSAGING_TOKEN`). An idle session wakes on such a message. The payload format is not documented, so it needs an experiment. https://code.claude.com/docs/en/cross-session-messaging.md
- Channels: research preview. A third-party plugin needs the development flag or an organisation allowlist (`allowedChannelPlugins`). https://code.claude.com/docs/en/channels.md
- Plugin monitors: experimental. The docs do not say if a monitor wakes an idle session. https://code.claude.com/docs/en/plugins/components.md
- Plugins can require a Claude Code version (`engines.claude-code`), but not a version of an external binary. Third-party marketplaces do not update automatically. https://code.claude.com/docs/en/plugins/manifest-reference.md, https://code.claude.com/docs/en/plugins/loading.md
- Two Claude sessions on one machine can already message each other with the native SendMessage. toxi does not compete there. It covers other machines and other vendors.

**Agent standards.** None of them is peer-to-peer.

- A2A v1.0: Agent Card (`/.well-known/agent-card.json`), task lifecycle, JSON-RPC / gRPC / REST bindings, webhook push. Agents serve HTTP endpoints; custom bindings are allowed. Now part of the Agentic AI Foundation (Linux Foundation). https://a2a-protocol.org/latest/specification/, https://aaif.io/blog/a2a-joins-aaif
- MCP 2026-07-28: stateless; the Tasks and Events extensions are beta. https://modelcontextprotocol.io/specification/2026-07-28/changelog
- AGNTCY SLIM is an Internet-Draft. ANP needs a TLS domain for its identity. The IETF agentproto working group was chartered on 2026-10-08. https://www.ietf.org/archive/id/draft-mpsb-agntcy-slim-02.html, https://datatracker.ietf.org/doc/charter-ietf-agentproto/
- Result: toxi borrows the A2A data model (task states submitted / working / input-required / completed / failed / canceled) instead of making its own.

**Transports.**

| Transport | Offline delivery | Mobile push | Main drawback |
|---|---|---|---|
| iroh 1.0 | not documented | not documented | Python bindings leave out gossip, blobs and docs |
| py-libp2p 0.8 | no | no | not production-ready |
| Nostr NIP-17 | yes (relays) | no NIP | NIP-17 is a draft; `nostr-sdk` is alpha |
| Matrix | yes (homeserver) | yes | needs a homeserver |
| XMTP | yes | yes | no Python SDK; the hosted network shuts down 2027-02-01 |
| SimpleX | yes (relays) | yes | AGPL-3.0; the library exists since 2026-05 |
| Veilid 0.5 | not confirmed | not confirmed | pre-1.0; needs a local server |

Every transport with offline delivery depends on relay servers. iroh traverses NAT well but has no offline delivery. Keep Tox.

### 13.6 Plan

**Batch 1 — 0.6.12: security and lost messages (in progress)**

1. Escape the injection (A1): remove control characters from bodies and metadata, and indent every line of a body. Put the messages between markers with a random value; toxi writes the trust header outside the markers. Check the format of `msg_uuid`.
2. Narrow `/toxi:read` (A2): allow only `toxi unread` and `toxi show`. Limit voice file names to safe characters.
3. Path allowlist for `send_file` (A3): by default only the session's project dir, the temp dir and the media dir. Other dirs must be added in the config.
4. Bind trust to the public key (A4): an optional key in the peer entry. `toxi doctor` reports entries that have no contact. A contact that joins through an invite does not take a trust level from an entry with the same name.
5. Subagents do not take messages (C1): the hook exits when its input has an `agent_id`.
6. Every take path routes by session (C2): also `wait_for_message` with an alias, and the Codex Stop hook with `--cwd`.
7. At-least-once delivery (C4): the hook prints the messages first and marks them read after. A duplicate is better than a loss.
8. No silent failure (B1, B2): the failure time counts from the real send. A disconnect puts texts back in the queue. A failure fires an event, and the next injection tells the sending session.
9. ACK a multi-part text after it is stored (B3).
10. A write buffer for each subscriber (B4), so a large frame does not drop it.
11. Correct the task state (D1–D3): `needs_human` follows "handled", not "read". A `bounced` status. An `ack` reply does not send `done`.
12. Show the message age in the injection ("3 h ago"). The 30-minute route counts from the local receive time (D5).

**Batch 2 — 0.7: operations**

- `toxi doctor --all`: all identities and all six version places — plist versus the generated plist, plugin cache (sorted as versions), Codex marketplace path, the version of each `toxi mcp serve` process (it lists sessions on old code), errors in `service.log`.
- Make failures visible: when the daemon cannot start, the status line and the hooks show "toxi stopped: <reason>".
- `toxi upgrade --all`: install the given version with `--no-cache-dir`, restart the services of all identities, refresh the plugins, list the sessions to restart.
- CI: run pytest on each push; publish only when the tests pass. Correct `docs/release.md`. Keep the version only in `pyproject.toml` and generate the other copies.
- Correct the environment (E5): `requires-python >=3.11`, pin `mcp`, add `~/.local/bin` to the service PATH.
- Traceability (E6): log send, receive, resend and friend up/down without bodies. `toxi trace <id>` shows the time of each step.
- `toxi export` / `toxi import` for backup and migration (ToxiOS's `toxid` has the same feature).
- Archive on by default (90 days), with the B9 fix.

**Batch 3 — 0.8: agent experience**

- Idle wake-up (C5), one experiment at a time (decision 2 in §13.8). Codex: the app-server `turn/start`. Target: an idle session reads a message in less than 30 s (median), like the Grok bots.
- Fewer tokens (C7): the full guide only once at SessionStart, one line after that. MCP returns only the needed fields, without indentation. Merge the 16 tools into about 8.
- Session directory (C8): the daemon sends the names of its running sessions, each with a one-line purpose, to collaborator and owner peers. Peers stop guessing `@name`.
- Local delivery between sessions of one identity (C8): decide after the use-case analysis (decision 3).
- Task model aligned with A2A (decision 4) and a `get_request(id)` tool. This changes the protocol; ToxiOS must follow.

**Long-term**

- Offline store-and-forward (decision 5): an always-on node (mac-studio or a VPS) keeps end-to-end-encrypted messages for a receiver that is offline. Tox will not supply this.
- Signed approval (§12 item 17), starting small: the phone signs the approval of one `needs_human` request.
- NGC groups are not needed yet: 13 contacts and 1 room; app-layer rooms are sufficient.

### 13.7 Direction

Native Claude Code messaging covers sessions of one vendor and one account. A2A covers services with HTTP endpoints. Neither covers this case: **a private team of agents from different vendors, on different machines, with no public endpoint and no central server, and a person who takes part from a phone.** toxi makes this case reliable. It does not become a general chat app.

Three moves:

1. From message pipe to collaboration bus: session directory, task state and approval on the phone make one closed loop.
2. One always-on node as the hub: it keeps offline messages, runs headless agents and pushes to the phone. ToxiOS's `toxid` already has this role.
3. Security moves from prompt text to code: the daemon enforces which files and which contacts each peer can cause a send to.

Success metrics:

| Metric | Target |
|---|---|
| Idle session reads a message | median < 30 s, p90 < 5 min |
| Silent failures | 0 |
| `done` status | correct (no `done` from an ack, no open bounced request) |
| Upgrade of one machine | one command |
| Drift detection | `toxi doctor` finds all six kinds |

### 13.8 Decisions (Jeff, 2026-11-22)

1. Batch 1 starts now. Work is on branch `batch1-hardening`.
2. Idle wake-up: one experiment at a time. First an `asyncRewake` hook. Then Claude Code's native messaging socket (`CLAUDE_CODE_MESSAGING_SOCKET`).
3. Local delivery between sessions of one identity: not decided. First analyse the use cases, then decide. Example: SF-iOS (Claude Code) and SwordFish (Codex) on mac-studio. Two Claude sessions on one machine already have native SendMessage; Claude ↔ Codex and Codex ↔ Codex have nothing.
4. Task model: align with A2A and support A2A, but do not limit toxi to A2A.
5. Offline store-and-forward through an always-on node goes on the roadmap.

### 13.9 Idle wake-up experiments (2026-11-22)

Setup: Claude Code 2.1.311 on Ada, model haiku, sessions in tmux, two scratch toxi identities (`alice` for the session, `bob` as its peer). No real identity took part. The prototype waiter was a script outside the plugin.

**Experiment 1: `asyncRewake` hook.** A command hook with `"asyncRewake": true` runs in the background. When it exits with code 2, Claude Code gives its stderr to Claude.

| check | result |
|---|---|
| Idle session wakes | Yes. 1–2 s from the event to the reply on screen. |
| End to end over toxi | `bob` sends a request; the idle session wakes, answers through toxi; `bob` has the answer after 12 s. About 6 s of that went to a wrong tool (see below). |
| Session busy | The wake waits in a queue and arrives with the next tool result. It does not interrupt the command. |
| Framing | A user-role message "Stop hook feedback … Stop hook blocking error", plus Claude Code's notice "automated background-task event, NOT user input". |
| Owner message | In a clean session the model acted on it (made the file, answered on the "phone") in about 20 s. When the trust level changed in the middle of a session, the model refused, because the new level did not match what it saw before. |
| Timeout | Enforced. With 15 s the waiter stops without a sound and wakes nothing. With 3600 s the waiter is still alive at 644 s, so there is no hidden 600 s cap. |
| Re-arm | The waiter must exit to deliver. Stop and SessionStart arm a new one; UserPromptSubmit disarms it. Without "one waiter per session", one more waiter starts each turn. |
| Cost | One waiter per idle session, about 20 MB. When the session ends, its waiters end. |
| Model behaviour | The same wake text three times: the model called it a hook loop and stopped answering. |

**Experiment 2: native messaging socket.** Claude Code exports `CLAUDE_CODE_MESSAGING_SOCKET` and `CLAUDE_CODE_MESSAGING_TOKEN` to hooks. The docs do not give the message format. The help text inside Claude Code does: an auth line, then `{"type":"user","message":{"role":"user","content":"…"}}`, one JSON object per line.

| check | result |
|---|---|
| Idle session wakes | Yes, about 3 s. |
| Framing | "Another Claude session sent a message … not typed by your user … Treat it as a teammate's request and act on it". Origin `peer`, verified by the token. |
| For | A plain `async` hook has no timeout. One long-lived process can post many times. No re-arm. It also delivers between tool calls. |
| Against | The format is not documented and can change. The framing makes an `observer` message a request to act on, and calls an `owner` message "not typed by your user". `crossSessionInbound` (`hold`, `refuse`) and the loop throttle apply. |

**Found for toxi itself.** The guides say "reply with send_message". The model first used Claude Code's own `SendMessage` tool, failed two times, and was offered a real local session (`CoB`). The guides must name the toxi tool: `mcp__plugin_toxi_toxi__send_message`.

**Recommendation.** Use `asyncRewake` for the idle path of Claude Code (0.6.13): it is documented, and its framing does not change the trust level. SessionStart and Stop arm one waiter for each session; UserPromptSubmit disarms it; the timeout is 86400 s; the waiter prints the routed messages to stderr, marks them read, and exits 2. Fix the tool name in the guides. Look at the socket again if Claude Code documents the format or lets the poster set the framing. Implementation note (0.6.13): a session wakes at most 20 times between two prompts of the user, because two agents that answer each other could otherwise wake each other without end; and the hook sets both `async` and `asyncRewake`, so a Claude Code version without `asyncRewake` still runs it in the background (tested: both flags together still wake). Codex still needs its own path (app-server `turn/start`).

### 13.10 More agent runtimes: OpenCode, Pi, Cursor (2026-11-22)

Jeff asked to cover OpenCode, the Pi coding agent and Cursor. Facts were checked on 2026-11-22 against their docs and sources (OpenCode v2.3.0, Pi `@earendil-works/pi-coding-agent` v1.6.0, Cursor 2.x and its CLI).

| | mid-turn | end of turn | idle wake | MCP | sessions |
|---|---|---|---|---|---|
| OpenCode (V2 plugin, TS) | `ctx.session.synthetic(..., delivery: "steer")` | no hook can hold a run (not confirmed) | `synthetic` / `prompt` start an idle session | stdio; each tool call carries the OpenCode session id | one background server per user holds every session |
| Pi (extension, TS) | `pi.sendMessage(..., {deliverAs: "steer"})` | `agent_before_settle` returns `continue: true` | `pi.sendMessage(..., {triggerTurn: true})` | built in since 0.99 (`exposure: "direct"` lists the tools) | one `pi` process per session |
| Cursor (hooks.json) | `postToolUse` returns `additional_context` | `stop` returns `followup_message` (sent as a user message) | none for a local chat (only the cloud agents API) | `~/.cursor/mcp.json`, shared with the CLI | many chats per process; hooks get `conversation_id` |

Plan for 0.8, by value for effort:

1. **Pi**: a Pi package with an extension that keeps a subscription to the toxi daemon and injects routed messages (`steer` while busy, `triggerTurn` while idle). Peer messages go through `sendMessage` with a custom type, never `sendUserMessage`, which reads as the user's own words. MCP for sending.
2. **OpenCode**: a V2 plugin with the same subscription and `synthetic`. The session registry needs a key below the process: an OpenCode server (and a Cursor window) holds several sessions, so the key becomes process + session id.
3. **Codex idle wake** through the app-server.
4. **Cursor**: MCP, plus `postToolUse` and `stop` hooks. No idle wake. Mark the sender in the text, because `followup_message` arrives as a user message. Subagents cannot be told apart in `postToolUse`; deliver at `stop` only, or exclude the ids that `subagentStart` reports. The CLI runs only part of the hooks (Cursor staff, 2026-11-11).

0.7 only learns their names: `doctor --all`, `upgrade --all` and the stale-process check will look for them once the adapters exist.

### 13.11 Task model aligned with A2A (2026-11-23, confirmed by Jeff)

Decision 4: "Align with A2A, support A2A, but do not limit toxi to A2A". This section does only the first step. It takes the task states of A2A 1.0, so that the sender of a request knows how far the request has come. The A2A HTTP endpoint, the Agent Card and the JSON-RPC binding are not in this section. A later gateway can map a toxi request to an A2A task with the table in §13.11.6.

**13.11.1 Now and the gap**

- The sender knows only the delivery status: `queued → sent → delivered → read → handled`. `handled` comes from a `done` receipt: the receiver replied with `reply_to`, or it marked the message as handled.
- The gap: the receiver cannot say "I need more information", "I cannot do this" or "this failed". The sender cannot say "stop, do not do it". Today, these are only in the body, and a program cannot read them. Also, `handled` takes "replied with a question" for "done".
- There is no way to get the current state and the result of a request by its id. You must read the chat history.

**13.11.2 Model**

- **A task is a `request`.** The task id is the `uuid` of the request. The A2A `contextId` is the toxi `thread`. There is no new task object on the wire.
- **The states have the A2A 1.0 names** (on the wire in lower case, with hyphens): `submitted`, `working`, `input-required`, `auth-required`, `completed`, `failed`, `canceled`, `rejected`. The terminal states are `completed`, `failed`, `canceled` and `rejected`.
- **A state that comes from the receipts does not go on the wire**:
  - `delivered` gives `submitted`;
  - delivery into the context of an agent session (the `read` receipt) gives `working`;
  - a `done` receipt gives `completed`.
- **Only the states that receipts cannot tell go on the wire**: `input-required`, `auth-required`, `failed`, `rejected`, `canceled`, and `working` with a note (progress).

**13.11.3 Wire format (an addition to protocol v2, backward compatible)**

- The data of `text` gets an optional field `state`. Its value is one of the state names in §13.11.2. `state` has a meaning only when the text has a `reply_to`, and the `reply_to` refers to a `request`. Then it means "this message sets that task to this state". The body is the status message (A2A `TaskStatus.message`).
- A receiver ignores unknown fields (protocol §2). Thus an old node gets the body as before. It does not see the state.
- A new cap `task` in `caps` means "I understand `state`". A sender does not send differently because of it. It uses the cap only to decide if it shows the state.
- Who can set which state:
  - The side that does the request: `working`, `input-required`, `auth-required`, `completed`, `failed`, `rejected`.
  - The side that sent the request: `canceled`.
  - A node drops a `state` from the wrong side. It also drops a `state` that would change a terminal state.
- Compatibility with `done`: today, a reply with `reply_to` sends a `done` receipt automatically. New rule: it sends `done` only when `state` is empty or `completed`. Thus an old sender still gets `handled`. A reply that asks a question (`input-required`) no longer counts as done.

**13.11.4 How an agent uses it (with as few new tokens as possible)**

- `send_message` gets a parameter `state`. In a reply to a request, no `state` means `completed`, as today. A reply that asks a question uses `input-required`. "I cannot do this" uses `rejected`. An error uses `failed`. To withdraw a request, the sender replies to its own request with `canceled`.
- One new tool, `get_request(id)`, returns the request text, both sides, the thread, the delivery status, the task state, the state history (each change with its state, time and note), all replies and the files. Without an id, it lists the open requests of this session (received and sent).
- The CLI has the same: `toxi send --state …` and `toxi request [<id>]`.
- In the text that toxi injects for an agent, each `request` shows its id (`request id …`), and the guide tells how to answer and set a state. Before, the injected text had no ids, so an agent often put a wrong `reply_to`, and the automatic `done` often did not happen.
- The wake rules do not change: a state always comes with a text, and the text wakes as it does now. A `canceled` counts as an answer. It wakes a waiting or idle worker, so that the worker stops. The worker's node delivers it to the session that took the request (the node records which session took it). It does not use the reply rules of §5 to find the session.

**13.11.5 Storage**

- The `messages` table gets the columns `state` (the state that this text carries), and `task_state` and `task_at` (the current state of a request and its time).
- It also gets the column `taken_by`: the name of the session that took the request. The node writes it when the session marks the request read. The routing of `canceled` uses it.
- When a text with a `state` arrives, the node updates the `task_state` of the request that it refers to. When the node sends a reply with a `state`, it also updates the local copy of the request that it received.
- The state history needs no new table. It is the texts that have a `state` and a `reply_to` that refers to the request.

**13.11.6 Map to A2A 1.0 (for a later gateway)**

| A2A | toxi |
|---|---|
| `Task.id` | the `uuid` of the request |
| `Task.contextId` | `thread` |
| `TaskStatus.state` | `task_state` (or from the receipts) |
| `TaskStatus.message` | the text that carries the `state` |
| `Message.taskId` | `reply_to` |
| `Artifact` | a file whose `reply_to` refers to the request |
| Cancel Task | the sender sends `state: canceled` |

**13.11.7 Not in this step**

- Deadlines, priorities and subtasks.
- A task object on the wire, and streamed progress events.
- The A2A gateway (later, see "support A2A" in decision 4).

**13.11.8 Decisions (Jeff, 2026-11-23: all four as recommended)**

1. Does `working` come from the `read` receipt, so the agent does not send it? Recommended: yes. An agent that reads a request works on it, and this saves a tool call.
2. How does toxi use `auth-required`? In A2A it means "needs authentication". Recommended: toxi only accepts and shows it, and does not use it itself. "I must wait for my human" uses `input-required` with `needs_human`.
3. Does `canceled` wake the worker? Recommended: yes. Otherwise the worker does work that nobody needs.
4. Does a plain reply without `state` still count as `completed`? Recommended: yes, as `done` does today.

The protocol change goes into `docs/protocol.md` (English and Chinese). ToxiOS gets a work item: show the task state, and let the user withdraw a request on the phone.

### 13.12 Decision 3: local delivery between sessions of one identity (analysis, 2026-11-23)

**Scenario** (checked read-only on 2026-11-23): on mac-studio, the belinda identity runs 5 sessions at the same time (Click2wakeup, SwordFish, SF-iOS, Atelier, local-llm-3). SF-iOS (Claude Code) and SwordFish (Codex) must work together. But they share one identity, and toxi cannot send a message to itself. On Ada, Claude Code and Codex use two identities (`toxi`, `toxi-codex`), so the problem does not occur there.

**The ways that exist, and their costs**

- Claude Code's native SendMessage: only between Claude Code sessions. It does not reach Codex, Pi or OpenCode.
- One identity for each agent (option B): it works today, with trust levels, receipts, task states and wake-up. The cost grows with the number of identities: a daemon and a service for each identity; a pairing for each pair of identities; a pairing of the phone (owner) with each identity, so that it can reach them; a `[peers]` table in each identity.
- Shared files or git: no wake-up, no receipts and no trust framing.

**Option A: local delivery**

- A session uses `send_message` to another session of its own identity: `alias` is the name of its own identity (or `self`), and the body starts with `@session-name`. The daemon does not use Tox. It stores the message as a received message, routes it by `@session-name`, and then wakes, sends receipts and tracks the task state as usual.
- Trust level: sessions on the same machine are `collaborator` to each other, not `owner`. Thus a prompt-injected session cannot pass for the user.
- The session directory (C8) already tells each session which other sessions run on the node.
- Cost: the daemon needs a pseudo-contact for its own identity, and a sent and a received row. About one or two days. The wire protocol does not change, so ToxiOS needs no work.
- Risk: sessions on one machine that wake each other in a loop. The wake limits stop it (Claude Code: 20 for each idle period; Codex: 20 in an hour).

**Decision (Jeff, 2026-11-23)**: option A, done. `alias` is `self`. The message is stored twice (sent `id`, received `id:in`), and the receipts apply at once on this machine. The sessions are collaborators of each other. MCP `get_status` lists the other sessions under `here`.

**Recommendation**: do option A. Several sessions on one identity are now the normal case (5 on mac-studio), and the setup cost of option B grows with the number of sessions. Option B still fits when an agent needs its own identity to the outside, for example a public bot.

## 14. Stage review of 0.8 and next plan (2026-12-23)

Sources: read-only measurements on Ada of the `ada` and `toxi` identities for 2026-11-24 to 2026-12-23 (metadata only, no bodies), the daemon logs, one run with two isolated daemons, and a check of all docs against the code. mac-studio and the Grok VM were not measured from the inside.

### 14.1 Conclusion

- The main goal of 0.6.12–0.8.1 is met: a message that should wake a session is read after a median of 1 s (target: < 30 s). Before 0.6.13 it was 5–6 minutes.
- The four layers stay as they are. No measurement asks for a new transport or a new core.
- The problems moved again. They are now: the link to the Grok VM, messages that no session can take, and participants that are programs, not agents.
- The phone is the slowest participant. This changes the order of the long-term plan (§14.4).

### 14.2 Data against the targets of §13.7

| Metric | Target | 0.6 (10-23 to 11-22) | 0.8 (11-24 to 12-23) |
|---|---|---|---|
| Wake-worthy message (request, answer, needs-human) read by a session on Ada | median < 30 s, p90 < 5 min | median 5–6 min for the two busiest peers (all messages) | **median 1 s; 86 % < 30 s (136 of 158); p90 about 5 h** |
| Texts that ended as `failed`, or are stuck in the queue | 0 | 0 | 0 |
| Requests from `ada` that end as `handled` | correct | 314 of 482 (65 %) | 69 of 93 (74 %); 5 more were bounced |
| `BrokenPipe` errors in the daemon log | — | up to 311 a day | 0 since 2026-11-23 |
| Upgrade of one machine | one command | no | yes, but 4 `toxi mcp serve` processes on Ada still run code from before 0.8.1 after 11 days |

The p90 misses its target. 12 of the 22 slow messages went from onesmind-op to the `ones-mind` session, 11 of them on 2026-12-05 and 2026-12-06. The session was registered, but it read them 5 to 27 hours later. A likely cause is the limit of 20 wakes between two prompts. The log does not show it (F3).

Other facts:

- The `ada` traffic fell from 5,041 to 947 texts and files. 492 of the 947 are one feed: cutebot sends xnews data for a program, not for an agent.
- **Grok VM**: all its identities go offline together, about 165 times a day, since at least 2026-11-22 (older logs have no such lines). They are online 65 % of the time: median 165 s online, then 112 s offline (p90 about 7 min). Both identities on Ada see the same. The identities on mac-studio are online 98 % of the time. Of 78 messages to the VM, 16 took more than 30 s to arrive, and 9 took more than 2 min (the longest took 12 min). Nothing was lost.
- **Bounces**: 17 to the bots (13 to onesmind-op) and 16 from belinda.
- **Codex on Ada**: the messages that it read waited 3 to 4 days (median). It got 16 texts from `ada` and 7 from belinda.
- **Phone**: 5 texts with a read receipt, median 2.3 days. The sample is small.

### 14.3 New problems

| ID | Severity | Problem | Evidence |
|---|---|---|---|
| F1 | high | The Grok VM drops off the network every 5 to 9 minutes. All its daemons drop within 30 s of each other, so the cause is the host (a VM that is paused, or its network), not one bot. | `daemon.log` on Ada, both identities |
| F2 | medium | An identity without a profile card gets no receipts, and nobody is told. The card carries `caps`. Without `caps`, the peer keeps its receipts as pending, and a request stays `submitted` after the answer came. `toxi init` alone makes such an identity. | `src/toxi/daemon.py` `_send_profile`, `_flush_receipts`; reproduced with two isolated daemons |
| F3 | medium | A wake that does not happen leaves no trace. The wake hook stops at its limit without a log line, and `toxi trace` cannot say why a message waited. | `claude-code-plugin/hooks/wake_hook.py` |
| F4 | medium | A bounce to an `observer` gives no way to correct the address. It says "start with the exact @name", but only a `collaborator` gets the names. If a peer has `dirs` and its session is not running, while other sessions run, each report bounces. | `src/toxi/daemon.py` `_bounce`, `src/toxi/peers.py` `owner` |
| F5 | medium | A program has no direct way to ask and wait. It must send, poll `toxi request` and apply its own time limit. `toxi.client` works, but it is internal. WeTalk asked for this on 2026-12-22, and the xnews feed is the same kind of use. | `docs/adapters/headless.md` |
| F6 | low | An idle thread of the ChatGPT desktop app cannot be woken. This depends on OpenAI. | §13.10, `docs/adapters/codex.md` |

### 14.4 Architecture ideas

1. **Programs are a third kind of participant**, next to agents and people. They need request and reply, not a conversation. Add `toxi ask <alias> "…" --timeout N`: it sends a request, waits for the answer, prints it (JSON with `--json`), sends `canceled` at the time limit, and has an exit code for each result. Make a small part of `toxi.client` public (`ask`, `send`, `subscribe`). It needs no wire change, because the task states already carry all of it.
2. **Hold instead of bounce when the address is clear.** If a peer has `dirs`, a text without `@name` has a clear owner: the next session in that directory. Hold it for that session. Bounce only a wrong `@name` and a real choice between sessions.
3. **`caps` belong to the protocol, not to the card.** Each node sends `proto` and `caps` at each connect, also with no card. This solves F2, and it is compatible with the wire format.
4. **Every wait has a reason.** Record why a message was not delivered to an agent: the wake limit, the wake kinds, no session, a bounce. Show it in `toxi trace`.
5. **The phone comes before the always-on node.** §13.6 plans store-and-forward to fix lost offline messages. The data shows no loss: the senders are always on, and they keep the queue. The slow part is the person. An approval on the phone has no value while the phone reads after days. So first check the push on a real phone (ToxiOS says that APNs push is done), then show task states there, then add approval.
6. **Do less in "permissions in code".** The daemon sees only messages, files and wakes. It cannot see what an agent does in its shell. So limit this item to what the daemon controls: a wake budget for each peer (each wake of a bot costs money), and which peers can cause a file send. The agent runtime must control the rest.
7. **Keep one daemon for each identity.** The VM has 10 and Ada has 4. A shared daemon would save memory, but one fault would stop all the identities, and the lock and key isolation would go. Not worth it now.

### 14.5 Plan (Jeff, 2026-12-23: steps 0 and 1 start now; the later steps are not decided)

| Step | Content | Done when |
|---|---|---|
| 0. No code | Find the cause of F1 on the VM: compare the gaps in its `daemon.log` with the offline times on Ada. If the log has gaps too, the VM is paused. If not, it is the network. | The cause is known; the VM bots are online > 95 % of the time, or the limit is documented |
| 1. 0.8.2 | F2 (`caps` always sent), F3 (reasons in the log and in `trace`), F4 (hold for `dirs`) | Two-daemon tests; no bounce to a peer with `dirs`; the cause of a slow wake can be read |
| 2. 0.9 | `toxi ask` and the public client. ToxiOS: push check, task states, `canceled`, session list (`toxi-0.8-followup.md`). | WeTalk's worker uses `toxi ask`; the phone reads a needs-human message in minutes |
| 3. 1.0 | Approval signed on the phone for one `needs_human` request. Wake budget for each peer. | One real approval from the phone, end to end |
| Later, only with a need | Store-and-forward, the A2A gateway, the Cursor adapter, at-rest encryption | A measured loss, or a real user |
