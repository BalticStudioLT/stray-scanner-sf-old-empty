# SplatForge capture spec for the phone scanner

**Status:** written 6 Dec 2026 from SplatForge test results, to be implemented in this app.

Each item says what to add and why, citing the SplatForge finding behind it. The tags mean:
- **[measured]** shown in our tests on other capture hardware (PortalCam room scan, N3DV multi-camera video).
- **[expected]** follows from those tests but has not yet been measured on phone footage.
- **[hypothesis]** waits for a test that has not run yet.

Items are in priority order. Items 1–4 help every scan; items 6–7 are for multi-phone 4D (moving-scene) capture.

## What the app already records (no change needed)

Per-frame pose and intrinsics (`odometry.csv`), LiDAR depth 256x192 (`depth/`), confidence maps (`confidence/`), distortion tables (`distortion/`), IMU (`imu.csv`), HEVC video (`rgb.mp4`). Keep all of them. Items 1–7 below add to these files.

---

## 1. Per-frame tracking quality (highest impact) [measured → expected for phone]

**Why:** In SplatForge the main limit on fine-edge sharpness was small disagreement between camera poses: about 0.1° per image. Feeding a perfect model 0.1° pose errors reproduced our softness pattern exactly; blur, noise and exposure errors did not. A per-photo correction in training (LichtFeld) recovered only about 5 %. So the poses must be right at capture time, and bad frames must be identifiable.

**Add to `odometry.csv`** (new columns at the end, so old readers keep working):

| column | source | values |
|---|---|---|
| `tracking_state` | `frame.camera.trackingState` | `normal`, `limited`, `not_available` |
| `tracking_reason` | the `.limited(reason)` payload | `initializing`, `excessive_motion`, `insufficient_features`, `relocalizing`, empty |
| `mapping_status` | `frame.worldMappingStatus` | `not_available`, `limited`, `extending`, `mapped` |

**UI:** when the tracking state is not `normal`, tint the record button or the screen edge. Then the operator slows down instead of recording frames we will throw away.

**Trainer side (SplatForge):** drop or down-weight frames that are not `normal`.

## 2. Short shutter and locked focus [measured]

**Why:** Motion-blurred frames hurt the same way as bad poses. Our earlier Stray footage was visibly blurred. This item was already planned for this fork and is still not in the code.

**Implement (iOS 16+):**
- Get the camera through `ARWorldTrackingConfiguration.configurableCaptureDeviceForPrimaryCamera` and call `lockForConfiguration()`.
- **Shutter:** use `setExposureModeCustom(duration:iso:)` with a short duration, default 1/250 s, settable in the UI from 1/120 to 1/1000. ISO comes from the auto-exposure value at that moment and is clamped to the device range.
- **Focus:** call `setFocusModeLocked(lensPosition:)` after a tap-to-focus, or at the start of recording. A focus change moves the intrinsics from frame to frame, which works against item 1.
- **Optional:** a "keep exposure auto but cap the shutter" mode, for operators who move between bright and dark rooms (see item 3).

## 3. Per-frame exposure and white balance, recorded rather than locked [measured]

**Why:** In real interiors one locked exposure does not work: doorways show the next room, and windows need a very different exposure. Instead, the trainer evens out brightness and colour if it knows each frame's settings. Uneven colour between cameras was a clear error source in our multi-camera test. LichtFeld's colour correction can read exposure from per-image metadata (an option in its settings).

**New file `exposure.csv`**, one row per RGB frame:

| column | source |
|---|---|
| `timestamp`, `frame` | same as `odometry.csv` |
| `exposure_duration_s` | `frame.camera.exposureDuration` |
| `exposure_offset` | `frame.camera.exposureOffset` |
| `iso` | capture device `.iso` |
| `wb_gain_r`, `wb_gain_g`, `wb_gain_b` | capture device `.deviceWhiteBalanceGains` |
| `lens_position` | capture device `.lensPosition` |
| `exposure_mode` | `custom` / `auto` / `locked` |

- **White balance:** keep it fixed for the whole recording with `setWhiteBalanceModeLocked(with:)`. Colour is easier to correct when only brightness changes.

## 4. Keep LiDAR depth and confidence for every frame [expected]

**Why:** SplatForge now uses depth in training and in a stability test, which reprojects points across 0.2–1 s using depth. The confidence map tells it which depth pixels to trust.

**Already recorded.** Make sure no frame divider or export setting drops them. If memory allows, also save `frame.smoothedSceneDepth` as `depth_smoothed/`, so we can test which one trains better.

## 5. Estimated blur per frame, computed in the app [expected]

**Why:** With item 2 in place the remaining blur comes from fast turns. The app has everything needed to estimate it, so the trainer can skip or down-weight bad frames without analysing the images.

**New file `frame_quality.csv`:**
- `timestamp`, `frame`.
- `rot_speed_rad_s`: the IMU gyro magnitude at the frame time, interpolated from `imu.csv` data.
- `blur_px_est = rot_speed_rad_s * exposure_duration_s * fx`.
- `trans_speed_m_s`: from consecutive poses.

**UI:** a small "too fast" warning when `blur_px_est` is above 1.5 px.

## 6. "Too close" warning [hypothesis - wait for the SplatForge G3 test]

**Why:** Our worst ghosting and fringing are on surfaces close to the camera, such as the door edge in the hotel-room walk. We do not yet know whether the cause is the trainer or the capture.

**If G3 confirms a capture cause:**
- Show a warning when the median LiDAR depth in the centre of the frame drops below a threshold. Start at 0.5 m; G3 will give the number.
- Log `min_depth_m` per frame in `frame_quality.csv`.
- Until then, record only the log column. No UI yet.

## 7. Multi-phone 4D capture mode [measured on N3DV; phone rig untested]

**Findings:**
- **Camera count** (Multi4D on the N3DV kitchen, camera held out from training):

  | cameras | whole frame | moving parts |
  |---|---|---|
  | 6 | 31.5 dB | 27.3 dB |
  | 8 | 32.1 dB | 27.4 dB |
  | 20 | 32.4 dB | 27.0 dB |
  | 12, almost all in the lower row | 26.5 dB | — |
  | 4 (4C4D) | 25.1 dB | — |

  So 6–8 cameras can be enough, but placement matters more than count.
- **Sync:** the cameras need no hardware sync. Open4DGS's sync solver estimates each camera's sub-frame offset from the video (MIT licence; our known-offset test is pending). It needs accurate frame timestamps and a scene with motion.

**Add a "4D rig" mode:**
1. **Settings shared across all phones.** Same resolution and frame rate; locked exposure (fixed shutter and ISO), white balance and focus. One phone can export its settings as a QR code; the others scan it.
2. **Timestamps.**
   - Write `frame.timestamp` as now.
   - Also write `wallclock_start.json` with the wall-clock time and `ProcessInfo.systemUptime` at the moment recording starts, so frames can be put on a common clock.
   - Record the clock source (NTP sync status, if available).
3. **Sync aid at the start.** A "sync flash" button that flashes the screen white (or the torch; check whether ARKit allows the torch while running) for 3 frames, which the other phones film. Also add an optional audio track with a start beep.
4. **Placement guide.** Show the phone positions from the shared world map, or a simple top and side sketch. Ask for cameras spread in height as well as width, never one row only. Mark any phone that has the subject off-centre.
5. **Export:** all of the above per phone, plus a `rig.json` with each phone's id and settings.

---

## Not in this app (SplatForge side)

- Reading the new columns: frame filtering and per-frame exposure correction.
- Per-photo warp in training (PW1).
- The sync solver.
- The live coverage preview over Tailscale (separate wish, see the SplatForge notes).
