# Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `vp_ctl_touch_norm` returns `False` and writes nothing | The session width or height is 0. Wait for a `VP_VEV_SESSION` event. |
| `vp_ctl_parse` gives `total_len` 0 | The message is incomplete. Keep the bytes and add more. |
| `vp_ctl_parse` gives `total_len` -1 | Unknown message type. |
| `VpVideoDemux` events repeat | Events accumulate until you call `clear_events()`. `VpAudioDemux` and `VpDeviceMsgParser` behave the same with `clear_packets()` and `clear_messages()`. |
| `VpVideoDemux.failed()` is `True` | A codec id other than H.264 or a payload over 8 MiB; see `error`. Further input is ignored: reconnect with a new object and pass the old `gen_counter`. |
| `poll_timeout` returns non-zero | 20 s passed without completing the current read (1 codec id, 2 header, 3 payload). Restart the connection. |
| `VpAudioDemux.state` is `VP_AST_DISABLED` | The phone cannot capture audio. This is not an error; keep the video. |
| `VpAudioDemux.state` is `VP_AST_FAILED` | See `error`: configuration error on the phone, unexpected codec id, or a packet over 1 MiB. |
| `VpDeviceMsgParser.failed()` is `True` | Unknown message type or a clipboard over 8 MiB. The stream cannot be resynchronized. |
| `VpSps.ok`, `VpPps.ok` or `VpSliceHeader.ok` is `False` | The unit is damaged, of another type, or uses a feature the reader does not follow. |
| A viewer shows nothing after joining | `VpConsumer` waits for a keyframe. Replay the GOP cache or request one. |
| Imports are not found when building from a checkout | Add the repository root and `tigr_bytesutil` with `--path`. |
