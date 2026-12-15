# tigr_viewphonecore documentation

Protocol codecs and stream state for DaoMaiViewPhone. The modules work on caller-provided bytes, coordinates, times and state. Callers own device connections, ADB command execution, video decoding, audio playback and the application UI. None of the modules reads a clock or opens a socket.

## Pages

| Page | Task | Imports |
| --- | --- | --- |
| [Protocol](protocol.md) | Encode control messages, read device replies, build the server launch command | `vp_control`, `vp_devmsg`, `vp_launch`, `vp_bytes` |
| [Media](media.md) | Demultiplex video and audio, inspect H.264, cache pictures, request keyframes, detect black borders | `vp_video`, `vp_audio`, `vp_h264`, `vp_gop`, `vp_keyframe`, `vp_bands` |
| [Stream state](stream.md) | Queue input, fan out to viewers, detect stalls, choose quality tiers | `vp_lane`, `vp_ring`, `vp_watchdog`, `vp_tiers` |
| [Geometry](geometry.md) | Map coordinates and fit thumbnail sizes | `vp_geom`, `vp_fit` |
| [Testing](testing.md) | Count checks, run the module test | `vp_testkit` |
| [Architecture](developers/architecture.md) | Folder layout, entry points, conventions | |
| [Troubleshooting](troubleshooting.md) | Error states and common surprises | |

## Imports

The main import `viewphonecore` re-exports three names: `vp_ctl_press`, `vp_ctl_parse` and `VpVideoDemux`. Everything else is imported from the `vp_*` entry that owns it.

```tigr
from viewphonecore import vp_ctl_press, vp_ctl_parse

def main() -> None:
    message: list[int] = []
    vp_ctl_press(message, 3)
    print(vp_ctl_parse(message, 0, len(message)).keycode)    # 3

main()
```

## Install

```sh
daomai install tigr_bytesutil-0.2.0
daomai install tigr_viewphonecore
```

`tigr_bytesutil` is the only dependency. `vp_testkit` imports `hexcodec` from it.

## Platforms

The native consumer target is Windows x64, the target listed as verified in `update.json`. The control test also passes when built for Linux x64 (checked with DaoMai 0.2.7). Other targets have not been verified.
