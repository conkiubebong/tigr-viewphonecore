# Protocol: control, device replies and launch

A byte buffer is a `list[int]` with values 0 to 255. Integers on the wire are big-endian. Readers take explicit `start` and `end` indexes (`end` exclusive) and writers append.

## Send control messages

The `vp_ctl_*` encoders append one message to a buffer (`vp_ctl_press` appends two). `vp_ctl_parse` reads it back the way the phone does.

```tigr
from vp_control import vp_ctl_touch_norm, vp_ctl_text_or_clipboard, vp_ctl_parse, VP_ACTION_DOWN, VP_POINTER_GENERIC_FINGER

def main() -> None:
    out: list[int] = []
    ok = vp_ctl_touch_norm(out, VP_ACTION_DOWN, VP_POINTER_GENERIC_FINGER, 0.5, 0.5, 1080, 2340)
    m = vp_ctl_parse(out, 0, len(out))
    print(str(ok) + " " + str(m.total_len) + " " + str(m.x) + " " + str(m.y))    # True 32 540 1170
    text: list[int] = []
    print(vp_ctl_text_or_clipboard(text, "hello"))    # 1 (injected as text)

main()
```

## Read device replies

Create one `VpDeviceMsgParser()` per control socket and feed it chunks as they arrive.

```tigr
from vp_devmsg import VpDeviceMsgParser, vp_dev_put_clipboard, VP_DEV_CLIPBOARD

def main() -> None:
    wire: list[int] = []
    vp_dev_put_clipboard(wire, "copied")
    parser = VpDeviceMsgParser()
    parser.feed(wire, 0, 4)
    parser.feed(wire, 4, len(wire))
    if parser.count() == 1 and parser.msg_type[0] == VP_DEV_CLIPBOARD:
        print(parser.text(0))    # copied
    parser.clear_messages()

main()
```

## Build the launch command

`vp_launch` returns text only. Pass the server version yourself. `masked` selects where the fixed words come from: `False` uses plain literals, `True` recovers them from a position mask; both give the same text, and the mask is not encryption. `VpConnectRetry(deadline_ms)` paces the attempts to open the socket.

```tigr
from vp_launch import vp_launch_args, vp_launch_command, vp_socket_name, vp_scid_from_random, VpConnectRetry, vp_connect_deadline, VP_LAUNCH_MAIN

def main() -> None:
    scid = vp_scid_from_random(305419896)
    args = vp_launch_args(VP_LAUNCH_MAIN, "ABC123", 1280, 4000000, 30, "", False)
    print(vp_launch_command("/data/local/tmp/server.jar", args, "1.0", scid, "0000abcd", False))
    print(vp_socket_name(scid))    # scrcpy_12345678
    retry = VpConnectRetry(vp_connect_deadline(0))
    print(retry.on_failure(100))    # 150

main()
```

## API

### `vp_control`

Append input, clipboard, display and video-control messages to a byte buffer. `VpCtlMsg` represents a parsed message.

