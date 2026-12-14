# Media: video, audio, H.264 and keyframes

## Demultiplex video

`VpVideoDemux(large, gen_counter, start_ms)` reads one video socket. `large` marks the large view's own encoder, `gen_counter` is 1 for a new device, and `start_ms` starts the 20 s read deadline. The result does not depend on how the stream is cut into chunks.

```tigr
from vp_video import VpVideoDemux, vp_vid_put_codec, vp_vid_put_session, vp_vid_put_media, VP_VEV_UNIT

def main() -> None:
    wire: list[int] = []
    vp_vid_put_codec(wire)
    vp_vid_put_session(wire, 1080, 2340, False)
    au: list[int] = [0, 0, 0, 1, 101, 136]
    vp_vid_put_media(wire, 1000, True, au, 0, len(au))
    demux = VpVideoDemux(False, 1, 0)
    demux.feed(wire, 0, len(wire), 10)
    i = 0
    while i < demux.count():
        if demux.ev_kind[i] == VP_VEV_UNIT:
            data: list[int] = []
            demux.copy_event_bytes(i, data)
            print(str(demux.ev_key[i]) + " " + str(demux.ev_pts[i]) + " " + str(len(data)))    # True 1000 6
        i = i + 1
    demux.clear_events()

main()
```

The app's two-process start-up "publish gate" is not reproduced.

## Demultiplex audio

`VpAudioDemux()` reads PCM s16le, 48 kHz, stereo packets.

```tigr
from vp_audio import VpAudioDemux, vp_aud_put_codec, vp_aud_put_packet, VP_AUDIO_CODEC_RAW

def main() -> None:
    wire: list[int] = []
    vp_aud_put_codec(wire, VP_AUDIO_CODEC_RAW)
    pcm: list[int] = [1, 0, 2, 0]
    vp_aud_put_packet(wire, 500, False, pcm, 0, len(pcm))
    demux = VpAudioDemux()
    print(demux.feed(wire, 0, len(wire)))    # 1
    print(str(demux.pkt_pts[0]) + " " + str(demux.pkt_len[0]))    # 500 4
    demux.clear_packets()

main()
```

## Inspect H.264

`vp_h264` works on Annex B byte streams. It parses headers and does not decode pictures.

```tigr
from vp_h264 import vp_h264_index, vp_h264_is_key, vp_h264_split_aus

def main() -> None:
    data: list[int] = [0, 0, 0, 1, 9, 16, 0, 0, 1, 101, 136]
    print(vp_h264_index(data, 0, len(data)).count())    # 2
    print(vp_h264_is_key(data, 0, len(data)))           # True
    print(vp_h264_split_aus(data, 0, len(data)).count())    # 1

main()
```

## Cache pictures and request keyframes

`VpGopCache(cap, max_bytes)` keeps the units since the last keyframe (the app uses 300 units and 8 MiB). `publish` returns `VP_PUB_*` flags; sending the keyframe request is up to the caller, rate limited by `VpSyncRequester()`. `VpMinGap(gap_ms)` is a general rate gate and `VpIdrBatcher()` queues tiles that wait for a keyframe.

```tigr
from vp_gop import VpGopCache, VP_GOP_CAP, VP_GOP_MAX_BYTES, VP_PUB_STORED
from vp_keyframe import VpSyncRequester, VP_KF_REQUEST_SYNC_FRAME

def main() -> None:
    cache = VpGopCache(VP_GOP_CAP, VP_GOP_MAX_BYTES)
    au: list[int] = [0, 0, 0, 1, 101]
    flags = cache.publish(True, 0, 1, au, 0, len(au))
    print((flags & VP_PUB_STORED) != 0)      # True
    print(cache.usable_for_resync())         # True
    requester = VpSyncRequester()
    print(requester.request(0, 1) == VP_KF_REQUEST_SYNC_FRAME)    # True

main()
```

## Detect black borders

```tigr
from vp_bands import vp_bands_detect_rgba

def main() -> None:
    frame: list[int] = []
    y = 0
    while y < 100:
        value = 200
        if y < 4 or y >= 96:
            value = 0
        x = 0
        while x < 50 * 4:
            frame.append(value)
            x = x + 1
        y = y + 1
    bands = vp_bands_detect_rgba(frame, 50, 100)
    print(str(bands.px_t) + " " + str(bands.px_b))    # 4 4

main()
```

