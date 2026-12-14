# Stream state: input, viewers, stalls and tiers

All times are `now_ms` values supplied by the caller.

## Queue input

`VpInputLane(soft_cap, hard_cap)` holds the messages waiting for one phone and coalesces pointer moves. The app's caps are `VP_LANE_SOFT_CAP` and `VP_LANE_HARD_CAP`.

```tigr
from vp_lane import VpInputLane, VP_LANE_SOFT_CAP, VP_LANE_HARD_CAP, VP_LANE_INPUT
from vp_control import vp_ctl_touch, VP_ACTION_MOVE

def main() -> None:
    lane = VpInputLane(VP_LANE_SOFT_CAP, VP_LANE_HARD_CAP)
    first: list[int] = []
    vp_ctl_touch(first, VP_ACTION_MOVE, -2, 10, 10, 100, 200, 65535, 0, 0)
    second: list[int] = []
    vp_ctl_touch(second, VP_ACTION_MOVE, -2, 20, 20, 100, 200, 65535, 0, 0)
    lane.push_input(first, 0, len(first))
    lane.push_input(second, 0, len(second))
    print(str(lane.length()) + " " + str(lane.replaced))    # 1 1
    out: list[int] = []
    print(lane.pop(out) == VP_LANE_INPUT)    # True

main()
```

## Fan out to viewers

`VpUnitRing(cap)` owns the newest units (the app uses `VP_RING_CAP`). Each viewer keeps a cursor from `subscribe()` and a `VpConsumer(need_key)` that says what to decode.

```tigr
from vp_ring import VpUnitRing, VpConsumer, VP_RING_CAP, VP_CON_DECODE

def main() -> None:
    ring = VpUnitRing(VP_RING_CAP)
    cursor = ring.subscribe()
    viewer = VpConsumer(True)
    au: list[int] = [1, 2, 3]
    ring.publish(True, 0, 1, au, 0, len(au))
    seq = ring.recv(cursor)
    decision = viewer.on_unit(ring.key_of(seq), ring.pts_of(seq), ring.gen_of(seq))
    print(decision == VP_CON_DECODE)    # True

main()
```

## Detect stalls and restart

Call `VpWatchdog().tick` every 2 s for a main stream and `VpSupervisor(large).on_run_end` after each run ends.

```tigr
from vp_watchdog import VpWatchdog, VpSupervisor, VP_WD_GLOBAL_RESTART_GAP_MS, VP_WD_RESTART_BACKOFF_MS, VP_WD_REQUEST_SYNC_FRAME
from vp_keyframe import VpMinGap, VpSyncRequester

def main() -> None:
    watchdog = VpWatchdog()
    requester = VpSyncRequester()
    global_gate = VpMinGap(VP_WD_GLOBAL_RESTART_GAP_MS)
    budget = VpMinGap(VP_WD_RESTART_BACKOFF_MS)
    watchdog.tick(0, 5, requester, global_gate, budget)
    watchdog.tick(2000, 5, requester, global_gate, budget)
    action = watchdog.tick(14000, 5, requester, global_gate, budget)
    print(action == VP_WD_REQUEST_SYNC_FRAME)    # True
    supervisor = VpSupervisor(False)
    print(supervisor.on_run_end(True, False, 0))    # 1000

main()
```

## Choose quality tiers

`VpTierRequests()` merges what the viewers ask for. `VpDualDevice(cap_dual)` applies it to one phone and logs what to send. `VpStreamTier(max_size, bit_rate, max_fps)` decides how a change reaches a running stream, and `VpLargeView(now_ms)` picks the stream a large view shows.

```tigr
from vp_tiers import VpTierRequests, VpDualDevice, VpTiers, VpStreamTier, VP_SENT_SET_TIER, VP_TIER_ACT_BITRATE

def main() -> None:
    requests = VpTierRequests()
    wanted = VpTiers()
    wanted.focus_size = 1600
    requests.request("viewer-1", wanted, 0)
    phone = VpDualDevice(False)
    phone.large_viewers = 1
    phone.set_tiers(requests.merged(), 0)
    print(phone.sent(VP_SENT_SET_TIER) > 0)    # True
    stream = VpStreamTier(264, 50000, 5)
    print(stream.set(0, 80000, 0, True, 10) == VP_TIER_ACT_BITRATE)    # True

main()
```