- `vp_ctl_keycode(out: list[int], action: int, keycode: int, repeat: int, meta_state: int) -> None` — Type 0, 14 bytes: u8 action | i32 keycode | i32 repeat | i32 meta.
- `vp_ctl_press(out: list[int], keycode: int) -> None` — Key down followed by key up (two type-0 messages, repeat 0, meta 0).
- `vp_ctl_text(out: list[int], text: str) -> None` — Type 1, 5+n bytes: u32 byte length | UTF-8. No policy is applied here; see `vp_ctl_text_or_clipboard` for what the app sends.
- `vp_ctl_touch(out: list[int], action: int, pointer_id: int, x: int, y: int, frame_w: int, frame_h: int, pressure: int, action_button: int, buttons: int) -> None` — Type 2, 32 bytes: u8 action | i64 pointer id | i32 x | i32 y | u16 frame width | u16 frame height | u16 pressure | i32 action button | i32 buttons. `pressure` is the raw u16 fixed-point value (0xffff = 1.0).
- `vp_clamp01(v: float) -> float` — Clamp to [0, 1].
- `vp_ctl_touch_norm(out: list[int], action: int, pointer_id: int, xn: float, yn: float, session_w: int, session_h: int) -> bool` — The app's touch rule (control.rs:61-76): normalized frame coordinates are clamped to [0, 1], multiplied by the current video session size and truncated; the same size goes into the message; pressure is 0 on UP and 0xffff otherwise; action button and buttons are 0. Returns False and writes nothing while there is no video session (size 0).
- `vp_i16_fixed_point(v: float) -> int` — A value in [-1, 1] as signed 16-bit fixed point: v * 2^15, with +1 mapped to 0x7fff (the phone decodes 0x7fff as exactly 1).
- `vp_ctl_scroll(out: list[int], x: int, y: int, frame_w: int, frame_h: int, hscroll: float, vscroll: float, buttons: int) -> None` — Type 3, 21 bytes: i32 x | i32 y | u16 w | u16 h | i16 hscroll | i16 vscroll | i32 buttons. `hscroll` / `vscroll` are in [-16, 16]; the phone multiplies the decoded fixed-point value by 16 (ControlMessageReader.java:126-133). The app itself never sends this message (it synthesizes wheel gestures from touches).
- `vp_ctl_back_or_screen_on(out: list[int], action: int) -> None` — Type 4, 2 bytes: u8 action.
- `vp_ctl_expand_notifications(out: list[int]) -> None` — Type 5, 1 byte.
- `vp_ctl_expand_settings(out: list[int]) -> None` — Type 6, 1 byte.
- `vp_ctl_collapse_panels(out: list[int]) -> None` — Type 7, 1 byte.
- `vp_ctl_panel(out: list[int], which: int) -> None` — The app's panel selector (control.rs:138): 1 -> expand settings, 2 -> collapse, anything else -> expand notifications.
- `vp_ctl_get_clipboard(out: list[int], copy_key: int) -> None` — Type 8, 2 bytes: u8 copy key (0 none, 1 copy, 2 cut).
- `vp_ctl_set_clipboard(out: list[int], sequence: int, paste: bool, text: str) -> None` — Type 9, 14+n bytes: i64 sequence | u8 paste | u32 byte length | UTF-8. Sequence 0 means "no acknowledgement wanted".
- `vp_ctl_clipboard_fits(text: str) -> bool` — True when `text` fits the phone reader's clipboard limit.
- `vp_ctl_text_or_clipboard(out: list[int], text: str) -> int` — The app's text rule (control.rs:121-124): ASCII text of at most 300 bytes is injected (type 1); anything else is put on the clipboard with the paste flag (type 9, sequence 0). Returns the message type written.
- `vp_ctl_set_display_power(out: list[int], on: bool) -> None` — Type 10, 2 bytes: u8 on.
- `vp_ctl_reset_video(out: list[int]) -> None` — Type 17, 1 byte: full encoder restart.
- `vp_ctl_change_video_settings(out: list[int], max_size: int, bit_rate: int, max_fps: int) -> None` — Type 100, 9 bytes: u16 max size | u32 bit rate | u16 max fps. Size and fps saturate at 65535 as in the app (local.rs:2082-2084).
- `vp_ctl_request_sync_frame(out: list[int]) -> None` — Type 101, 1 byte: keyframe from the running encoder.
- `vp_ctl_set_bitrate(out: list[int], bit_rate: int) -> None` — Type 102, 5 bytes: u32 bit rate, applied to the running encoder.
- `vp_ctl_is_move(msg: list[int], start: int, end: int) -> bool` — A touch MOVE: type 2, action 2 (local.rs:1526-1528).
- `vp_ctl_has_move_pointer(msg: list[int], start: int, end: int) -> bool` — A touch MOVE long enough to carry its pointer id (devices.rs:255-257). Only such a message may be merged or dropped.
- `vp_ctl_pointer_at(msg: list[int], start: int) -> int` — The i64 pointer id of a touch message that starts at `start`.
- `vp_ctl_is_release(msg: list[int], start: int, end: int) -> bool` — A touch UP or key UP (devices.rs:261-263): never dropped.
- `vp_ctl_message_len(buf: list[int], start: int, end: int) -> int` — Length of the control message that starts at buf[start]. Returns 0 when buf[start..end) does not yet hold the whole message and -1 for a type the phone's reader rejects.
- `VpCtlMsg` — Fields of one parsed control message. Only the fields of the parsed type are meaningful; the rest keep their zero value. `text_start` / `text_len` index into the buffer that was parsed.
- `vp_ctl_parse(buf: list[int], start: int, end: int) -> VpCtlMsg` — Parse the message at buf[start], reading the fields in the order the phone's reader does. `total_len` is 0 for an incomplete message and -1 for an unknown type (then no other field is set). The UHID, start-app, torch, resize and scan-file messages are framed (their length is known) but their fields are not broken out: the app does not send them.

