# Geometry: coordinates and fit sizes

## Map between window, frame and device

There are three spaces: window pixels of the PC picture rectangle, normalized frame coordinates (0 to 1, padding included) and device pixels of the video session. `rot` is 0, 90, 180 or 270 degrees clockwise, and `band_*` are the padding fractions from [`vp_bands`](media.md#detect-black-borders).

```tigr
from vp_geom import vp_window_to_device, vp_device_to_window

def main() -> None:
    x, y = vp_window_to_device(150.0, 250.0, 100.0, 50.0, 100.0, 400.0, 0, 0.0, 0.0, 0.0, 0.0, 1080, 2340)
    print(str(x) + " " + str(y))    # 540 1170
    px, py = vp_device_to_window(x, y, 100.0, 50.0, 100.0, 400.0, 0, 0.0, 0.0, 0.0, 0.0, 1080, 2340)
    print(str(px) + " " + str(py))

main()
```

## Fit thumbnails to the tiles

Set `VpFitSync().tile` to the long side in physical pixels of the biggest tile, then call `tick` once per frame.

```tigr
from vp_fit import VpFitSync, vp_default_ratio, VP_FIT_REQUEST

def main() -> None:
    sync = VpFitSync()
    sync.tile = 500
    ratio = vp_default_ratio()
    sync.tick(0, True, 1280, 4000000, 30, 1, 1, ratio)
    action = sync.tick(1500, True, 1280, 4000000, 30, 1, 1, ratio)
    print(action == VP_FIT_REQUEST)    # True
    print(str(sync.req_thumb_size) + " " + str(sync.req_thumb_fps))    # 416 5

main()
```

The app computes the bit rate with 32-bit floats and this module uses 64-bit floats, so a value can differ by 1 bit/s when the exact product ends in .5.

## API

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

Constants:

| Name | Value |
| --- | --- |
| `VP_FIT_STEPS` | `[240, 320, 400, 480, 560, 640, 720, 800, 960, 1080, 1280, 1440, 1600, 1920, 2240, 2560]` |
| `VP_FIT_SETTLE_MS` | `1500` |
| `VP_FIT_REFRESH_MS` | `60000` |
| `VP_FIT_THUMB_FLOOR` | `40000` |
| `VP_FIT_TILE_STEP_MAX` | `1600` |
| `VP_FIT_DEFAULT_THUMB` | `264` |
| `VP_QUALITY_BPS` | `[150000, 400000, 800000, 1200000]` |
| `VP_QUALITY_FPS_CAP` | `[5, 10, 15, 15]` |
| `VP_SMALL_FPS` | `[2, 5, 10, 15]` |
| `VP_LARGE_FPS` | `[15, 24, 30, 60]` |
| `VP_FIT_NONE` | `0` |
| `VP_FIT_REQUEST` | `1` |
| `VP_FIT_DROP` | `2` |