`VpTierRequests.merged` implements the app's rule for a phone that is not rented: every request counts. The app's rented-phone, admin and customer distinctions and per-customer ceilings are not included.

## API

### `vp_lane`

Queue control messages, coalesce pointer moves and choose when to send or retry a write.

- `VpMsgList` — A list of byte messages. Message `i` is m_bytes[m_off[i] .. m_off[i] + m_len[i]).
- `VpMsgList.count() -> int` — Number of messages.
- `VpMsgList.add(msg: list[int], start: int, end: int) -> None` — Append a copy of msg[start..end).
- `VpMsgList.copy(i: int, out: list[int]) -> None` — Append message `i` to `out`.
- `VpMsgList.is_move(i: int) -> bool` — True when message `i` is a touch MOVE.
- `VpMsgList.has_pointer(i: int) -> bool` — True when message `i` is a MOVE long enough to carry a pointer id.
- `VpMsgList.pointer(i: int) -> int` — Pointer id of MOVE `i` (call only when `has_pointer(i)`).
- `VpInputLane` — Queue of control messages (and pings) waiting to go to one phone. Rules, in the order the app applies them when an input arrives: 1. A MOVE with a pointer id removes every queued MOVE of the same pointer (wherever it sits in the queue), then is itself dropped when `soft_cap` or more entries are still queued. 2. While `hard_cap` or more entries are queued, the oldest queued MOVE is removed. When no MOVE is left nothing is removed: presses, releases, keys, text and pings are never evicted, so the queue may grow past `hard_cap`. 3. The input is appended. A ping applies rule 2 and is appended. Note on rule 1: at the soft cap the newest MOVE is dropped after the older MOVE of that pointer was already removed, so that pointer has no queued position at all until its next event. This is the app's behaviour and is kept. Counters: `replaced` (older MOVEs removed by rule 1), `dropped` (MOVEs refused by rule 1), `evicted` (MOVEs removed by rule 2).
- `VpInputLane.length() -> int` — Entries waiting (inputs and pings).
- `VpInputLane.moves_waiting() -> int` — Queued MOVEs that carry a pointer id.
- `VpInputLane.make_room() -> None` — Internal: rule 2 (hard cap).
- `VpInputLane.append_entry(kind: int, is_mv: bool, ptr: int, msg: list[int], start: int, end: int, ident: int) -> None` — Internal: append one entry (copies the bytes).
- `VpInputLane.push_input(msg: list[int], start: int, end: int) -> bool` — Queue the control message msg[start..end). False when it was a MOVE refused at the soft cap.
- `VpInputLane.push_ping() -> int` — Queue a ping behind everything already queued; returns its id. The ping comes out of `pop` when every earlier input has been handed on.
- `VpInputLane.compact() -> None` — Internal: drop the storage of entries that left the queue.
- `VpInputLane.pop(out: list[int]) -> int` — Take the oldest entry. Returns VP_LANE_EMPTY, VP_LANE_INPUT (its bytes are appended to `out`) or VP_LANE_PING (its id is in `popped_id`).
- `vp_writer_take(q: VpMsgList, first: int, out: VpMsgList) -> int` — What the control-socket writer sends for the queued command q[first], appended to `out`; returns how many commands of `q` were consumed (0 when `first` is past the end). A command that is not a MOVE is sent as it is. A MOVE swallows the MOVEs queued directly behind it: for each pointer only the newest position is kept, in the place where that pointer first appeared; a MOVE too short to carry a pointer id is kept as it is. The first command that is not a MOVE ends the batch and stays queued, so a press or release is never sent ahead of an earlier position.
- `vp_stream_admit(queued: int, is_move: bool) -> int` — Admission to the bounded command channel in front of the writer (`queued` commands are in it, capacity 256): room -> VP_ADMIT_QUEUE; full and the command is a MOVE -> VP_ADMIT_DROP (a newer position follows); full and anything else -> VP_ADMIT_WAIT (the sender waits; a lost release would leave a finger or key held down on the phone).
- `vp_write_retry_delay(attempt: int, timed_out: bool) -> int` — After control write number `attempt` (0, 1, 2) failed: the pause in ms before trying again, or -1 when the stream must be rebuilt. Each write gets 2 s. A write that timed out may have left half a message on the socket, so it is never retried. A write that failed outright is retried after 40 ms, then 80 ms; the third failure is final.