Constants:

| Name | Value |
| --- | --- |
| `VP_CTL_INJECT_KEYCODE` | `0` |
| `VP_CTL_INJECT_TEXT` | `1` |
| `VP_CTL_INJECT_TOUCH` | `2` |
| `VP_CTL_INJECT_SCROLL` | `3` |
| `VP_CTL_BACK_OR_SCREEN_ON` | `4` |
| `VP_CTL_EXPAND_NOTIFICATIONS` | `5` |
| `VP_CTL_EXPAND_SETTINGS` | `6` |
| `VP_CTL_COLLAPSE_PANELS` | `7` |
| `VP_CTL_GET_CLIPBOARD` | `8` |
| `VP_CTL_SET_CLIPBOARD` | `9` |
| `VP_CTL_SET_DISPLAY_POWER` | `10` |
| `VP_CTL_ROTATE_DEVICE` | `11` |
| `VP_CTL_UHID_CREATE` | `12` |
| `VP_CTL_UHID_INPUT` | `13` |
| `VP_CTL_UHID_DESTROY` | `14` |
| `VP_CTL_OPEN_HARD_KEYBOARD_SETTINGS` | `15` |
| `VP_CTL_START_APP` | `16` |
| `VP_CTL_RESET_VIDEO` | `17` |
| `VP_CTL_CAMERA_SET_TORCH` | `18` |
| `VP_CTL_CAMERA_ZOOM_IN` | `19` |
| `VP_CTL_CAMERA_ZOOM_OUT` | `20` |
| `VP_CTL_RESIZE_DISPLAY` | `21` |
| `VP_CTL_SCAN_FILE` | `22` |
| `VP_CTL_CHANGE_VIDEO_SETTINGS` | `100` |
| `VP_CTL_REQUEST_SYNC_FRAME` | `101` |
| `VP_CTL_SET_BITRATE` | `102` |
| `VP_ACTION_DOWN` | `0` |
| `VP_ACTION_UP` | `1` |
| `VP_ACTION_MOVE` | `2` |
| `VP_ACTION_CANCEL` | `3` |
| `VP_POINTER_GENERIC_FINGER` | `-2` |
| `VP_CTL_MESSAGE_MAX` | `262144` |
| `VP_CTL_INJECT_TEXT_MAX` | `300` |
| `VP_CTL_CLIPBOARD_TEXT_MAX` | `262130` |
| `VP_CTL_TOUCH_LEN` | `32` |
| `VP_CTL_KEYCODE_LEN` | `14` |
| `VP_CTL_SCROLL_LEN` | `21` |

### `vp_devmsg`

Decode messages coming from the device, including clipboard updates, acknowledgements, UHID output and control-lock state.