## API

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

Constants:

| Name | Value |
| --- | --- |
| `VP_CODEC_H264` | `0x68323634` |
| `VP_VIDEO_HEADER_LEN` | `12` |
| `VP_MAX_AU` | `8388608` |
| `VP_VIDEO_SILENCE_MS` | `20000` |
| `VP_PTS_HI_MASK` | `0x1fffffff` |
| `VP_HI_SESSION` | `0x80000000` |
| `VP_HI_CONFIG` | `0x40000000` |
| `VP_HI_KEY` | `0x20000000` |
| `VP_HI_HEARTBEAT` | `0x10000000` |
| `VP_GEN_LARGE` | `0x80000000` |
| `VP_VEV_CODEC` | `1` |
| `VP_VEV_SESSION` | `2` |
| `VP_VEV_CONFIG` | `3` |
| `VP_VEV_UNIT` | `4` |
| `VP_VEV_HEARTBEAT` | `5` |
| `VP_VEV_SKIPPED` | `6` |
| `VP_VEV_ERROR` | `7` |
| `VP_VST_CODEC` | `0` |
| `VP_VST_HEADER` | `1` |
| `VP_VST_PAYLOAD` | `2` |
| `VP_VST_FAILED` | `3` |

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

Constants:

| Name | Value |
| --- | --- |
| `VP_AUDIO_CODEC_RAW` | `0x00726177` |
| `VP_AUDIO_MAX_PACKET` | `1048576` |
| `VP_AUDIO_SAMPLE_RATE` | `48000` |
| `VP_AUDIO_CHANNELS` | `2` |
| `VP_AUDIO_BYTES_PER_FRAME` | `4` |
| `VP_AUDIO_BACKLOG_MS` | `400` |
| `VP_AST_CODEC` | `0` |
| `VP_AST_HEADER` | `1` |
| `VP_AST_PAYLOAD` | `2` |
| `VP_AST_DISABLED` | `3` |
| `VP_AST_FAILED` | `4` |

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

Constants:

| Name | Value |
| --- | --- |
| `VP_NAL_SLICE` | `1` |
| `VP_NAL_IDR` | `5` |
| `VP_NAL_SEI` | `6` |
| `VP_NAL_SPS` | `7` |
| `VP_NAL_PPS` | `8` |
| `VP_NAL_AUD` | `9` |
| `VP_SLICE_P` | `0` |
| `VP_SLICE_B` | `1` |
| `VP_SLICE_I` | `2` |
| `VP_SLICE_SP` | `3` |
| `VP_SLICE_SI` | `4` |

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

Constants:

| Name | Value |
| --- | --- |
| `VP_GOP_CAP` | `300` |
| `VP_GOP_MAX_BYTES` | `8388608` |
| `VP_GOP_RESYNC_MAX` | `300` |
| `VP_PUB_FORWARD` | `1` |
| `VP_PUB_STORED` | `2` |
| `VP_PUB_REQUEST_IDR` | `4` |
| `VP_PUB_OVERFLOW` | `8` |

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

Constants:

| Name | Value |
| --- | --- |
| `VP_IDR_MIN_INTERVAL_MS` | `500` |
| `VP_SYNC_FRAME_TIMEOUT_MS` | `1500` |
| `VP_IDR_BATCH` | `4` |
| `VP_IDR_BATCH_EVERY_MS` | `150` |
| `VP_KF_NONE` | `0` |
| `VP_KF_RESET_VIDEO` | `17` |
| `VP_KF_REQUEST_SYNC_FRAME` | `101` |
| `VP_AU_HEADER_LEN` | `16` |
| `VP_AU_VERSION` | `1` |
| `VP_AU_FLAG_KEY` | `1` |
| `VP_AU_FLAG_AUDIO` | `2` |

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

Constants:

| Name | Value |
| --- | --- |
| `VP_BANDS_SAMPLES` | `24` |
| `VP_BANDS_BLACK` | `6` |