Constants:

| Name | Value |
| --- | --- |
| `VP_LANE_SOFT_CAP` | `256` |
| `VP_LANE_HARD_CAP` | `2048` |
| `VP_STREAM_CHANNEL_CAP` | `256` |
| `VP_LANE_EMPTY` | `-1` |
| `VP_LANE_INPUT` | `0` |
| `VP_LANE_PING` | `1` |
| `VP_ADMIT_QUEUE` | `0` |
| `VP_ADMIT_DROP` | `1` |
| `VP_ADMIT_WAIT` | `2` |
| `VP_WRITE_DEADLINE_MS` | `2000` |
| `VP_WRITE_ATTEMPTS` | `3` |

### `vp_ring`

Keep recent stream units in a bounded buffer with independent consumer cursors.

- `VpRingCursor` — A viewer's position in a ring: the sequence number it reads next. `missed` is the count reported by the last VP_RECV_LAGGED; `lagged_total` adds them up.
- `VpUnitRing` — The newest `cap` access units, by sequence number (first unit is 0). `publish` copies the unit in. Read with a cursor: `recv(cursor)` returns the sequence number of the unit to handle (then use `key_of`, `pts_of`, `gen_of`, `size_of`, `copy`), VP_RECV_EMPTY when the viewer is up to date, or VP_RECV_LAGGED when units were overwritten before the viewer read them (`cursor.missed` says how many; the cursor then points at the oldest unit still held).
- `VpUnitRing.publish(key: bool, pts: int, gen: int, data: list[int], start: int, end: int) -> int` — Add one unit; returns its sequence number.
- `VpUnitRing.oldest_seq() -> int` — Sequence number of the oldest unit still held.
- `VpUnitRing.held() -> int` — Units currently held.
- `VpUnitRing.subscribe() -> VpRingCursor` — A cursor for a viewer that joins now: it sees only later units.
- `VpUnitRing.recv(cur: VpRingCursor) -> int` — Next thing for the viewer at `cur` (see the class comment).
- `VpUnitRing.backlog(cur: VpRingCursor) -> int` — Units the viewer at `cur` has not read yet (including overwritten ones).
- `VpUnitRing.key_of(seq: int) -> bool` — Key flag of held unit `seq`.
- `VpUnitRing.pts_of(seq: int) -> int` — Time stamp of held unit `seq`.
- `VpUnitRing.gen_of(seq: int) -> int` — Generation of held unit `seq`.
- `VpUnitRing.size_of(seq: int) -> int` — Byte length of held unit `seq`.
- `VpUnitRing.copy(seq: int, out: list[int]) -> None` — Append the bytes of held unit `seq` to `out`.
- `VpConsumer` — Decode policy of one viewer (app/native/src/video.rs:304-424). Feed it what the ring cursor returns: on_lagged() units were missed: wait for a keyframe; returns True = request a keyframe from the phone on_unit(key, pts, gen) VP_CON_DECODE or VP_CON_SKIP; after it, `new_decoder` says whether the decoder has to be rebuilt before decoding (session changed) on_gop_replay(...) the viewer replayed the GOP cache: live units up to the replayed tail are skipped on_resync_failed() no usable GOP: wait for a keyframe; True = request one `need_key` starts True for a viewer that was not being shown when it was created.
- `VpConsumer.on_lagged() -> bool` — The cursor reported VP_RECV_LAGGED. Until the next keyframe the units are dropped without being looked at (the app does not even compare their generation).
- `VpConsumer.on_gop_replay(tail_gen: int, tail_pts: int) -> None` — The GOP cache was decoded from its keyframe to its tail.
- `VpConsumer.on_resync_failed() -> bool` — The GOP cache was empty, did not start with a keyframe or was too long to replay.
- `VpConsumer.on_decoder_freed() -> None` — The viewer dropped its decoder while it was not shown; the next decoder starts at a keyframe.
- `VpConsumer.on_unit(key: bool, pts: int, gen: int) -> int` — Decide what to do with a live unit.