- `VpDeviceMsgParser` — Incremental parser of the phone's messages. Message `i` has `msg_type[i]` and: clipboard bytes at msg_bytes[msg_off[i] .. +msg_len[i]) (UTF-8); `text(i)` decodes them clipboard ack msg_value[i] = sequence (signed 64-bit) UHID output msg_value[i] = id, data bytes as for the clipboard control lock msg_value[i] = busy byte (1 = locked out)
- `VpDeviceMsgParser.count() -> int` — Number of messages waiting.
- `VpDeviceMsgParser.failed() -> bool` — True after an unknown type or an oversized clipboard.
- `VpDeviceMsgParser.clear_messages() -> None` — Forget the messages read so far.
- `VpDeviceMsgParser.text(i: int) -> str` — The bytes of message `i` decoded as UTF-8 (lossy).
- `VpDeviceMsgParser.expect(state: int, need: int) -> None` — Internal: start reading `need` bytes in `state`.
- `VpDeviceMsgParser.emit(t: int, value: int, with_bytes: bool) -> None` — Internal: append one message; `with_bytes` copies the accumulator.
- `VpDeviceMsgParser.step() -> None` — Internal: the bytes wanted in the current state are complete.
- `VpDeviceMsgParser.feed(chunk: list[int], start: int, end: int) -> int` — Consume chunk[start..end). Returns the number of messages added.
- `vp_dev_put_clipboard(out: list[int], text: str) -> None` — Append a clipboard message.
- `vp_dev_put_ack(out: list[int], sequence: int) -> None` — Append a clipboard acknowledgement.
- `vp_dev_put_uhid_output(out: list[int], uhid_id: int, data: list[int], start: int, end: int) -> None` — Append a UHID output message.
- `vp_dev_put_control_lock(out: list[int], busy: bool) -> None` — Append a control-lock message.
- `vp_control_locked(last_busy_ms: int, now_ms: int) -> bool` — True while the last busy report (at `last_busy_ms`, or a negative value for "never / released") is younger than the 3 s overlay time.

Constants:

| Name | Value |
| --- | --- |
| `VP_DEV_CLIPBOARD` | `0` |
| `VP_DEV_ACK_CLIPBOARD` | `1` |
| `VP_DEV_UHID_OUTPUT` | `2` |
| `VP_DEV_CONTROL_LOCK` | `100` |
| `VP_DEV_CLIPBOARD_MAX` | `8388608` |
| `VP_CONTROL_LOCK_TTL_MS` | `3000` |
| `VP_DST_TYPE` | `0` |
| `VP_DST_CLIP_LEN` | `1` |
| `VP_DST_CLIP_DATA` | `2` |
| `VP_DST_ACK` | `3` |
| `VP_DST_UHID_HEAD` | `4` |
| `VP_DST_UHID_DATA` | `5` |
| `VP_DST_LOCK` | `6` |
| `VP_DST_FAILED` | `7` |

### `vp_launch`

Build arguments, command strings and socket names for the phone-side server. This module returns text and does not open a connection.

