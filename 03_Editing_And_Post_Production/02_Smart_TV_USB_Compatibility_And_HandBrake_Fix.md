# Smart TV USB Compatibility, H.264 Level 4.1 & HandBrake Fix Guide

---

## Question: Why do some edited wedding videos refuse to play over USB on older TVs (e.g., Samsung UA28F4100AR HD Ready `1366 × 768`) even when their bitrate is lower than working videos?

### 1. Real Root Cause: H.264 Level `4.2` & `50 FPS` (Not Raw Bitrate Alone)
When comparing a working wedding video against a non-working export on an older Smart TV, a **`34.6 Mbps`** file played fine while a **`21.3 Mbps`** file failed. This proves that **H.264 Encoder Level 4.2** and **50 FPS frame rate**—not raw bitrate alone—cause older TV hardware decoders to reject the file:

| Parameter | Working Video | Not Working Video | Why It Failed on Older TVs |
| :--- | :--- | :--- | :--- |
| **Resolution** | `1920 × 1080` | `1920 × 1080` | Same |
| **Codec** | `H.264` | `H.264` | Same |
| **Profile** | `High` | `High` | Same |
| **Encoder Level** | **`4.1`** | **`4.2`** | Older TV hardware decoders cap out at **H.264 High Profile @ Level 4.1** and reject Level 4.2+. |
| **Frame Rate (FPS)** | **`25 FPS`** | **`50 FPS`** | `1080p 50 FPS` exceeds Level 4.1 hardware limits and triggers Level 4.2 automatically. |
| **Bitrate** | `34.6 Mbps` | `21.3 Mbps` | Proves `25 FPS + Level 4.1` matters far more than lowering bitrate alone. |

### Additional TV USB Compatibility Checks
* **Color Depth:** Must be **8-bit `4:2:0` Rec. 709** (older TVs reject 10-bit `4:2:2` or `H.265 / HEVC` files).
* **USB Drive File System:** Format pendrives/hard drives as **NTFS** (or **FAT32** for files under 4 GB) using an **MBR (Master Boot Record)** partition table—older TVs frequently fail to read `exFAT` or `GPT` drives.

---

### 2. Exact HandBrake Conversion Settings (Fix Non-Working Videos Without Re-Editing)
If you already have a finished video exported at `50 FPS` / `Level 4.2` that refuses to play on your TV, convert it using **HandBrake** with these exact settings:

| HandBrake Setting | Recommended Value | Why? |
| :--- | :--- | :--- |
| **Format** | `MP4` | Universal TV USB container |
| **Video Encoder** | `H.264 (x264)` | Supported by all older and modern TVs |
| **Resolution** | `1920 × 1080` | Clean Full HD output |
| **Framerate (FPS)** | **`25 FPS`** | Drops encoder requirement from Level 4.2 down to **Level 4.1** |
| **Framerate Mode** | **`Constant Framerate (CFR)`** | Prevents audio drift and TV decoder stutter |
| **Encoder Profile** | **`High`** | Standard hardware decoding profile |
| **Encoder Level** | **`4.1`** | **Mandatory** for older Samsung/Sony Smart TVs |
| **Quality** | **`RF 20`** (Constant Quality) | Keeps sharp visual detail while staying well within Level 4.1 limits |
| **Audio Codec** | `AAC` | Universally supported TV audio format |
| **Audio Sample Rate** | `48 kHz` | Standard video audio clock |
| **Audio Channels** | `Stereo` | Prevents missing dialogue on 2-speaker TVs |

---

### 3. Preserving Sony FX3 Slow-Motion Timing (`100 FPS` Capture -> `25 FPS` Playback)
When converting or editing **Sony FX3 Slow & Quick Motion (`S&Q`)** clips, check the original XML metadata:
* **Camera Capture Rate:** `100.00p` (`captureFps="100.00p"`)
* **Playback / File Rate:** `25.00p` (`S&Q` conformed in-camera to play at **1/4x / 25% slow motion**)

#### Critical Conversion Rules for `S&Q` Slow-Motion Files
1. **Do NOT Interpret or Convert as Normal `100 FPS` Speed:** The camera already slowed the `100 fps` capture down to a `25 fps` slow-motion file (`4x` longer duration). Treating it as standard `100 fps` or speeding it up `4x` will ruin the slow-motion timing.
2. **Keep Timeline & HandBrake Output at `25 FPS` Constant:** Converting a `25p` S&Q file at `25 FPS` (`Constant Framerate`) preserves the exact **1/4th speed slow-motion timing** and original duration while locking the file to **H.264 Level 4.1** for smooth TV playback.

---

### 4. Copy-Paste Export Spec for Your Editor (Prevents TV Issues at the Source)
> **1080p Smart TV USB Deliverable:** Render as **`.mp4`**, **`1920 × 1080`**, **`25.000 FPS` (Constant Frame Rate)**, **`H.264` High Profile @ strictly `Level 4.1`** (never `50 FPS` or `Level 4.2`), **8-bit `4:2:0` Rec. 709**, **`AAC 48 kHz Stereo`** audio—and preserve original `25p` S&Q slow-motion timing without changing clip speed.