Constants:

| Name | Value |
| --- | --- |
| `VP_RING_CAP` | `64` |
| `VP_RECV_EMPTY` | `-1` |
| `VP_RECV_LAGGED` | `-2` |
| `VP_RECV_WAIT_MS` | `250` |
| `VP_DORMANT_FREE_MS` | `5000` |
| `VP_UNWATCH_AFTER_MS` | `10000` |
| `VP_CON_SKIP` | `0` |
| `VP_CON_DECODE` | `1` |

### `vp_watchdog`

Detect stalled streams and compute keyframe, reset, restart and retry decisions using a caller-supplied clock.

- `VpWatchdog` — Progress watchdog of a main stream. Call `tick` every 2 s with the receiver's media-packet count. Times are `now_ms` values; -1 in a field means "not set". `tick` needs three collaborators owned by the caller: requester the stream's VpSyncRequester (first-frame nudges go through its rate limit and its sync/reset choice) global one VpMinGap(VP_WD_GLOBAL_RESTART_GAP_MS) shared by every stream of the program budget one VpMinGap(VP_WD_RESTART_BACKOFF_MS) per phone No first frame yet: * 30 s without one -> restart, if the global gate and then the phone's budget allow it (the global gate is consumed even when the phone's budget then refuses, as in the app); * otherwise, from 8 s on, a keyframe request every 5 s. Frames arrived since the last tick: everything is reset. Frames stopped (same count as at the last tick), in this order: * 12 s frozen -> if the phone's budget allows a recovery cycle, send REQUEST_SYNC_FRAME; if not, do nothing until frames move again; * 4 s after that request, still frozen -> RESET_VIDEO; * 5 s after the reset, still frozen -> restart when the global gate allows (asked again at every tick until it does).
- `VpWatchdog.clear_marks() -> None` — Internal: forget the frozen-stream escalation.
- `VpWatchdog.tick(now_ms: int, frames: int, requester: VpSyncRequester, global_gate: VpMinGap, budget: VpMinGap) -> int` — One look at the stream; returns a VP_WD_* value.
- `vp_ascii_lower(s: str) -> str` — `s` with A-Z turned into a-z.
- `vp_text_contains(hay: str, needle: str) -> bool` — True when `needle` occurs in `hay`.
- `vp_is_load_error(text: str) -> bool` — True when the error text of a failed run points at a congested adb server rather than at a broken phone-side server (local.rs:1721-1724). Such runs are retried far longer before giving up.
- `VpSupervisor` — Restart policy between runs of one stream. After each run call `on_run_end`; it returns how long to wait before the next run and sets `gave_up`: * a run that produced frames resets both failure counters; the next run starts after 1 s; * a run without frames counts as a "load" failure when its error text says the adb server was congested, otherwise as a "no frame" failure; * the pause is 1, 2, 4, 8, 15, 15... s by the larger counter, plus `jitter` modulo 700 ms (pass any random number: it keeps many phones from retrying in step); * a main stream gives up after 8 no-frame runs or 20 load runs: the counters are reset, the wait is 60 s (or until the user asks to retry), and after it the stream ends so that the phone is set up again from the start. The large view's stream never gives up.
- `VpSupervisor.on_run_end(got_frames: bool, load_error: bool, jitter: int) -> int` — Record how a run ended; returns the wait in ms before the next.

Constants:

| Name | Value |
| --- | --- |
| `VP_WD_TICK_MS` | `2000` |
| `VP_WD_IDR_AFTER_MS` | `12000` |
| `VP_WD_RESET_AFTER_MS` | `4000` |
| `VP_WD_RESTART_AFTER_MS` | `5000` |
| `VP_FIRST_FRAME_NUDGE_AFTER_MS` | `8000` |
| `VP_FIRST_FRAME_NUDGE_EVERY_MS` | `5000` |
| `VP_FIRST_FRAME_GIVEUP_MS` | `30000` |
| `VP_WD_RESTART_BACKOFF_MS` | `120000` |
| `VP_WD_GLOBAL_RESTART_GAP_MS` | `3000` |
| `VP_WD_NONE` | `0` |
| `VP_WD_RESET_VIDEO` | `17` |
| `VP_WD_REQUEST_SYNC_FRAME` | `101` |
| `VP_WD_RESTART_NO_FIRST_FRAME` | `-1` |
| `VP_WD_RESTART_FROZEN` | `-2` |
| `VP_GIVE_UP_AFTER` | `8` |
| `VP_GIVE_UP_LOAD_AFTER` | `20` |
| `VP_GIVE_UP_WAIT_MS` | `60000` |