- `vp_launch_text(which: int) -> str` — The fixed texts of the launch command, by id (VP_LT_*).
- `vp_str_has(s: str, ch: str) -> bool` — True when the one-character string `ch` occurs in `s`.
- `vp_is_space(ch: str) -> bool` — True for the ASCII white-space characters.
- `vp_first_token(s: str) -> str` — The first white-space separated word of `s` ("" when there is none).
- `vp_sh_quote(s: str) -> str` — Quote `s` for the phone's shell: wrap in single quotes; a single quote inside becomes '\\'' (adb.rs:1126-1128).
- `vp_iframe_interval(kind: int, serial: str) -> int` — Keyframe interval in seconds: 2 for the large view's own encoder, 3 for a phone reached over the network (its serial contains ':'), 10 for a USB phone's main stream (local.rs:1889-1899).
- `vp_launch_piece(which: int, masked: bool) -> str` — One fixed text: plain, or recovered from its hidden form (optional block at the end of this file). Both give the same string.
- `vp_codec_options(iframe_s: int, masked: bool) -> str` — The `video_codec_options` value: baseline profile (1), level 5.1 (32768 is the platform's constant for it; the level the stream itself declares is whatever the phone's encoder writes into its SPS and is usually lower), keyframe interval, repeat-previous-frame after 1 s, BT.709 limited range (standard 1, transfer 3, range 2) and constant bit rate (mode 2).
- `vp_launch_flags(kind: int, masked: bool) -> str` — The fixed flags for a main, main-with-audio or large-view server. The large view's server differs from the main one only in `clipboard_autosync=false` (the phone's clipboard must reach the PC once, not twice).
- `vp_launch_args(kind: int, serial: str, max_size: int, bit_rate: int, max_fps: int, encoder: str, masked: bool) -> str` — The argument string for one server. `encoder` is "" for the phone's default encoder; otherwise only its first word is used.
- `vp_scid_from_random(r: int) -> int` — A session id from 32 random bits: the low 31 bits (local.rs:1776).
- `vp_launch_command(classpath: str, args: str, version: str, scid: int, pc_id: str, masked: bool) -> str` — The shell command that starts the server on the phone.
- `vp_socket_name(scid: int) -> str` — Name of the phone's abstract socket for session `scid`.
- `vp_is_hex_digit(ch: str) -> bool` — True for 0-9, a-f, A-F.
- `vp_pc_id_valid(s: str) -> bool` — A PC id is exactly 8 hex digits (local.rs:1789).
- `vp_pc_id_new(r: int) -> str` — A fresh PC id from 32 random bits (stored by the caller and reused, so that a restart of the PC program finds its own leftover servers).
- `vp_stale_pattern(prev_scid: int, kind: int, skip_broad_cleanup: bool, pc_id: str) -> str` — What to kill on the phone before a run (local.rs:1838-1850), as a `pkill -f` pattern, or "" for nothing: * this stream ran before (`prev_scid` != 0): only its own old server; * first run of a main stream: every server this PC left behind; * first run of a large-view server, or cleanup already done: nothing. Servers of other PCs watching the same phone are never matched.
- `vp_pkill_command(pattern: str) -> str` — The shell command that kills leftovers matching `pattern`.
- `vp_transport_service(serial: str) -> str` — adb host service that selects a phone by serial.
- `vp_transport_id_service(transport_id: int) -> str` — adb host service that selects a phone by transport id (preferred when known: unambiguous when two phones report the same serial).
- `vp_localabstract_service(name: str) -> str` — adb service that opens an abstract socket on the selected phone.
- `vp_socket_count(kind: int) -> int` — Sockets to open, in order: video, [audio], control. Audio only for the main stream with audio (local.rs:1973-1975).
- `VpConnectRetry` — Retry rule for opening the phone's socket while the server starts. Each attempt gets 3 s. After a failed attempt at time `now_ms`: `on_failure(now_ms)` returns the pause before the next attempt (150 ms, then doubling up to 1000 ms), or -1 when the 25 s deadline has passed and the start is to be reported as "did not start listening". One deadline covers all the sockets of a run.
- `VpConnectRetry.next_socket() -> None` — A socket connected; the next one starts again at 150 ms, with the same deadline.
- `VpConnectRetry.on_failure(now_ms: int) -> int` — Pause in ms before retrying, or -1 to give up.
- `vp_connect_deadline(start_ms: int) -> int` — Deadline for all sockets of a run started at `start_ms`.
- `vp_obf_key(i: int) -> int` — Mask value for position `i` (0..127).
- `vp_obf_mask(text: str) -> list[int]` — Hidden form of an ASCII text.
- `vp_obf_unmask(codes: list[int]) -> str` — Text from its hidden form.
- `vp_launch_masked_codes(which: int) -> list[int]` — Hidden forms of the fixed texts, by id.
- `vp_launch_text_masked(which: int) -> str` — The fixed text `which`, recovered from its hidden form.

Constants:

| Name | Value |
| --- | --- |
| `VP_LAUNCH_MAIN` | `0` |
| `VP_LAUNCH_MAIN_AUDIO` | `1` |
| `VP_LAUNCH_LARGE` | `2` |
| `VP_LT_FLAGS_MAIN` | `0` |
| `VP_LT_FLAGS_AUDIO` | `1` |
| `VP_LT_FLAGS_LARGE` | `2` |
| `VP_LT_OPTIONS_HEAD` | `3` |
| `VP_LT_OPTIONS_TAIL` | `4` |
| `VP_LT_OPTIONS_KEY` | `5` |
| `VP_LT_CLASSPATH` | `6` |
| `VP_LT_ENV_ARGS` | `7` |
| `VP_LT_APP_PROCESS` | `8` |
| `VP_LT_SERVER_CLASS` | `9` |
| `VP_LT_COUNT` | `10` |
| `VP_IFRAME_LARGE` | `2` |
| `VP_IFRAME_NETWORK` | `3` |
| `VP_IFRAME_USB` | `10` |
| `VP_CONNECT_FIRST_WAIT_MS` | `150` |
| `VP_CONNECT_MAX_WAIT_MS` | `1000` |
| `VP_CONNECT_ATTEMPT_TIMEOUT_MS` | `3000` |
| `VP_CONNECT_DEADLINE_MS` | `25000` |
| `VP_DUMMY_BYTE_TIMEOUT_MS` | `10000` |
| `VP_PC_ID_DEFAULT` | `"00000000"` |

### `vp_bytes`

Encode and read protocol integers in big-endian order, compare byte ranges and convert UTF-8 text.

- `vp_put_u8(out: list[int], v: int) -> None` — Append the low 8 bits of `v`.
- `vp_put_u16be(out: list[int], v: int) -> None` — Append the low 16 bits of `v`, big-endian (also correct for a negative i16: the two's-complement bits are taken).
- `vp_put_u32be(out: list[int], v: int) -> None` — Append the low 32 bits of `v`, big-endian (also correct for a negative i32).
- `vp_put_i64be(out: list[int], v: int) -> None` — Append all 64 bits of the signed integer `v`, big-endian two's complement (Tigr `>>` on an int is an arithmetic shift, so the sign extends).
- `vp_u16be_at(d: list[int], i: int) -> int` — Unsigned big-endian 16-bit value at d[i..i+2].
- `vp_i16be_at(d: list[int], i: int) -> int` — Signed big-endian 16-bit value at d[i..i+2].
- `vp_u32be_at(d: list[int], i: int) -> int` — Unsigned big-endian 32-bit value at d[i..i+4].
- `vp_i32be_at(d: list[int], i: int) -> int` — Signed big-endian 32-bit value at d[i..i+4].
- `vp_i64be_at(d: list[int], i: int) -> int` — Signed big-endian 64-bit value at d[i..i+8].
- `vp_append_range(out: list[int], src: list[int], start: int, end: int) -> None` — Append src[start..end) to `out`.
- `vp_ranges_equal(a: list[int], a_start: int, b: list[int], b_start: int, n: int) -> bool` — True when a[a_start..a_start+n) and b[b_start..b_start+n) hold the same bytes. Both ranges must exist.
- `vp_lists_equal(a: list[int], b: list[int]) -> bool` — True when the two buffers have the same length and content.
- `vp_is_ascii(s: str) -> bool` — True when every character of `s` is below U+0080.
- `vp_utf8_len(s: str) -> int` — Number of bytes `s` occupies in UTF-8.
- `vp_utf8_append(out: list[int], s: str) -> None` — Append the UTF-8 encoding of `s`.
- `vp_is_cont(d: list[int], i: int, end: int) -> bool` — True when d[i] exists below `end` and is a UTF-8 continuation byte.
- `vp_utf8_decode_lossy(d: list[int], start: int, end: int) -> str` — Decode d[start..end) as UTF-8. A byte that does not start a complete, well-formed sequence becomes U+FFFD and decoding resumes at the next byte (the same intent as a lossy decode; the number of replacement characters for one malformed run can differ from other decoders).
- `vp_hex8(v: int) -> str` — The low 32 bits of `v` as exactly 8 lowercase hex digits (the form the launch command and the socket name use for the session id).

Constants:

| Name | Value |
| --- | --- |
| `VP_POW32` | `4294967296` |
