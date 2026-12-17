# AMuseD plugin for Dux Modular Shell

One DMS bar widget brings Muse to the desktop. Its popout combines a status panel, chat views and live voice controls. Each voice call starts in a fresh side chat. Open a fresh chat with one hotkey, return to the main Muse conversation with another, or resume a recent side chat. Main shows both desktop and mobile messages. The companion follows main and handles explicit requests for attention even with the popout closed.

## Bar widget

| Input | One effect |
| --- | --- |
| Drop a local file | Queue a copy in the inbox. Leave the original in place. |
| Choose **Start voice** in the popout | Show the new side chat and audio devices. Explicit confirmation starts one live call. |
| Choose **End call** on the bar or in the popout | Stop microphone capture and playback immediately. End the call. |
| Click | Open or focus the status panel on this display. |
| Choose an action on a badged item or native notification | Perform only the labeled action for that item. |

Consume each gesture once. A drop or button press never also opens the status panel. Show **idle**, **live voice**, **thinking** and **item ready** distinctly at bar size, even across the room. During a call, keep the microphone state, chat label and End call control visible above other activity. Thinking means a reply is pending. Keep the file or question badge visible during either activity. Clear it when the item is handled, independently of chat unread counts. Check that each state is legible at the smallest supported bar size.

**Scope.** The design includes an inbox per host, file delivery to an outbox, live voice in a side chat, actionable notifications and the status panel. A file upload, voice call or notification click must retain its own destination across view changes. The companion owns desktop policy and I/O. AMuseD stays headless and owns authentication and transport through the Gadget SDK.

**File locations.** Each desktop watches `~/amused/inbox/` for uploads and delivers files to `~/amused/outbox/`. Status cards use a separate private cache.

A voice hotkey, wake word, `show_image`, launcher and volume commands are outside the current scope.

## Hotkeys and chat destinations

| Proposed DMS IPC command | Behavior on the focused display |
| --- | --- |
| `dms ipc call muse newChat` | Open a blank popout and focus its composer. Each invocation selects a fresh side-chat UUID. The first send creates the conversation in Muse. |
| `dms ipc call muse mainChat` | Open or focus the existing main conversation. Restore its draft and available transcript. Repeated presses keep the same conversation open. |

The user chooses the key combinations in the compositor. If the popout is already visible on the focused display, switch its contents and focus the composer in place. Only `muse toggle` toggles visibility. The IPC handler is available once the widget is on a bar. Opening or switching views never submits a prompt.

Keep drafts, transcript rows, and pending turns keyed by destination. A view switch leaves an in-flight turn attached to its original chat. If a side chat finishes while the user types in main, the reply updates only the side chat. A QML reload restores the selected view from the companion. Main always targets the broker's `{"main":true}`, including after a companion restart. The session ID in a main-chat acknowledgement identifies that conversation in Muse. Continue addressing it as main on subsequent sends.

**Recent chats.** Pin Main at the top of a keyboard-accessible selector. Below it, list pinned side chats and other side chats from this companion run by most recent activity. Show a short label, last activity, and draft, pending, or unread indicators as applicable. Discard an empty, unused side chat when leaving it unless it is pinned. Selecting a row restores its UUID, draft, transcript, and turn status without creating a chat. Mark new messages unread when their destination is hidden, including while the popout is closed. Clear the indicator when the user views the new rows. A correction to a row adds no second unread message.

An active call has its own protected row. Selecting it shows its chat without joining or starting a call. Restore pinned IDs and labels across restarts even if no transcript survives.

### Pinned destinations

Configure two dedicated side chats in Recent chats. Allocate a fresh UUID when creating each chat. Save its UUID and label in user state local to this host. Removing a pin disables its route. Explicitly restoring a previous pin for that role reuses its saved UUID. Pinning sends nothing. A new UUID becomes a Muse conversation on its first real send.

| Pinned chat | Use |
| --- | --- |
| **Inbox — `<host>`** | Give each desktop its own UUID and a distinct short alias. Route all drops on that host to its Inbox. |
| **Actions** | Send explicit notification replies to this persistent chat. Keep its UUID separate from the Inbox and every voice call. |

Choose a different alias for each desktop during setup. Pins stay out of shared settings, so the companion cannot check aliases on other hosts. Route by UUID even if two labels match. A machine rename or label edit keeps the same UUID. Never fall back to Main, the visible chat or a different host's Inbox.