### `vp_tiers`

Choose and track stream quality tiers according to view state and input activity.

- `VpTierCfg` — One tier: longest side (pixels), bit rate (bits/s), frames per second.
- `VpTiers` — The tiers of one phone. A new object holds the app's defaults: thumbnail 264 px / 50 kbit/s / 5 fps, focus 1280 px / 4 Mbit/s / 30 fps, fit off. "fit" (high performance) means the sizes are the real sizes of the pictures on screen and the large view may get its own encoder.
- `vp_clamp_int(v: int, lo: int, hi: int) -> int` — `v` limited to lo..hi.
- `vp_tiers_make(thumb_size: int, thumb_rate: int, thumb_fps: int, focus_size: int, focus_rate: int, focus_fps: int, fit: bool) -> VpTiers` — A VpTiers with the given values (not clamped).
- `vp_tiers_clamp(t: VpTiers) -> VpTiers` — A viewer's request brought inside the limits (devices.rs:1505-1510): size 96..1600 (thumbnail) or 96..2560 (focus), bit rate 10 000..8 000 000 or ..16 000 000, fps 1..60.
- `vp_tiers_equal(a: VpTiers, b: VpTiers) -> bool` — True when all seven values are the same.
- `vp_tier_for(kind: int, t: VpTiers, sw_only: bool) -> VpTierCfg` — Encoder settings for a tier kind (devices.rs:910-929). A phone that only has a software encoder gets its focus tier capped at 600 px and 20 fps. The idle tier is the thumbnail size at no more than 30 kbit/s and 1 fps (the app has the idle tier switched off; it is kept for completeness).
- `vp_dual_tier(t: VpTiers, sw_only: bool) -> VpTierCfg` — Settings of the large view's own encoder: the focus tier under the ceilings 960 px / 24 fps / 2.5 Mbit/s (it runs next to the main encoder).
- `VpTierRequests` — The viewers' live tier requests and their merge (devices.rs:1500-1600). A viewer sends its wanted tiers when it opens, when they change and once a minute. A request not refreshed for 150 s is dropped. Merge (`merged`): * thumbnail: per-field maximum over all requests; * focus and fit: taken from the request whose focus settings changed last (one encoder per phone, so the viewer who touched its large-view settings last decides); * when fit is on: if another fit request asks for a larger focus size, that size is used, and bit rate and fps become at least what that request asked for (the shared picture must be big enough for the biggest view); * no request at all: the defaults. Requests are kept in arrival order and ties are resolved in that order; the app keeps them in a hash map, where ties fall arbitrarily.
- `VpTierRequests.count() -> int` — Number of live requests.
- `VpTierRequests.find(viewer: str) -> int` — Index of `viewer`'s request, or -1.
- `VpTierRequests.request(viewer: str, wanted: VpTiers, now_ms: int) -> None` — Record (or refresh) a viewer's request; it is clamped first. The time of its last focus change is kept when focus and fit are the same as before.
- `VpTierRequests.keep_only(keep: list[bool]) -> None` — Internal: rebuild the lists with the entries marked True.
- `VpTierRequests.drop(viewer: str) -> bool` — Remove a viewer's request at once; False when it had none.
- `VpTierRequests.expire(now_ms: int) -> int` — Drop requests not refreshed for 150 s; returns how many.
- `VpTierRequests.merged() -> VpTiers` — The tiers the phone should use now.
- `VpStreamTier` — The tier a running stream was last told, and what a new tier needs. `set` merges the new values (a field of 0 means "keep") and returns: VP_TIER_ACT_NONE nothing changed: the encoder is left alone VP_TIER_ACT_BITRATE only the bit rate changed and the change is "soft": send SET_BITRATE (102), no restart VP_TIER_ACT_DEFER no frame has arrived yet: some encoders crash on a settings change before their first frame, and the server would ignore the size anyway. Call `first_frame_due(frames)` every 50 ms; when it returns True send the settings (100). VP_TIER_ACT_SETTINGS send CHANGE_VIDEO_SETTINGS (100) now The message bodies are built by vp_control.tg from `max_size`, `bit_rate`, `max_fps`.
- `VpStreamTier.merge(max_size: int, bit_rate: int, max_fps: int, soft_bitrate: bool) -> bool` — Take the fields that are above 0 and the soft flag; True when a value changed. This alone is what happens to a tier that arrives while the stream is between two runs.
- `VpStreamTier.set(max_size: int, bit_rate: int, max_fps: int, soft_bitrate: bool, frames: int) -> int` — A new tier for the running stream; `frames` is the receiver's media-packet count.
- `VpStreamTier.first_frame_due(frames: int) -> bool` — True once when a deferred settings change can be sent.
- `VpDualDevice` — Tier selection of one phone and the life of the large view's own encoder. Inputs are fields the caller sets and then calls `apply_tier(now_ms)`: `large_viewers` (open large views), `dual_allowed`, `cap_dual` (the phone side can run a second encoder), `sw_only`, `keep_until_ms` (keep the second encoder warm until then after the last large view closed), and the tiers through `set_tiers`. What must be sent to the phone side is appended to a log: entry `i` is `sent_code[i]` (VP_SENT_*) with `sent_size[i]`, `sent_rate[i]`, `sent_fps[i]` for SET_TIER and LARGE_ON. Rules: * the second encoder is wanted while a large view is open (or kept warm), fit is on, it is allowed, the phone can, and it has not been given up for this connection; * wanted and off -> STARTING: LARGE_ON is sent and large-stream units are dropped until its first keyframe (`publish_large`), which makes it ON; * not wanted and starting/on -> OFF: LARGE_OFF; * `check_dual_start`: still STARTING after 6 s -> given up (NO) for this connection: LARGE_OFF, and the main stream takes the focus tier; * the main stream's tier is focus while a large view is open and the second encoder is neither starting nor on; otherwise thumbnail. A change of kind sends SET_TIER.
- `VpDualDevice.tiers() -> VpTiers` — The phone's current tiers.
- `VpDualDevice.reset_tiers(fit: bool) -> None` — The default tiers with the given fit flag, recorded without sending anything (the state of a phone that has just been welcomed with these values).
- `VpDualDevice.log(code: int, size: int, rate: int, fps: int) -> None` — Internal: append to the sent log.
- `VpDualDevice.clear_sent() -> None` — Forget the sent log.
- `VpDualDevice.sent(code: int) -> int` — How many log entries have this code.
- `VpDualDevice.dual_active() -> bool` — The large view's own encoder is starting or running.
- `VpDualDevice.send_large(on: bool) -> None` — Internal: log LARGE_ON with its tier, or LARGE_OFF.
- `VpDualDevice.send_tier(kind: int) -> None` — Internal: log SET_TIER with the values of `kind`.
- `VpDualDevice.update_dual(now_ms: int) -> None` — Internal: start or stop the second encoder.
- `VpDualDevice.wanted() -> int` — The tier kind the main stream should have now.
- `VpDualDevice.apply_tier(now_ms: int) -> None` — Re-evaluate after any input changed.
- `VpDualDevice.check_dual_start(now_ms: int) -> None` — Call every few seconds: a second encoder that brought no keyframe within 6 s is given up for this connection.
- `VpDualDevice.publish_large(key: bool) -> bool` — A unit of the second encoder arrived; True when it is to be forwarded to the large views. Its first keyframe turns STARTING into ON; units before it are dropped.
- `VpDualDevice.set_tiers(t: VpTiers, now_ms: int) -> None` — New tiers for this phone (from VpTierRequests.merged): the second encoder follows its tier at once, the main stream is told when the values of its current kind changed, then the kind is re-evaluated.
- `VpLargeView` — Which stream a large view shows when the phone may run a second encoder for it (devices.rs:1241-1336). Give it every unit of both streams as it arrives: main_unit(now_ms, recently_input, dual_active) VP_LV_DELIVER show it VP_LV_SKIP drop it (the view is on, or waits for, the large stream) VP_LV_GAP the large stream went quiet: the view is back on the main stream. Request a main-stream keyframe, tell the decoder there is a gap (wait for a keyframe), then treat this same unit as delivered. large_unit(key, now_ms) VP_LV_DELIVER show it VP_LV_SKIP_WANT_KEY not on the large stream yet and this is not a keyframe: drop it and request a keyframe from the second encoder `dual_active` is VpDualDevice.dual_active() at that moment; `recently_input` is True when the user touched the phone within the last 1.2 s (the fall-back window is then 200 ms instead of 800 ms).
- `VpLargeView.waiting(dual_active: bool) -> bool` — Main units are withheld: the second encoder is starting or running and the view has not switched to it (nor fallen back).
- `VpLargeView.idr_target_large(dual_active: bool) -> bool` — A keyframe request from this view goes to the second encoder.
- `VpLargeView.main_unit(now_ms: int, recently_input: bool, dual_active: bool) -> int` — A unit of the main stream arrived.
- `VpLargeView.main_lagged(dual_active: bool) -> bool` — The main ring reported a lag; True when the view has to treat it as a gap (it is ignored while the view is not showing main units).
- `VpLargeView.large_unit(key: bool, now_ms: int) -> int` — A unit of the second encoder arrived (already passed VpDualDevice.publish_large).
- `VpLargeView.large_lagged() -> bool` — The large ring reported a lag; True when it is a gap for the view.
- `vp_recently_input(last_input_ms: int, now_ms: int) -> bool` — True when the last input (at `last_input_ms`, negative = never) is younger than 1.2 s.

