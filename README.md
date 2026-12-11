# tigr-viewphonecore

Tigr protocol codecs and stream state for DaoMaiViewPhone. The modules work on caller-provided bytes, coordinates and state.

## Capabilities

Install with `daomai install tigr-viewphonecore`. Imports: [`viewphonecore` and `vp_*` compatibility entries](MODULE_MAP.md#package-entry-points). Depends on `tigr-bytesutil`. See the [consumer example](#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode phone control messages, read device replies and build server launch arguments | `vp_ctl_press`, `vp_ctl_touch`, `VpDeviceMsgParser`, `vp_launch_args` | `viewphonecore/protocol/vp_control.tg`, `viewphonecore/protocol/vp_devmsg.tg`, `viewphonecore/protocol/vp_launch.tg` |
| Demultiplex video and PCM audio packets across input chunks | `VpVideoDemux`, `VpAudioDemux` | `viewphonecore/media/vp_video.tg`, `viewphonecore/media/vp_audio.tg` |
| Fit stream dimensions and bitrate, queue input and detect stalled streams | `vp_fit_bitrate`, `VpInputLane`, `VpWatchdog`, `VpSupervisor` | `viewphonecore/geometry/vp_fit.tg`, `viewphonecore/stream/vp_lane.tg`, `viewphonecore/stream/vp_watchdog.tg` |

The native consumer target is Windows x64. Callers own device connections, ADB command execution, video decoding, audio playback and the application UI.

## Install

```sh
daomai install tigr-bytesutil-0.1.5
daomai install tigr-viewphonecore
```

## Import

Save as `app.tg` and run `daomai run app.tg`.

```tigr
from vp_control import vp_ctl_press

message: list[int] = []
vp_ctl_press(message, 3)
print(len(message))
```

The example prints `28`. It serializes key-down and key-up messages for keycode 3.

## Source layout

The main package is `viewphonecore`. Use `from viewphonecore import vp_ctl_press` for the package entry point. The function groups live in `viewphonecore/protocol/`, `viewphonecore/media/`, `viewphonecore/stream/`, `viewphonecore/geometry/`, `viewphonecore/testing/`. The ZIP also exposes the existing import names through the compatibility entries in `viewphonecore/exports/`. When building directly from a checkout, include the repo root and that exports directory in the search paths.

## API reference

Each heading is a public import name. Methods are listed under their owning class name. Entries marked internal describe implementation helpers.

### `vp_audio`

Parse and emit audio codec headers and packet frames. `VpAudioDemux` accumulates packet metadata and payloads across chunks.

- `VpAudioDemux` — Incremental reader of the audio socket. `feed` returns the number of PCM packets added. Packet `i` has `pkt_pts[i]` (microseconds) and its bytes at `pkt_bytes[pkt_off[i] .. pkt_off[i] + pkt_len[i])`. Check `state` after feeding: VP_AST_DISABLED means the phone declared "no audio" (stop reading, keep the video); VP_AST_FAILED means `error` says why.
- `VpAudioDemux.count() -> int` — Number of PCM packets waiting.
- `VpAudioDemux.clear_packets() -> None` — Forget the packets read so far.
- `VpAudioDemux.expect_header() -> None` — Internal: start reading the next 12-byte header.
- `VpAudioDemux.on_payload() -> None` — Internal: a payload is complete.
- `VpAudioDemux.feed(chunk: list[int], start: int, end: int) -> int` — Consume chunk[start..end). Returns the number of packets added.
- `vp_aud_put_codec(out: list[int], codec: int) -> None` — Append the 4-byte audio codec id.
- `vp_aud_put_packet(out: list[int], pts_us: int, config: bool, data: list[int], start: int, end: int) -> None` — Append one audio packet (the phone's side of the framing).
- `vp_audio_backlog_limit() -> int` — Bytes of PCM that may wait for playback: 400 ms = 76 800 bytes.
- `vp_audio_backlog_drop(queued_bytes: int) -> int` — Bytes of the oldest PCM to drop after appending a packet, so that at most 400 ms stay queued (app/native/src/audio.rs:98-103). 0 when the backlog is within the limit.

### `vp_bands`

Detect black borders in RGBA or luma images. `VpBands` stores the crop margins and gives the visible width and height.

- `VpBands` — Padding of each edge. `t`, `b`, `l`, `r` are fractions of the frame (0..0.05); `px_t`, `px_b`, `px_l`, `px_r` are the same in pixels of the measured frame. `ok` is False when the frame was empty or too short.
- `VpBands.visible_w() -> float` — Fraction of the width that is picture (never below 0.05).
- `VpBands.visible_h() -> float` — Fraction of the height that is picture (never below 0.05).
- `vp_bands_not_black(d: list[int], luma: bool, stride: int, w: int, x: int, y: int, black: int) -> bool` — Internal: True when the pixel (x, y) is not black.
- `vp_bands_black_row(d: list[int], luma: bool, stride: int, w: int, y: int, black: int) -> bool` — Internal: all 24 samples of row `y` are black.
- `vp_bands_black_col(d: list[int], luma: bool, stride: int, w: int, h: int, x: int, black: int) -> bool` — Internal: all 24 samples of column `x` are black.
- `vp_bands_measure(d: list[int], luma: bool, stride: int, w: int, h: int, black: int) -> VpBands` — Internal: the detection itself; the caller checked the sizes.
- `vp_bands_detect_rgba(rgba: list[int], w: int, h: int) -> VpBands` — Padding of an RGBA frame (4 bytes per pixel, rows top to bottom).
- `vp_bands_detect_luma(y: list[int], stride: int, w: int, h: int, full_range: bool) -> VpBands` — Padding from the luma plane of a decoded frame (`stride` bytes per row). `full_range` comes from the stream's colour description.
- `vp_bands_min(a: VpBands, b: VpBands) -> VpBands` — Per edge, the smaller padding of two measurements.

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

### `vp_fit`

Calculate thumbnail resolution and bitrate from dimensions and display scale. `VpFitSync` tracks requested and applied sizing.

- `vp_round_pos(x: float) -> int` — Nearest integer of a non-negative number (halves go up).
- `vp_stream_step(px: int, max_px: int) -> int` — The first ladder step that is at least `px` (the last step when none is), but never more than `max_px`.
- `vp_default_ratio() -> float` — Short side / long side of an ordinary phone screen: 1080 / 2340.
- `vp_screen_ratio(res_enabled: bool, w: int, h: int) -> float` — Short / long side from the configured phone resolution, or the default when none is configured.
- `vp_dpr(pixels_per_point: float) -> float` — Device pixel ratio used for sizes: limited to 1..2 (a 3x display does not get more than 2x the pixels).
- `vp_phys(long_points: float, pixels_per_point: float) -> int` — Long side in logical points -> physical pixels.
- `vp_fit_bitrate(long_px: int, ratio: float, fps: int, bpp: float, floor: int, chosen: int) -> int` — Bit rate for a picture whose long side is `long_px` and whose short side is `ratio` times that: long * long * ratio * max(fps, 1) * bpp, rounded, not below `floor`, not above `chosen`.
- `vp_quality_res_scale(q: int) -> float` — Resolution factor of quality level `q` (0..3).
- `vp_tile_bpp(q: int) -> float` — Bits per pixel per frame of quality level `q` (0..3).
- `VpThumbSpec` — Thumbnail stream for a quality setting: long side, fps, the chosen bit rate (a ceiling in fit mode) and bits per pixel per frame.
- `vp_thumb_spec(quality_idx: int, small_fps_idx: int, base_long: int, ratio: float) -> VpThumbSpec` — Quality pulls fps and resolution along: fps is the chosen small-view fps but not above the quality's cap; the long side is `base_long` times the quality's factor, but the short side never goes below 192 pixels (long side 416 for the default ratio).
- `VpFitSync` — Decides when this window's tier request is sent. Set `tile` to the long side (physical pixels) of the biggest tile drawn in this frame (0 = none measured), then call `tick` once per frame. It returns: VP_FIT_NONE nothing to do VP_FIT_REQUEST send a tier request with `req_thumb_size`, `req_thumb_rate`, `req_thumb_fps`, the focus tier that was passed in, and fit = True VP_FIT_DROP fit mode was switched off: withdraw the request Timing: a request goes out when the wanted sizes have been the same for 1.5 s and something differs from what was sent; and again every 60 s (requests expire after 150 s on the other side). The large view's tier is the configured one; only the thumbnail follows the measured size.
- `VpFitSync.tick(now_ms: int, on: bool, focus_size: int, focus_rate: int, focus_fps: int, quality_idx: int, small_fps_idx: int, ratio: float) -> int` — One frame of the window; see the class comment.

### `vp_geom`

Convert points between window, frame and device coordinates and account for rotation and aspect ratio.

- `vp_unrotate(fx: float, fy: float, rot: int) -> tuple[float, float]` — A point of the rotated picture (0..1 across what is on screen) -> the same point of the unrotated picture.
- `vp_rotate(gx: float, gy: float, rot: int) -> tuple[float, float]` — Inverse of `vp_unrotate`: a point of the unrotated picture -> where it is on screen when the picture is drawn rotated by `rot`.
- `vp_span(v: float) -> float` — Internal: a rectangle side, never below 0.001 (no division by zero).
- `vp_window_to_frame(px: float, py: float, rect_x: float, rect_y: float, rect_w: float, rect_h: float, rot: int, band_l: float, band_r: float, band_t: float, band_b: float) -> tuple[float, float]` — A window point -> normalized frame coordinates: position inside the picture rectangle (clamped to it), rotation undone, then the visible part stretched back over the whole frame.
- `vp_frame_to_window(xn: float, yn: float, rect_x: float, rect_y: float, rect_w: float, rect_h: float, rot: int, band_l: float, band_r: float, band_t: float, band_b: float) -> tuple[float, float]` — Normalized frame coordinates -> the window point where that part of the frame is drawn (the inverse of `vp_window_to_frame` for points of the visible part).
- `vp_frame_to_device(xn: float, yn: float, session_w: int, session_h: int) -> tuple[int, int]` — Normalized frame coordinates -> device pixels: clamped to 0..1, multiplied by the session size and truncated (the value a touch message carries; note that 1.0 gives the size itself, one past the last pixel, as in the app).
- `vp_device_to_frame(x: int, y: int, session_w: int, session_h: int) -> tuple[float, float]` — Device pixels -> normalized frame coordinates (the pixel's corner).
- `vp_window_to_device(px: float, py: float, rect_x: float, rect_y: float, rect_w: float, rect_h: float, rot: int, band_l: float, band_r: float, band_t: float, band_b: float, session_w: int, session_h: int) -> tuple[int, int]` — A window point -> device pixels (the two steps above).
- `vp_device_to_window(x: int, y: int, rect_x: float, rect_y: float, rect_w: float, rect_h: float, rot: int, band_l: float, band_r: float, band_t: float, band_b: float, session_w: int, session_h: int) -> tuple[float, float]` — Device pixels -> the window point where that pixel's corner is drawn.
- `vp_pict_aspect(frame_aspect: float, visible_w: float, visible_h: float) -> float` — Width / height of what is left of the frame after the padding is cut (`visible_*` from VpBands).
- `vp_shape_rot(tile_rot: int, pict_aspect: float) -> int` — Rotation the picture is drawn with for the user's "rotate tiles" setting: 0 and 180 are taken as they are (180 is "upside down" whatever the phone's orientation); 90 and 270 are meant for portrait pictures, so a picture that is already landscape gets 270 degrees more.
- `vp_disp_aspect(rot: int, pict_aspect: float) -> float` — Width / height of the picture as drawn: inverted for 90 and 270.
- `vp_picture_size(disp_aspect: float, long_px: float) -> tuple[int, int]` — (width, height) of the large picture: `long_px` is the length of its longer side, whichever that is; the longer side is never below 120.

### `vp_gop`

Cache the latest group of video pictures for new consumers. `VpGopCache` retains a group beginning at a keyframe.

- `VpGopCache` — Units since the last keyframe. Unit `i` has `u_key[i]`, `u_pts[i]`, `u_gen[i]` and its bytes at arena[u_off[i] .. u_off[i] + u_len[i]). `cap` and `max_bytes` are the app's 300 and 8 MiB in production; tests pass smaller numbers to reach the limits with little data.
- `VpGopCache.count() -> int` — Units in the cache.
- `VpGopCache.clear() -> None` — Empty the cache.
- `VpGopCache.mark_gap() -> None` — A unit was lost: nothing can be decoded until the next keyframe. The caller also requests a keyframe.
- `VpGopCache.publish(key: bool, pts: int, gen: int, data: list[int], start: int, end: int) -> int` — Apply the fill rule to one unit; returns VP_PUB_* flags (0 when the unit was dropped because of an open gap).
- `VpGopCache.copy(i: int, out: list[int]) -> None` — Append the bytes of cached unit `i` to `out`.
- `VpGopCache.usable_for_resync() -> bool` — True when a waking tile may replay the cache: it starts with a keyframe and is not longer than VP_GOP_RESYNC_MAX. Otherwise the tile asks for a keyframe instead.
- `VpGopCache.tail_gen() -> int` — Generation of the newest cached unit (call only when count() > 0).
- `VpGopCache.tail_pts() -> int` — Time stamp of the newest cached unit (call only when count() > 0).

### `vp_h264`

Inspect Annex B NAL units, split access units, decode RBSP and parse H.264 sequence, picture and slice headers.

- `vp_h264_find_start(d: list[int], pos: int, end: int) -> int` — Index of the first `00 00 01` at or after `pos` (the index of its first zero), or -1. A 4-byte start code `00 00 00 01` is found at its second byte; use `vp_h264_start_begin` for the byte where it really begins.
- `vp_h264_start_begin(d: list[int], start: int, at: int) -> int` — First byte of the start code found at `at`: one earlier when the byte before it is a zero inside the buffer (4-byte form).
- `VpNalIndex` — Positions of the NAL units of a buffer. Unit `i`: its start code begins at `sc_start[i]`, its header byte is at `nal_start[i]`, and it ends before `nal_end[i]` (the next start code, or the end of the buffer; trailing zero bytes are not trimmed). `nal_type[i]` is the low 5 bits of the header, `nal_ref[i]` is nal_ref_idc (0..3). A start code at the very end of the buffer gives a unit of type 0 and length 0.
- `VpNalIndex.count() -> int` — Number of NAL units.
- `VpNalIndex.add(sc: int, payload: int, end: int, header: int) -> None` — Internal: append one unit.
- `VpNalIndex.close_last(end: int) -> None` — Internal: the unit before a new start code ends at `end`.
- `VpNalIndex.find_type(t: int, first: int) -> int` — Index of the first unit of type `t` at or after unit `first`, or -1.
- `VpNalIndex.count_type(t: int) -> int` — Number of units of type `t`.
- `vp_h264_index(d: list[int], start: int, end: int) -> VpNalIndex` — Find every NAL unit of d[start..end). Bytes before the first start code are ignored.
- `vp_h264_has_type(d: list[int], start: int, end: int, t: int) -> bool` — True when d[start..end) contains a NAL unit of type `t`.
- `vp_h264_is_key(d: list[int], start: int, end: int) -> bool` — True when the access unit d[start..end) contains an IDR slice (NAL type 5): the stream can be decoded starting here.
- `VpAuList` — Access units of a buffer: unit `i` is d[au_start[i]..au_end[i]) and `au_key[i]` says whether it holds an IDR slice.
- `VpAuList.count() -> int` — Number of access units.
- `VpAuList.add(begin: int, end: int, key: bool) -> None` — Internal: append one access unit (empty ranges are dropped).
- `VpAuList.keys() -> int` — Number of key access units.
- `vp_h264_split_aus(d: list[int], start: int, end: int) -> VpAuList` — Split an Annex-B stream into access units the way the app's sample pump does (bench.rs:33-73): an access unit delimiter (NAL 9) begins a new unit; a stream without delimiters comes out as one unit; a unit is key when it contains NAL 5. Each unit begins at its first start code (including the extra zero of a 4-byte code).
- `vp_h264_rbsp(d: list[int], start: int, end: int) -> list[int]` — Copy d[start..end) without emulation prevention bytes: every `03` that follows two zero bytes is dropped (H.264 7.4.1). `start` is the byte after the NAL header.
- `VpBits` — Bit reader over the payload of one NAL unit (most significant bit first). `load` copies the payload without emulation prevention bytes. Reading past the end sets `err` and returns 0, so a parser can read straight through and test `err` once at the end.
- `VpBits.load(d: list[int], start: int, end: int) -> None` — Take d[start..end) (the bytes after the NAL header) as the payload.
- `VpBits.bits_left() -> int` — Bits not read yet (including the trailing bits).
- `VpBits.more_rbsp_data() -> bool` — True while syntax elements remain before the stop bit (7.2).
- `VpBits.bit() -> int` — Read one bit.
- `VpBits.u(n: int) -> int` — Read an unsigned value of `n` bits (0..32).
- `VpBits.ue() -> int` — Read an unsigned Exp-Golomb code: z zero bits, a 1, then z bits; value = 2^z - 1 + those bits.
- `VpBits.se() -> int` — Read a signed Exp-Golomb code: 0, +1, -1, +2, -2, ...
- `vp_h264_skip_scaling_list(b: VpBits, size: int) -> None` — Read past one scaling list of `size` entries (7.3.2.1.1.1).
- `vp_h264_skip_hrd(b: VpBits) -> None` — Read past hrd_parameters() (E.1.2).
- `VpSps` — What a sequence parameter set says. `ok` is False when the unit is not an SPS or ended early. `width`/`height` are the displayed size in pixels (after cropping); `coded_width`/`coded_height` are whole macroblocks. Fields that the stream may omit keep the value -1 (or 0 for sizes).
- `vp_h264_is_high_family(profile_idc: int) -> bool` — Profiles whose SPS carries the chroma format / bit depth block.
- `vp_h264_parse_vui(b: VpBits, s: VpSps) -> None` — Internal: read vui_parameters() into `s` (E.1.1).
- `vp_h264_parse_sps(d: list[int], nal_start: int, nal_end: int) -> VpSps` — Parse the SPS whose NAL header byte is at d[nal_start].
- `vp_h264_profile_name(profile_idc: int, constraint_flags: int) -> str` — Readable profile name. `constraint_flags` is the byte after profile_idc (constraint_set0_flag is its top bit).
- `vp_h264_level_name(profile_idc: int, constraint_flags: int, level_idc: int) -> str` — Level as text: "3.1", "4", "1b".
- `vp_h264_fps_x1000(s: VpSps) -> int` — Frame rate the SPS declares, times 1000 (0 when it has no timing information): time_scale / (2 * num_units_in_tick).
- `VpPps` — What a picture parameter set says. `cabac` is entropy_coding_mode_flag (False = CAVLC). `has_ext` tells whether the optional tail (transform_8x8_mode, scaling matrix, second chroma offset) is present.
- `vp_h264_parse_pps(d: list[int], nal_start: int, nal_end: int) -> VpPps` — Parse the PPS whose NAL header byte is at d[nal_start]. A PPS with more than one slice group (flexible macroblock ordering) is reported with `num_slice_groups` set and `ok` False: its map is not read.
- `vp_h264_slice_info(d: list[int], nal_start: int, nal_end: int) -> tuple[int, int, int]` — (first_mb_in_slice, slice_type 0..4, pic_parameter_set_id) of the slice whose NAL header byte is at d[nal_start]; (-1, -1, -1) when it is not a slice or is cut short. slice_type is reduced modulo 5 (VP_SLICE_*).
- `VpSliceHeader` — The fields of a slice header up to the deblocking parameters (7.3.3), for I and P slices. `ok` is False for other slice types, for a header that uses features this reader does not follow (see `vp_h264_parse_slice_header`) or for a slice cut short. It exists to answer "what would a decoder for this stream have to support": slices per picture, reference list changes, memory management operations, quantizer, and whether the in-loop deblocking filter is on.
- `vp_h264_parse_slice_header(d: list[int], nal_start: int, nal_end: int, sps: VpSps, pps: VpPps) -> VpSliceHeader` — Parse the header of the I or P slice whose NAL header byte is at d[nal_start], with the parameter sets it refers to. Not followed (the result has `ok` False from that point on): B, SP and SI slices, picture order count type 1 with explicit deltas, reference list modification commands, memory management commands, weighted prediction tables, CABAC, redundant pictures, more than one slice group.

### `vp_keyframe`

Throttle keyframe requests, batch refreshes and encode access-unit metadata.

- `VpMinGap` — Allows an action at most once per `gap_ms`. The first call is always allowed. An allowed call is recorded as the new reference time.
- `VpMinGap.allow(now_ms: int) -> bool` — True (and the time is recorded) when the action may happen now.
- `VpSyncRequester` — Turns "someone needs a keyframe" into a control message for one stream. * At most one message per 500 ms (the first is allowed at once). * Normally the message is REQUEST_SYNC_FRAME (101): the encoder makes the next frame a keyframe and nothing else changes. * The first request of a series is remembered with the frame count at that moment. A keyframe that arrives (`note_key`) ends the series. * If a later request finds the series older than 1.5 s, at least one more frame has arrived and still no keyframe, the encoder ignored the request: RESET_VIDEO (17) is sent instead and the series ends. `frames` is the receiver's count of media packets (heartbeats do not count).
- `VpSyncRequester.note_key() -> None` — The receiver read a keyframe.
- `VpSyncRequester.mark_sent(now_ms: int) -> None` — Another part of the program (the watchdog) wrote a request itself.
- `VpSyncRequester.request(now_ms: int, frames: int) -> int` — A keyframe is wanted now. Returns the control message type to write: VP_KF_NONE, VP_KF_REQUEST_SYNC_FRAME or VP_KF_RESET_VIDEO.
- `VpIdrBatcher` — Queue of tiles (by integer id) that wait for a keyframe. A tile is queued once however often it asks. `drain` hands out at most 4 ids, and not sooner than 150 ms after the previous batch, so that scrolling past thirty tiles does not send thirty requests at once. The caller drops ids that no longer need a keyframe; they still count toward the 4 (as in the app).
- `VpIdrBatcher.waiting() -> int` — Ids in the queue.
- `VpIdrBatcher.enqueue(ident: int) -> bool` — Queue `ident`; False when it was queued already.
- `VpIdrBatcher.drain(now_ms: int, out: list[int]) -> int` — Append the ids to serve now to `out`; returns how many.
- `vp_au_header_put(out: list[int], flags: int, generation: int, pts_us: int) -> None` — Append the 16-byte header: u8 version (1) | u8 flags | 2 zero bytes | u32 generation | u64 pts in microseconds, big-endian.
- `vp_au_header_ok(d: list[int], start: int, end: int) -> bool` — True when d[start..end) begins with a complete header of version 1.
- `vp_au_header_flags(d: list[int], start: int) -> int` — Flags byte of the header at d[start].
- `vp_au_header_generation(d: list[int], start: int) -> int` — Generation of the header at d[start].
- `vp_au_header_pts(d: list[int], start: int) -> int` — Time stamp (microseconds) of the header at d[start].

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

### `vp_testkit`

Compare values and byte sequences in tests. `VpT` tracks successful and failed checks.

- `VpT` — Count successful and failed fixture checks.
- `VpT.ok(check: str, cond: bool) -> None` — Record one boolean check.
- `VpT.eq_int(check: str, got: int, want: int) -> None` — Record got == want for integers.
- `VpT.eq_bool(check: str, got: bool, want: bool) -> None` — Record got == want for booleans.
- `VpT.eq_str(check: str, got: str, want: str) -> None` — Record got == want for strings.
- `VpT.eq_hex(check: str, got: list[int], want_hex: str) -> None` — Record that the byte buffer `got` equals the lowercase hex text.
- `VpT.near(check: str, got: float, want: float, tol: float) -> None` — Record |got - want| <= tol for floats.
- `VpT.skip(what: str) -> None` — Print a visible SKIP line (not counted as pass or fail).
- `VpT.finish() -> None` — Print the summary line and fail the process when a check failed.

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

### `vp_video`

Encode and incrementally demultiplex video stream messages, session changes, heartbeats and media payloads.

- `VpVideoDemux` — Incremental reader of one video socket. Feed it with `feed(chunk, start, end, now_ms)`; read the events that call produced with `count()` and the `ev_*` accessors; call `clear_events()` before the next feed if the events were consumed (events accumulate otherwise). The result does not depend on how the stream is cut into chunks. Events (kind / fields that are set): VP_VEV_CODEC a = codec id VP_VEV_SESSION w, h, a = low flag bits (bit 0: client resize), gen = new generation VP_VEV_CONFIG bytes = SPS/PPS as received (stored, not for consumers) VP_VEV_UNIT key, pts, gen, bytes = access unit to forward; a = 1 when the stored SPS/PPS was prepended VP_VEV_HEARTBEAT (none) VP_VEV_SKIPPED key = False, pts, a = payload size (delta dropped while waiting for a keyframe) VP_VEV_ERROR text in `error`; the demultiplexer stays failed Generation numbers follow the app (devices.rs:510-516): the counter is owned by the device and survives reconnects, so pass the previous demultiplexer's `gen_counter` to the next one. The first value handed out is `gen_counter` itself (1 for a new device).
- `VpVideoDemux.count() -> int` — Number of events waiting.
- `VpVideoDemux.clear_events() -> None` — Forget the events (and their bytes) read so far.
- `VpVideoDemux.push_event(kind: int, key: bool, pts: int, gen: int, w: int, h: int, a: int, off: int, n: int) -> None` — Internal: append one event record.
- `VpVideoDemux.copy_event_bytes(i: int, out: list[int]) -> None` — Append the bytes of event `i` to `out`.
- `VpVideoDemux.failed() -> bool` — True after an error event; further input is ignored.
- `VpVideoDemux.take_key_seen() -> bool` — True when a keyframe arrived since the last call (the app's `key_seen.swap(false)`, local.rs:2027).
- `VpVideoDemux.next_generation() -> int` — Internal: take the next generation number (devices.rs:510-516).
- `VpVideoDemux.poll_timeout(now_ms: int) -> int` — 0 while the peer is within its read deadline. Otherwise the state that timed out + 1 (1 codec id, 2 header, 3 rest of a payload): the connection is to be treated as dead and restarted. The deadline runs from the start of the current read, as in the app; bytes that arrive without completing it do not extend it.
- `VpVideoDemux.fail(text: str) -> None` — Internal: enter the failed state with one error event.
- `VpVideoDemux.expect_header(now_ms: int) -> None` — Internal: start reading the next 12-byte header.
- `VpVideoDemux.on_codec(now_ms: int) -> None` — Internal: the 4-byte codec id is complete.
- `VpVideoDemux.on_header(now_ms: int) -> None` — Internal: a 12-byte header is complete.
- `VpVideoDemux.on_payload(now_ms: int) -> None` — Internal: the payload announced by the last header is complete.
- `VpVideoDemux.feed(chunk: list[int], start: int, end: int, now_ms: int) -> int` — Consume chunk[start..end). Returns the number of events added. `now_ms` is the caller's clock at the time these bytes arrived.
- `vp_vid_put_codec(out: list[int]) -> None` — Append the stream's 4-byte codec id.
- `vp_vid_put_session(out: list[int], width: int, height: int, client_resize: bool) -> None` — Append a session header: u32 flags | u32 width | u32 height.
- `vp_vid_put_heartbeat(out: list[int]) -> None` — Append a heartbeat header (no payload).
- `vp_vid_put_config(out: list[int], data: list[int], start: int, end: int) -> None` — Append a config packet carrying data[start..end) (SPS/PPS).
- `vp_vid_put_media(out: list[int], pts_us: int, key: bool, data: list[int], start: int, end: int) -> None` — Append a media packet: one access unit data[start..end) with its presentation time in microseconds and the key flag. The time is cut to 60 bits: bit 60 is inside the app's pts mask but it is also the heartbeat flag, which the receiver tests first, so a larger value cannot be sent.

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

## Verification

Copy `tests/test_control.tg` into the consumer project and build with `daomai build test_control.tg -o test_control.exe`. On Windows x64 the test prints `test_control: passed=102 failed=0`. The tested Linux x64 backend cannot emit the floating-point constant used by `vp_clamp01`.

See [MODULE_MAP.md](MODULE_MAP.md) for the source graph and [MIT](LICENSE-MIT) and [Apache 2.0](LICENSE-APACHE) for the licenses.