The [broker](#broker-and-provider-contracts) supports UUID lookup and sends. It exposes no chat title setter. Show the full Inbox label in DMS. Preview the label at setup and explain that Muse and mobile readers will see it in the drop message. Never insert the system hostname automatically. Verify how Muse displays the chat title separately.

## Main chat and mobile sync

**Live messages.** As soon as operator access and registration are available, call `Client::subscribe_chat_to(&MediaDestination::Main)` and drain `next_event()` independently of desktop sends. Keep this subscription while a side chat is selected or the widget is disconnected. Show mobile user messages and Muse replies even before the first desktop send.

**Identifying main.** The broker's `main: true` labels the subscription. The Rust SDK forwards every event on it. At each subscription start, establish the main session ID from an explicit main identifier in a verified history response or a snapshot carrying both `is_thread: false` and `session_id`. A real desktop main acknowledgement can also establish it. Never infer it from the first message or send a probe prompt. Accept only matching events and reject conflicting IDs or thread markers.

Before identification, hold at most 64 events or 2 MiB, whichever comes first. On overflow discard the backlog and mark a gap. If neither read-only source works, show “Main sync unavailable” and keep desktop sends usable. Once identified, including by a later desktop acknowledgement, clear that warning and drain matching events in order. Keep any gap visible until recovered. **Cold-start mobile sync requires a paired-host check** that proves one read-only source works with concurrent side-chat traffic.

**One transcript.** Key each row by destination and Muse message ID. Use the widget request ID for a pending desktop send. On acknowledgement, index the user row by `turn.ack.message_id` and the optional alias `turn.ack.reply_to_message_id`, as the [Rust follower](#rust-client-contracts) does. Merge user echoes under either ID, including echoes received before the acknowledgement. Never match by text. A mobile message cannot acknowledge a desktop send. The feed supplies the shared conversation. The SDK turn follower alone decides which replies belong to a desktop text turn and how it ends.

Assemble each feed message once. Track the event sequence for saved rows separately from live deltas, resetting both on resubscription. A fragment received without its start waits for complete text. For a desktop reply, prefer the follower's full text over feed fragments. A display-ready saved row supersedes both. Compare SDK revisions only within their turn. A retraction removes the desktop attribution and its provisional text. Keep independently confirmed main-chat content in its correct place, including replies to mobile messages.

**Startup and gaps.** Show cached rows immediately. Wait for live readiness before fetching bounded pages of history through the operator's `vm.request` to `GET /chat/history`. Merge by ID while continuing to drain live events. Older history must never undo a correction or resurrect retracted provisional text. On disconnect, overflow, or catalog reconnect, mark the gap, close the old feed connection and resubscribe on a fresh connection with backoff. Repeat the catch-up. Ignore late results from earlier subscriptions.

Do not rely on subscription replay for message history. Verify main selection, mobile event delivery, simultaneous subscriptions, history ordering, IDs, and pagination on a paired host. If history is unavailable or cannot cover the gap, show that earlier messages may be missing and keep live chat usable.

## File transfers and status cards

AMuseD's [paired-host results](#broker-and-provider-contracts) cover transfers between a paired host and the Muse VM. Muse must export each file under the device-readable VM root. The plugin must verify local publication and receipts. No URL or shell fallback is required.

### Inbox

1. Watch only `~/amused/inbox/` on the desktop, without recursion. A widget drop and a script writing to the folder enter the same queue. Process a complete file on close after writing or atomic rename into the folder. Scripts should publish the optional `<id>.json` sidecar first, then rename `<id>.<ext>` into place. Reserve `<id>.json` for pairing by ID. Never enqueue it as a payload. Bound pending sidecars and move expired orphans to `inbox/failed/` with a reason. Accept a bounded `note` and a `kind` of `screenshot`, `photo`, `pdf` or `other`. Kind describes the item. For example, a diagram saved as PNG can be `other`. The sidecar cannot select a path, change the target or expand the allowed types.
2. Claim each item once. Open the claimed file without following symlinks, check that it is a regular file and copy it into private staging with a size limit. Validate, hash and send the same stable copy. Require a matching allowed extension and content (JPEG, PNG, GIF, WebP or PDF). Reject symlinks, executables, unknown types, invalid sidecars and oversized files with a reason in `inbox/failed/`. Never open or execute a drop in a desktop application. Never downscale.

   Bind the item ID to this host's Inbox UUID before dispatch. Leave unbound drops pending if the pin is missing or invalid. If the pin changes or is removed, hold unsent items already bound to the old UUID for review. Never retarget them automatically.
3. Use the [Rust image helper](#rust-client-contracts) with the exact length and a nonempty prompt. Up to and including 2 MiB goes inline via `chat.image` (`send_image`). Above that, include SHA-256 in the prompt. The helper uploads the original and sends **one** message with the VM path and prompt. For a PDF, use `vm.upload` to a new path, then send one text turn with the confirmed path and SHA-256. Include the Inbox label and optional sidecar note once in the prompt or reference message. Check the complete message against the text limit.
4. Keep a durable record of item ID, digest, destination, dispatch stage, VM path if known and message receipt. Mark an attempt before each dispatch. Treat the combined large-image helper as one attempt covering both effects. A crash inside it can leave an unconfirmed VM file. Move the item and sidecar to `inbox/done/` only after chat acknowledgement. A confirmed upload alone is insufficient. On failure move them to `inbox/failed/` with the reason. On restart reconcile moves against the record. Reuse confirmed uploads on an explicit retry of a refused message. Quarantine an uncertain upload or send as “Delivery unknown” for inspection. Never automatically repeat it, even after a crash.
5. Follow replies in the item's original Inbox for **both** image paths and PDFs. Keep the connection and destination slot through the reply outcome, even after moving the item to `done/`. Update the transcript and unread count there. A lost reply cannot turn an acknowledged upload and message into a failed drop. See [Following image replies](#following-image-replies).

### Following image replies

The pinned SDK's [`start_chat_turn`](#rust-client-contracts) sends text. Inline images and VM-backed image references return acknowledgements without followers. These paths need an SDK extension or adapter. Prepare a ready subscription before sending to an existing chat. For a new side chat subscribe after acknowledgement and handle the first-send gap. Feed the receipt and both user ID aliases into the same attribution logic as text. Keep the follower until a terminal result or deadline. Never send a second text prompt to start a follower.

### Outbox and status panel

Proposed provider surface under a separately granted namespace, using the [AMuseD file convention](#broker-and-provider-contracts) and the [provider retry contract](#broker-and-provider-contracts).

- `amused.inbox_status()` returns pending, done and failed counts. Include quarantined items in failed. Omit filenames and contents.
- `amused.deliver({id, source: {vm_path}, sha256, kind, dest_name?})` carries metadata only. Muse exports the file, computes its digest and supplies a stable operation ID. Use `vm.download` with `Client::download_to_path` targeting a new file in private staging on the destination filesystem. The helper publishes to its supplied path after length checks, before the companion can verify the digest. Require a relative VM path. File drops also require `dest_name` as a single safe basename. Reject traversal, local symlinks, executable content and unsupported types. Verify transfer completion, size, kind and digest in staging before either operation below.

The VM file service must confine reads to the export root, including symlink resolution. Verify this at the source. The [broker download](#broker-and-provider-contracts) validates path syntax and returns bytes and length. The companion cannot inspect the VM inode. A matching digest verifies the content only.

**File drops.** Publish verified files atomically under `~/amused/outbox/` without replacement. If the outbox is unavailable, report the failure without writing elsewhere. Never auto-open a file. Return a delivery receipt with ID, name, byte count and digest only after publication. Muse can then report delivery. Remember completed IDs across restarts. Repeating the same request returns its receipt. Reject changed arguments for an existing ID. Reconcile interrupted publication before retrying. An unconfirmed result stays unknown. Respect the invocation deadline and clean up failed staging files.

**Status panel.** Show the current assistant state and time-limited information cards. Proposed `kind: perch` on `deliver` reuses the verified pull and bypasses the outbox. Forbid `dest_name`. Each new bundle gets a new ID and an increasing revision. Validate a small, bounded data schema with timestamps and expiry. Reject malformed or expired bundles before publication or acknowledgement. Atomically replace only the private cache with a newer valid revision. Return a cache acknowledgement with ID and revision. Keep the current bundle and receipt only. An identical retry is a no-op. Reject conflicting or older updates. Render plain data only. Keep the last valid bundle marked stale when refresh fails or it expires. A card cannot issue commands or cause playback. Opening the status panel needs no prompt or desktop scan.

## Live voice in a side chat

**Create a fresh dedicated side chat for every call.** Keep it in Recent chats for text follow-up. Starting another call always allocates a new UUID, even from a previous call's chat. Never reuse a pinned chat, Main or the current selection. A new chat separates call history but cannot by itself prove which messages belong to the call.

### Binding and transcript

[AMuseD](#broker-and-provider-contracts) accepts an optional `thread_id` in `call.start`. The [Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk/blob/6a1630e38ee1444b648beea70b02a2ef10bc9ac1/linux/src/musegadget/voice_call.py) checks that readiness echoes the requested thread and identifies the call. The reply contains a connection-local `call` handle, a `call_id`, a voice `session_id` and a `thread_id`. Use the handle for controls and transfers. Match notifications by connection, handle and call ID. Neither readiness nor the [offline fixture](#acceptance-fixtures) establishes which identifier addresses the side chat in `chat.subscribe`.

**Release requirement.** Verify fresh chat creation on a paired host. Test whether `call.start` creates the side chat when given a fresh `thread_id`. If it requires an existing thread, the companion needs a separate operation to create a new one before each call. Neither path may send a text prompt. Confirm the mapping to a subscribable side-chat UUID by lookup, subscription and phone history before enabling live voice. Never infer the chat from the voice session or omit the target. If the service only accepts existing threads and cannot create a new one without a prompt, keep Start disabled.

**Live captions.** `call.event` reports response state, working state, audio metadata, playback flushes and Muse's `transcript_delta` and `transcript_done`. Append deltas and replace with the complete caption by call and response ID when present. A response ID can be absent. Keep ambiguous captions temporary. `response_done` can precede the last media or words. These events supply neither a caller transcript nor a durable chat message ID. Never post captions back to chat.

**Chat history and mobile.** Keep the independent Main feed running. Subscribe to the bound side chat on a separate connection and drain it during the call. Reconcile on attach, after gaps and after end with bounded `GET /chat/history` pages scoped to its verified `session_id`. Use the [main transcript rules](#main-chat-and-mobile-sync) for IDs, corrections and unread counts. Only confirmed chat rows enter scrollback. Keep captions separate and retire them at end. Verify that Muse saves both speakers' turns in this chat and that they survive reopening on mobile. If either side is absent, report incomplete history. Full transcript sync then needs upstream persistence or a supported way to obtain and correlate the missing rows.

Treat phone messages and their replies as ordinary chat rows, even in the active side chat. Never interpret them as call controls. Play only PCM from this call's output pipe. Never synthesize speech from a chat event. Verify that a concurrent phone turn cannot inject its reply into that pipe. If isolation is unverified, keep live voice disabled. The companion cannot separate speakers or origins from raw PCM.

### Audio transport

AMuseD issue #3 tracks the broker and Rust SDK work for live calls. The companion owns the microphone and speakers. AMuseD stays headless. Use one dedicated operator connection for call control and two persistent, one-way pipes for audio.

| Path | Data |
| --- | --- |
| Companion ↔ AMuseD over the Unix socket | JSON-RPC for setup, controls, events, captions and results. Each successful `transfer.open` reply passes one descriptor via [`SCM_RIGHTS`](#broker-and-provider-contracts). |
| Microphone → companion → `call.input` → AMuseD | The companion writes PCM. The broker consumes it as it arrives, before EOF. |
| AMuseD → `call.output` → companion → speakers | The companion continuously drains PCM from the same call. |

Both pipes carry raw PCM16LE, mono, 24 kHz (48,000 bytes/s per direction). Keep PCM out of JSON-RPC, QML, files and logs. Pipe reads can split or combine writes. Preserve partial samples between reads and assemble 960-sample frames (1,920 bytes, 40 ms) for the SDK. An incomplete 16-bit sample at EOF is an error.

**Current support.** [AMuseD](#broker-and-provider-contracts) streams output but stages each input upload until EOF and a matching `transfer.source_done`. Sending one frame per upload would require 25 descriptor handoffs per second. The [Rust client](#rust-client-contracts) handles call RPCs and notifications. It rejects generic `transfer.open`, and its [typed transfers](#rust-client-contracts) lack both call operations.

Add both operations to the Rust SDK. Reuse descriptor validation, result routing by transfer ID and [managed cancellation](#rust-client-contracts). Classify continuous `call.input` as a streaming upload in Rust when opening the transfer. In AMuseD set `remote_possible` before handing the first samples to the call and keep the stream cancellable. From then until confirmed completion, cancellation or disconnect leaves the upload outcome unknown (`outcome_unknown`), even if the call ends cleanly. Never replay those samples.

**Compatibility.** Require [`call.capabilities`](#broker-and-provider-contracts) to advertise continuous input and its limits. Opt in explicitly when opening the input pipe. Today's `pipe_binary_io` flag and `realtime_input` option do not establish continuous input support. Keep Start disabled with a reason when the required broker or client support is missing. Keep existing chunked PCM and WAV uploads available to other clients. Never mix chunked and continuous input on one call.

### Start, audio and stop

1. **Start.** Allow one call per graphical UID across displays. Show the fresh target, microphone, output, idle timeout and maximum duration. Require explicit local confirmation for this call. A message, command, chat hotkey, reload or reconnect cannot start audio. Reserve the destination and connection budget. Reject a busy target, keep drafts, defer inbox items and leave action replies unconsumed. Other chats stay usable.
2. **Connect.** On the dedicated `Role::Client` connection, recheck grants and capabilities. Install the event consumer before `call.start`. Pass the verified thread and the displayed `idle_timeout` and `overall_timeout`. Set `wait_ready`, `emit_events`, `capture_output`, `realtime_input` and `half_duplex` to true. Use `call_with_timeout` with room for readiness and cleanup. The Rust default is 30 s and the Gadget SDK allows 35 s for readiness alone. Show Connecting with Cancel.
3. **Attach.** Verify the ready reply and side-chat subscription. Open both transfers against the returned call handle. Require a single input writer and output reader. Before opening devices, recheck the call is active, both pipes and the event channel are healthy, the start request is current and the session is unlocked. Show the mic indicator and End call control first. On cancellation or setup failure, close any acquired descriptors and end the admitted call. Close the dedicated connection if the handle is unknown. Ignore late readiness and close late descriptors.
4. **Talk.** Service capture, playback and control independently. Use bounded queues and cancellable I/O. A blocked pipe must never delay End call. A successful write only puts bytes into the pipe. Do not wait for an upload receipt per frame or retry uncertain audio.
5. **Stop locally.** Switching views or closing the popout leaves the call active with its bar controls. On End call, lock, logout, device loss, loss of the controlling widget, timeout, transport failure or call notification loss, immediately stop capture and playback. Discard queued audio and ignore late media. Issue `call.end` once if the handle is known. Never auto-redial.
6. **Settle.** Reconcile `call.ended` and the end reply once by call identity. Report an unconfirmed end as unknown and incomplete media drain separately. Bound cleanup, close both descriptors and release the reservation. Keep the bound chat available for text.

**Input close.** On clean input completion, close the writer and immediately send one `transfer.source_done` with the total bytes written. Retain the broker's 10 s grace period after EOF for this count. Require a matching `transfer.ended` for success. Reject a missing or mismatched count. This final accounting never gates live consumption. On local stop or failure, cancel unfinished transfers instead of claiming completion. Keep the output reader open through cancellation until its result or the cleanup deadline. Neither control traffic nor cleanup may delay device release.

**Remote completion.** On output EOF or a remote end, close capture immediately. The broker can close its writer before `transfer.ended` arrives. Allow a bounded drain of the final reply while collecting the output and call results in either order. EOF alone confirms neither. A failed transfer, broken pipe, expired drain deadline or any local stop overrides the drain and silences playback immediately.

**Notification loss.** Monitor `Client::notifications_interrupted()` on the call connection independently of the event consumer. The [Rust SDK](#rust-client-contracts) can drop call events or raw transfer results while RPCs still work and buffered events remain. Abort setup or stop local audio on interruption or channel closure. Show the failure without waiting for another event.

**Remote stop timing.** The SDK gates outgoing audio when it receives a remote stop, then drains playback and runs cleanup. AMuseD publishes `call.ended` after that work. The companion may still be capturing locally during this interval. Keep the mic indicator and local stop control active until capture actually closes. A local watchdog must enforce the displayed deadline even if the terminal notification is lost. Releasing the device at the instant of remote stop would need an earlier broker signal.

**Duplex and interruption.** Start with half-duplex. During reply playback keep the input sample timeline continuous through the companion and broker. The Gadget SDK drops gated frames after counting their samples. There is no acoustic echo cancellation. Check actual speaker bleed and local buffering on the login.

The broker supports best-effort `call.barge_in` on a ready call. The widget has no interrupt button or automatic talk-over. The broker output sink's `flush()` does nothing. Already queued or piped audio may still play. Before proposing an interrupt control, measure the audible tail with a test client on its own call connection. This optional experiment does not gate half-duplex calls.

### Latency and deadlines

**Pacing.** In a broker simulation with 50 synthetic frames at 40 ms intervals, alternating 4 and 12 ms upstream send delays raised the last frame's submission-to-mock time from 42 ms to 459 ms. Local transfer receipts stayed under 2 ms. The broker's `_CallInputSource` lacks `backlog_bytes`, so the [Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk/blob/6a1630e38ee1444b648beea70b02a2ef10bc9ac1/linux/src/musegadget/voice_call.py#L886-L897) waits a frame duration after each send. Expose queued bytes to enable catch-up pacing. A persistent pipe alone cannot correct this delay.

**Stale audio.** Start testing with a 200 ms input budget (five frames) from capture through the last cancellable point before upstream send. Include delays in the companion, pipe, broker and SDK. The pinned Gadget SDK's `VoiceCall` checks the microphone gate and epoch only. It needs to carry each captured frame's deadline through pacing into `input_admissible`. Check that deadline under the [send lock before encryption](https://github.com/facebookincubator/muse-gadget-sdk/blob/6a1630e38ee1444b648beea70b02a2ef10bc9ac1/linux/src/musegadget/link_client.py#L786-L814). On expiry discard pending speech, fail the call visibly and stop both devices. Bound playback buffering separately and stop on sustained backlog.

Once encryption starts, delivery can be uncertain. Cancelling a blocked socket send can close the shared Muse session. Stop local audio without waiting for that send. Never retry the frame. Mark gaps in affected feeds and recover chat independently if the session drops.

**Open protocol question.** Raw PCM carries no timestamps. Dating frames on broker read misses time spent in the pipe. Before enabling voice, verify a way to bound capture age across that boundary. One option is to send a monotonic capture start time over the control socket and derive frame times from sample offsets. This requires a common clock, continuous sampling including silence, and a bound on clock drift. Stop on a discontinuity or loss of that bound.

**Duration.** `call.start` defaults to 45 s idle and 300 s overall. The broker accepts an explicit `overall_timeout` up to 3,600 s. Today [every transfer](#broker-and-provider-contracts) expires 300 s after admission even while bytes flow. Use 240 s only as an initial test budget.

For both persistent pipes, use the owning call's remaining lifetime plus bounded cleanup and drain time. Allow time for the Rust client to receive terminal results. Give continuous input a separate byte limit sized for the negotiated duration. At 24 kHz, one hour needs 172,800,000 bytes per direction, within the current 256 MiB output cap. Keep the 300 s deadline for files and individual input chunks. Never reopen a pipe to extend a call.

## Native notifications and replies

Muse requests attention by calling the AMuseD provider tool `desktop.notify(title, body?)`. The companion submits a native notification on the graphical user's session bus even when the popout is closed. Chat updates, turn completion, and transcript replay stay silent.

A successful invocation means the notification service accepted the request. Desktop notification settings control presentation. Report a missing service or a rejected request to Muse. Use plain text. Limit the title to 120 characters and the optional body to 2,000 characters.

**Buttons.** Extend `desktop.notify` with optional structured choices and a request ID. Provider calls carry no authenticated originating chat. Only the local **Actions** pin selects the reply destination. A notification cannot nominate another chat. If the pin is missing or invalid, reject requests for reply buttons before posting and report “Actions unavailable” to Muse. Plain notifications and local navigation still work. “Open main chat” sends nothing.

Bind each set of choices to the notification, request ID, Actions UUID and pin generation, provider connection, description generation and expiry. Show what the user would approve and that the reply goes to **Actions**. Mirror pending items in the status panel if native actions are unavailable. Advance the pin generation and invalidate outstanding choices on removal, replacement or restoration, even when the UUID returns to its previous value.

Return the receipt as soon as the notification service accepts the request. Only an explicit click can send the selected choice and request ID to Muse in **Actions**. Reserve that destination and a turn slot first. If busy, show the refusal and keep the choice available in the status panel until expiry. Do not queue an approval. At dispatch, recheck the pin UUID, generation and choice and consume the request once across both surfaces. Ignore duplicate, replaced, expired or revoked actions. A timeout, dismissal, replay or delivery receipt never means approval. Never execute a supplied shell command. Report refusal or unknown delivery without replaying the click.

## Process and permissions

```text
DMS bar / hotkeys / popout ── private NDJSON socket ── Rust companion ── amused-sdk ── AMuseD ── Muse
                                                           │
                                             files, audio, notifications
```

- **DMS widget.** Open the popout on the focused display. Support text selection and a message composer. Include the destination in each send and each transcript update.
- **Desktop companion.** Run one Rust process per UID as a systemd user service tied to the graphical session. Support one graphical login per UID. All displays share its state. It owns drafts, in-memory transcripts, subscriptions and desktop integrations. Send a fresh snapshot to each widget that connects to `$XDG_RUNTIME_DIR/amused-dms-plugin/bridge.sock`. Use a private directory (0700), socket (0600), and single-instance lock. Keep chat, file contents and audio out of logs.
- **AMuseD.** The daemon owns pairing and Muse registration. The companion connects to `AMUSED_SOCKET` (default `/run/amused/control.sock`). Operator access enables chat, realtime calls, media and VM transfers. Separate UID namespace grants enable publication of `desktop` and the proposed `amused` commands. These grants apply to the Unix account. They do not authenticate a chat or replace local user consent.

**Independent permissions.** Use a separate provider connection per enabled namespace, apart from the operator chat feed. One bad command withdraws a peer's [whole description](#broker-and-provider-contracts). Disable affected actions on local opt-out, grant loss or disconnect. Recheck consent before each effect. Report operations already dispatched as uncertain if their result is lost. A grant for one namespace cannot authorize another.

**Grant changes.** The namespaces in `hello` are a connection snapshot. The broker can request another `provider.describe` on that same connection. Route each describe and its `ClientConfig::notification_tx` through one serialized state owner per connection. At every describe, invalidate the previous generation's actions, then drain queued rejections **before** returning the enabled commands with local status reset to unconfirmed. This can expire buttons on unrelated grant changes. A rapid revoke and regrant can supersede a rejection, so waiting for rejection alone is unsafe. Keep chat subscriptions off these connections so SDK subscription replay cannot defer the rejection behind a new describe. A `provider.description_rejected` has no revision. On rejection, notification channel loss or disconnect, mark the affected provider unavailable and invalidate pending actions. Ignore old connections and late invocation results from earlier descriptions. If ordering is ambiguous, recover with a fresh connection and bounded backoff. Never loop on a denied grant.

**Notification status.** Refresh `status.get` after description and registration changes and when opening the popout. The [host catalog](#broker-and-provider-contracts) can report “Listed on host” when the command is both local and acknowledged. It cannot prove ownership, even if the rejection channel is empty. Show local delivery as unconfirmed until this companion handles a real invocation and the notification service accepts it. A catalog response can never clear a local rejection. Do not post test notifications to establish readiness.

Revoking a provider namespace leaves operator chat access intact. Publishing the changed catalog can interrupt the shared Muse session. Preserve acknowledged rows, record any interrupted turns, and restore the main subscription after registration. If the call transport breaks, end local audio. Never restart a call or replay a prompt, transfer or click during recovery.

### Capacity and retention

Size the companion against the deployed AMuseD and Gadget SDK versions. The current limits apply at different stages.

| Stage | Verified limit |
| --- | --- |
| [AMuseD text send](#broker-and-provider-contracts) | 64 KiB of UTF-8 per prompt. Limit widget input to 16 KiB. |
| [AMuseD transfers](#broker-and-provider-contracts) | 2 MiB inline image, 256 MiB VM file. Four active transfers per connection and sixteen daemon-wide. The shared 8 MiB staging budget reserves 2 MiB per inline image and 1 MiB per chunked call input transfer, even for one frame. |
| [Realtime calls today](#broker-and-provider-contracts) | One active call per connection. One output reader per call. Up to 1 MiB per input chunk and 256 MiB per output transfer. Each transfer has a 300 s deadline. |
| Call queues | Broker caps of 8 MiB queued input, 4 MiB queued output and 512 events per call. Keep local buffers much smaller to limit delay. |
| [Provider registration](#broker-and-provider-contracts) | 256 KiB for the entire encoded registration, including other commands. Keep descriptions small. |
| [Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk/blob/6a1630e38ee1444b648beea70b02a2ef10bc9ac1/linux/src/musegadget/link_client.py#L66-L78) | 256 KiB per chat event and 1 MiB per buffered response. History pages must also fit the [broker frame](#broker-and-provider-contracts) with JSON overhead. |
| [Rust subscriptions](#rust-client-contracts) | 32 opening, active, or retiring subscriptions per connection. Each buffers up to 64 events and 2 MiB of JSON values. |
| [Rust follower](#rust-client-contracts) | Up to 32 assistant messages of 64 KiB each per turn. A single turn can exceed the initial scrollback budget. |

Keep a long-lived connection for the main feed. Reserve a separate turn slot for Main. Bound simultaneous side turns. For **every** turn, including Main, acquire its slot and open a dedicated `Role::Client` connection before dispatch. Count file and action sends against the same turn budget. Leave inbox items pending while their destination is busy. The SDK [retains a slot through unsubscribe](#rust-client-contracts) and subscribes to a fresh side chat only after sending. Close the turn connection before releasing its local slot. This isolates slow unsubscribe from subsequent turns.

Budget a live call separately. Reserve one connection for control and both audio pipes, and another for the side-chat feed. Each pipe holds one transfer slot for its lifetime. Stream input into a bounded queue without staging the whole call. Enforce the advertised stream limits independently of the chunked upload budget. Other clients can exhaust the shared transfer slots. If either pipe is refused, release the other and keep the devices closed.

[`Connection::close()`](#rust-client-contracts) waits for local I/O only. The [broker](#broker-and-provider-contracts) can still count retiring peers against its 64 connections, including the operator. Limit connection churn, leave headroom for the feed, providers and retiring clients, and back off on admission failure. A reserved local slot cannot guarantee broker capacity. If admission fails, preserve the draft or queued item and send nothing. Size concurrency against measured teardown delay, memory and upstream limits.

Use 40 rows and 256 KiB as initial targets for completed scrollback across chats. Evict the oldest read rows first. If unread text must be evicted, keep the unread indicator and show that rows were omitted. Bound live message assembly separately and flag a gap on overflow. Keep a bounded recent list with one draft per entry. Protect Main, pinned destinations, the active voice chat, the selected chat, drafts, pending turns, and unread entries from automatic removal. When the list is full, drop the least recently active unprotected entry or ask the user to free a slot. Eviction affects local memory only.

## Streaming and delivery

AMuseD issue #1 closed with streaming implemented in both clients. Use the Rust SDK directly in the companion. The first GitHub release of each project (`v0.1.0`) predates streaming. For text streaming, pin `amused-sdk` to merged revision `e3916d8830cf9e80753558ecd14c38116d4c5975`. The broker wire protocol is unchanged. The matching CLI supports `amused sdk chat send --stream` for diagnostics. See AMuseD pull request #2 and Rust SDK pull request #1.

1. Accept one in-flight send per destination across text, files and action replies. A live call reserves its destination against these sends. A pending side-chat turn leaves the main composer available. On submit, capture the widget request ID and destination. For text, call `Client::start_chat_turn(&destination, text, timeout)` once with `MediaDestination::Main` or `MediaDestination::SideChat(uuid)`. Use a 180-second deadline. A refused send gets a failed row. An acknowledgement lost after dispatch gets “Delivery unknown.” Reconnecting never resubmits the prompt.
2. When the call returns a `ChatTurn`, record `turn.ack.message_id` on the user row and mark it sent before attributing assistant text to that turn. The companion owns the send from submission through completion, including across popout closure, destination changes, and QML reloads. Dropping the handle would stop the SDK follower.
3. Consume `turn.updates()`. Each `TurnView` contains the current assistant messages in first-seen order. Each message carries its ID, revision, full text, state, and attribution flag. Mirror full text to QML as a row replacement keyed by destination and assistant message ID. A slow consumer may skip revisions. A higher revision is sufficient to catch up. Apply the messages in the last view before handling its `end`.

| SDK message state | Popout behavior |
| --- | --- |
| `Streaming` | Show the current text. On a shared chat, `bound: false` means event order provisionally associates it with this send. Render it while that association holds. |
| `Done` | Keep the text visible. The live message ended and a saved row can still correct it. |
| `Final` | Replace the text in the same row, even when the replacement is shorter. |
| `Withheld` | Show a waiting indicator. A fresh side-chat subscription missed the start of this message. The SDK withholds the fragment until it has complete text. |
| `Retracted` | Remove provisional text and dependent replies from the cached turn before showing the failure. Preserve separately confirmed main-chat rows without the incorrect attribution. |

Only `TurnView.end` settles the turn. On `Completed`, finish the existing rows once. A successful main-chat turn can end with a `Done` message and `bound: false`. On `Interrupted`, keep the acknowledgement and any surviving partial text. On `Incomplete`, explain that the start of the reply was missed. On `TimedOut`, use `gap_possible` to explain when the whole first reply may have preceded subscription. On `Failed`, show the reported cause. If the updates receiver closes before a terminal view arrives, mark the reply interrupted. The user can choose whether to send again.

### Widget reconnect

The companion owns the transcript while the widget is disconnected. Send destination selection and draft edits to the companion as they happen. A send clears only the submitted draft revision for that destination. A new widget connection receives one authoritative snapshot before subsequent updates. Include the recent list and indicators, selected destination, its draft, sync and send status, visible message revisions, turn result, bar state, call status and destination, active actions and card freshness. Replace the widget model on receipt. If a correction or retraction happened during reload, the first frame already reflects it. A slow widget can reconnect for another snapshot while the companion continues following text. A snapshot cannot authorize microphone access or restart a call.

## Acceptance checks

1. **Keyboard routing.** Bind both IPC commands on a DMS test login. Invoke new chat twice, send once in each, and observe distinct side-chat IDs. Open main twice and observe the same main destination. Switch views with a draft and an in-flight turn. Check focus, draft restoration, and reply routing.
2. **Native notifications.** Close the popout. Invoke `desktop.notify` through a private broker with a recording notification service and verify one plain-text request. Replay chat events and verify the count stays at one. Remove the provider grant and verify chat still works. On a graphical login, check that an explicit request appears in the native notification center.
3. **Streaming through the widget.** Pause a fake Muse producer after the first fragment and wait until the popout shows it. Send a shorter saved correction and verify one row under the same ID. Repeat with main and a new side chat. On main, contradict a provisional reply while QML is disconnected. Verify the snapshot shows the failure and removes that reply from the desktop turn. An independently confirmed mobile reply must remain in main exactly once.
4. **Delivery failures.** Drop the broker after acknowledgement and verify the user row stays sent. Cover a fresh side chat with a missing start (withheld text, then correction or incomplete result) and a wholly missed reply (timeout with possible gap). Verify one upstream send per submitted turn. The upstream interop suite exercises these cases through both clients. The plugin check adds the companion socket and QML model.
5. **Recent chats.** Leave a pending side chat, type a draft in main, and close the popout. Finish the side turn and reload QML. Check its unread indicator, select it by keyboard, and verify the original UUID and reply. Return to main and verify the draft. No extra send or native notification occurs.
6. **Mobile sync.** Start with the popout closed and no desktop send. Inject side-chat traffic first. Send from the phone and verify both sides of the main exchange with zero desktop sends. Interleave phone and desktop turns, echo the desktop user row under its alias before acknowledgement, then correct a reply. Check one row per message and independent turn results. Repeat across a disconnect with overlapping history, then with history refused. Withhold both identification sources and exhaust the buffer. Verify the unavailable state, gap indicator, and absence of side-chat text. A later real main acknowledgement clears the warning but preserves the gap.
7. **Grant removal.** Revoke notifications after a desktop acknowledgement. Verify notification loss on rejection before catalog reconnect. After reconnect, verify one submission, a sent row with an interrupted reply, mobile sync recovery and a successful next turn. With a competing owner, deliver positive catalog status before rejection. Verify no local delivery claim. Queue a rejection across a second describe, then regrant. Verify recovery on a real invocation. Revoke the `amused` namespace separately. Verify the `desktop` grant remains valid and a fresh notification succeeds after registration. Revoke and restore the desktop grant before a rejection arrives. An old button must send nothing. A new request must work.
8. **Capacity.** Delay unsubscribe replies for successive main and side turns. Overflow the main feed under this delay and check recovery on a new connection. Exhaust the 8 MiB staging budget with image uploads. Verify a running call continues without staging PCM. Leave just one free transfer slot and attempt a new call. Verify visible refusal, no device access and no leaked slot. Fill the side budget and verify main still works with broker headroom. Separately hold broker teardown after local close and exhaust its connection limit. Verify bounded backoff, zero sends for refused admissions and recovery after cleanup. Stream more than 256 KiB across several messages, reload the widget and check active rows, draft preservation and bounded scrollback after completion.
9. **Gestures and status panel.** Test click, drop, Start voice, Cancel, End call and action selection on the same widget. Verify one effect per gesture, all four bar states and an independent badge. Pull successive, duplicate, older, expired and malformed card bundles. With the outbox unavailable, verify one private cache, receipts only for valid updates and no outbox files. Verify the last good data, stale indication and no command execution.
10. **Inbox.** Configure two hosts on the same Muse account with distinct aliases and Inbox UUIDs. Drop the same filename on each. Check each host's label in its own Recent chats. Verify the two messages appear in separate chats on mobile, each with the right Inbox label. Rename a host and restart. Check the saved UUID survives. Remove or replace a pin with bound items pending. Verify they stay held for review across restart. With no pin, new drops stay pending. Verify no cross-host delivery or fallback to Main.

    Submit a 2 MiB image labeled `other`, a larger original and a PDF with a sidecar. Reject an unknown extension even with `other`. Delay a payload after its sidecar and let another sidecar expire. Verify pairing and orphan cleanup. Switch chats and restart mid-transfer. Verify the pinned UUID, digest, counts, one message per valid item and correct final directories. Verify all three replies appear once in the original Inbox. Lose a reply after acknowledgement and check the item stays done. Replace a source path after staging. Verify only the validated copy can be sent. Test invalid files, duplicate events, lost upload and message acknowledgements and a crash after acknowledgement before the move. No implicit retry or second prompt.
11. **Outbox.** Deliver an exported image through the provider. Compare `~/amused/outbox/<dest_name>` with the original and verify the receipt’s byte count and digest. Lose the reply and retry the same ID after restart. Check that exactly one file exists and no application opens. Make the outbox unavailable and verify a new delivery fails without a fallback path or success receipt. Reject changed arguments, traversal, local symlinks, collisions, bad digests and partial downloads without publishing or confirming. Test an export-root symlink escape separately at the VM service.
12. **Live voice.** Run the following checks before enabling the feature.
    - **Compatibility.** With only today's capabilities, verify Start stays disabled and no devices open. Retest chunked PCM and WAV using the [Python fixtures](#acceptance-fixtures). Reject a second input writer or a mix of input modes.
    - **Offline transport.** Use a private broker, a fake VM and the Rust client. Exchange synthetic audio in both directions before input EOF. Cross 1 MiB of input without reopening either pipe. Split and combine frames across writes. Verify sample order and rejection of a trailing half sample. Verify one final byte count and reject missing or incorrect counts. Cancel after the VM receives audio but before EOF. Check for an unknown upload outcome and zero replay. After a long half-duplex reply, check the next captured speech is fresh.
    - **Duration.** Verify idle expiry separately. Set `overall_timeout` to 600 s, maintain activity and advance a simulated clock past 300 s. Both pipes must still work while file transfers and individual input chunks retain their deadlines.
    - **Backpressure.** Inject jitter and stall each reader and writer independently. Hold speech in the pipe past the age limit, then resume the reader. Repeat during SDK pacing and while waiting for the send lock. Verify expired frames never reach the fake VM. Separately stall a write after encryption. Allow uncertain delivery, verify no retry and check chat recovery on session loss. End a call with blocked I/O. Check bounded queues, visible failures, prompt device release and release of both descriptors and slots within the cleanup bound.
    - **Lifecycle.** Delay or mismatch readiness, cancel during setup, refuse the second pipe, break either pipe and disconnect the client. Overflow the call notification channel while RPCs still succeed. Verify setup aborts or both devices stop immediately, with no late starts or audio replay. Delay remote cleanup, lose the terminal event and check the mic indicator, End call and watchdog.
    - **Completion.** Reorder EOF, transfer results and duplicate call results. Verify immediate mic release and an unclipped final reply on normal completion. Press End call during drain and verify immediate silence. Check one final state and an unknown outcome when the end acknowledgement is missing.
    - **Paired host.** Start a second call from the first call's chat. Verify distinct side-chat UUIDs and separate histories in Recent chats and on the phone with zero desktop text sends. If fresh chat creation fails, verify no fallback to an existing chat. Interleave phone turns in Main and in the active side chat. Verify both speakers' saved rows, independent phone rows, no duplicate captions in history and no unrelated audio. Repeat with missing response IDs, an interrupted feed and delayed history. Fail closed on an unverified binding.
    - **Graphical login.** Verify explicit start, device selection, a visible mic state and immediate stop from the bar with the popout closed. Switch views and test a second Start, lock, device removal, QML loss, catalog reconnect, remote end and timeouts. Verify local silence, microphone release and no automatic restart. Compare headset and speakers. Under steady load and injected jitter, measure capture through actual SDK send, end-of-speech to first playback, queue growth, echo, clipped speech and time to silence after End call.
13. **Notification replies.** Pin Actions and restart. Verify setup sent nothing and the UUID persists. While viewing Main or an Inbox, click a notification and verify one labeled reply with the request ID in Actions. Try to supply a different destination in the notification. Confirm it cannot redirect a reply. Click while Actions is busy and verify no send. Retry explicitly before expiry. Dismiss, expire, revoke and double-click actions across both surfaces. Remove or replace the pin, then restore the same UUID. Old buttons must stay invalid. A new request must work. With a missing or invalid pin, verify a reply request returns “Actions unavailable” without posting. Check that plain notifications and local navigation still work.

## Source references

Paths below are relative to the root of each upstream repository.

### Broker and provider contracts

In `amused` at `c98595a17b483e30e31b22617056d690721319df`, see `DESIGN.md` for the wire protocol and paired-host evidence, and `PROVIDER_DEV.md` for provider retries.

| Area | Files under `src/amused/` |
| --- | --- |
| Chat, history and realtime calls | `chat.py`, `extras.py` |
| Transfer limits, framing and file descriptors | `transfers.py`, `wire.py` |
| Grants, registration and provider dispatch | `broker.py`, `host.py`, `operator_api.py`, `providers.py` |

### Rust client contracts

In `amused-sdk-rs` at `e3916d8830cf9e80753558ecd14c38116d4c5975`, see these modules.

| Area | Files under `src/` |
| --- | --- |
| Connections, subscriptions and reply tracking | `client.rs`, `chat.rs`, `turn.rs` |
| Typed transfers, cancellation and file handling | `rpc.rs`, `transfer.rs`, `file_transfer.rs`, `image_upload.rs` |

### Acceptance fixtures

The same `amused` revision includes `tests/interop/test_p5_chat.py` for chat delivery, `tests/interop/test_p6_files.py` for media transfers and `tests/test_extras.py` for broker voice calls.
