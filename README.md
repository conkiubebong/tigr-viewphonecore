# tigr_viewphonecore

Tigr protocol codecs and stream state for DaoMaiViewPhone. The modules work on caller-provided bytes, coordinates and state; callers own device connections, ADB, video decoding, audio playback and the UI. The native consumer target is Windows x64.

## Install

```sh
daomai install tigr_bytesutil-0.2.0
daomai install tigr_viewphonecore
```

## Quick start

Save as `app.tg` and run `daomai run app.tg`.

```tigr
from vp_control import vp_ctl_press

message: list[int] = []
vp_ctl_press(message, 3)
print(len(message))
```

It prints `28`: the key-down and key-up messages for keycode 3.

## Imports

| Import | Gives | Page |
| --- | --- | --- |
| `viewphonecore` | `vp_ctl_press`, `vp_ctl_parse`, `VpVideoDemux` | [Index](viewphonecore/docs/README.md) |
| `vp_control`, `vp_devmsg`, `vp_launch`, `vp_bytes` | control messages, device replies, server launch text, byte helpers | [Protocol](viewphonecore/docs/protocol.md) |
| `vp_video`, `vp_audio`, `vp_h264`, `vp_gop`, `vp_keyframe`, `vp_bands` | demultiplexers, H.264 headers, picture cache, keyframe requests, black borders | [Media](viewphonecore/docs/media.md) |
| `vp_lane`, `vp_ring`, `vp_watchdog`, `vp_tiers` | input queue, viewer ring, stall recovery, quality tiers | [Stream state](viewphonecore/docs/stream.md) |
| `vp_geom`, `vp_fit` | coordinate mapping, thumbnail fitting | [Geometry](viewphonecore/docs/geometry.md) |
| `vp_testkit` | check counter for tests | [Testing](viewphonecore/docs/testing.md) |

Full index: [viewphonecore/docs/README.md](viewphonecore/docs/README.md). Licence: [MIT](viewphonecore/LICENSE-MIT) or [Apache 2.0](viewphonecore/LICENSE-APACHE).