Constants:

| Name | Value |
| --- | --- |
| `VP_TIER_THUMB` | `0` |
| `VP_TIER_FOCUS` | `1` |
| `VP_TIER_IDLE` | `2` |
| `VP_TIER_MIN_SIZE` | `96` |
| `VP_TIER_THUMB_MAX_SIZE` | `1600` |
| `VP_TIER_FOCUS_MAX_SIZE` | `2560` |
| `VP_TIER_MIN_RATE` | `10000` |
| `VP_TIER_THUMB_MAX_RATE` | `8000000` |
| `VP_TIER_FOCUS_MAX_RATE` | `16000000` |
| `VP_TIER_MAX_FPS` | `60` |
| `VP_TIER_REQUEST_TTL_MS` | `150000` |
| `VP_TIER_IDLE_RATE` | `30000` |
| `VP_SW_ONLY_MAX_SIZE` | `600` |
| `VP_SW_ONLY_MAX_FPS` | `20` |
| `VP_DUAL_MAX_SIZE` | `960` |
| `VP_DUAL_MAX_FPS` | `24` |
| `VP_DUAL_MAX_BITRATE` | `2500000` |
| `VP_DUAL_START_WAIT_MS` | `6000` |
| `VP_DUAL_OFF` | `0` |
| `VP_DUAL_STARTING` | `1` |
| `VP_DUAL_ON` | `2` |
| `VP_DUAL_NO` | `3` |
| `VP_LARGE_IDLE_MS` | `800` |
| `VP_LARGE_IDLE_BUSY_MS` | `200` |
| `VP_INTERACT_WINDOW_MS` | `1200` |
| `VP_SENT_SET_TIER` | `1` |
| `VP_SENT_LARGE_ON` | `2` |
| `VP_SENT_LARGE_OFF` | `3` |
| `VP_SENT_REQUEST_IDR` | `4` |
| `VP_TIER_ACT_NONE` | `0` |
| `VP_TIER_ACT_DEFER` | `1` |
| `VP_TIER_ACT_SETTINGS` | `100` |
| `VP_TIER_ACT_BITRATE` | `102` |
| `VP_LV_SKIP` | `0` |
| `VP_LV_DELIVER` | `1` |
| `VP_LV_GAP` | `2` |
| `VP_LV_SKIP_WANT_KEY` | `3` |
