# Architecture

## Folders

| Folder under `viewphonecore/` | Contents |
| --- | --- |
| `protocol/` | `vp_bytes`, `vp_control`, `vp_devmsg`, `vp_launch` |
| `media/` | `vp_video`, `vp_audio`, `vp_h264`, `vp_gop`, `vp_keyframe`, `vp_bands` |
| `stream/` | `vp_lane`, `vp_ring`, `vp_tiers`, `vp_watchdog` |
| `geometry/` | `vp_geom`, `vp_fit` |
| `testing/` | `vp_testkit` |

The `vp_*.tg` files at the root of the package are compatibility entries: each one re-exports the file of the same name from these folders, so `from vp_control import ...` works. The implementation files import each other through those names, so the root entries are required.

## Data flow

```mermaid
flowchart LR
    phone[Phone server] -->|video bytes| video[vp_video]
    video --> gop[vp_gop]
    video --> ring[vp_ring]
    phone -->|audio bytes| audio[vp_audio]
    phone -->|replies| devmsg[vp_devmsg]
    input[User input] --> control[vp_control]
    control --> lane[vp_lane]
    lane -->|control bytes| phone
```

The caller moves bytes between these objects and the sockets.

## Conventions

- Byte buffers are `list[int]`; ranges are `(data, start, end)` with `end` exclusive.
- Time is passed in as `now_ms`.
- Names marked "Internal" in the API lists are helpers of their class or file.
- Source comments cite the desktop app and phone server files that each rule reproduces.

The [module map](../../MODULE_MAP.md) lists every file, its public names and its imports.
