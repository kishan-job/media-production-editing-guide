# High-FPS Capture (60 / 100 / 120 fps), Slow-Motion Editing, Lip-Sync & Rendering Guide

---

## Question 1: Why doesn't capturing at 60 or 120 fps automatically make my video slow motion, and how does it work in-camera vs. in editing?
Capturing at **60, 100, or 120 fps** does **not** automatically make your video slow motion—it usually plays at **normal speed** until you slow it down in your editing software (unless your camera has a special **"S&Q" / slow-motion mode** turned on).

### 1. How It Looks in the Camera
* **Standard Video Mode (`50p` / `60p` / `100p` / `120p`):**
  * Even though the camera records 100 or 120 pictures every second, it also tags the file to play back at **100 or 120 frames per second**.
  * When you play it back on your camera screen or computer, it looks **normal speed**—just extra smooth—and **records normal audio**.
* **Dedicated Slow-Motion Mode (Sony `S&Q` / Phone `Slo-Mo`):**
  * Some cameras and phones have a separate slow-motion mode.
  * That mode records at high speed (e.g., `100 fps` or `120 fps`) and immediately tags the file to play back at **`25 fps` or `30 fps`** right away, so it looks slow straight out of the camera (**usually without recording audio**).

### 2. What Happens in Your Editing Software
* **At 100% Speed (Normal Speed & Lip-Sync):**
  * If you drop a **60, 100, or 120 fps** clip onto a **25 fps or 30 fps** timeline and leave it at **100% speed**, the editor skips the extra frames so it plays in real time.
  * **Audio and lip-sync stay completely normal.**
* **Slowing It Down (Slow Motion Math):**
  * Because you captured 100 or 120 real frames in one second, you can stretch that one second out in your editor so every frame is real and slow motion looks buttery smooth instead of choppy:

| Captured FPS | Editing Timeline FPS | Speed Percentage | Slow-Motion Stretch |
| :--- | :--- | :--- | :--- |
| **50 fps** (PAL) | **25 fps** | **50%** (`25 ÷ 50`) | **2x slower** (1 sec -> 2 sec) |
| **100 fps** (PAL) | **25 fps** | **25%** (`25 ÷ 100`) | **4x slower** (1 sec -> 4 sec) |
| **60 fps** (NTSC) | **30 fps** | **50%** (`30 ÷ 60`) | **2x slower** (1 sec -> 2 sec) |
| **120 fps** (NTSC) | **30 fps** | **25%** (`30 ÷ 120`) | **4x slower** (1 sec -> 4 sec) |
| **120 fps** (NTSC) | **25 fps** | **20.8%** (`25 ÷ 120`) | **4.8x slower** (1 sec -> 4.8 sec) |

> **Warning on Slowing Down 25 fps Footage:** Never slow a standard **25 fps** clip down to 50% or 25% unless you use AI frame generation (like DaVinci Resolve *Optical Flow / Speed Warp*), otherwise the video will look choppy and stuttery because there are no extra real frames to stretch.

---

## Question 2: Which frame rate should we capture in general, and how should we handle speed in editing?
* **Shoot `50 / 60 / 100 / 120 fps`** when you might want to slow down a moment later in editing (like dancing, walking, veil/outfit movement, or pouring a drink).
* **Shoot `25 fps` (India / PAL)** for long speeches, ceremonies, and low-light scenes where you don't need slow motion (doubles your light intake compared to 50 fps and saves storage space).
* **In Your Editor:** Leave clips at **100% speed** whenever someone is talking so lip-sync stays normal, and slow down **only** on the action shots you want in slow motion.

---

## Question 3: When rendering after editing, the software lets us pick `30/60/120 fps` and `1080p/2K/4K` regardless of how we shot—does exporting at `60 fps` or `120 fps` give smoothness?
* **What Exporting at `60 fps` or `120 fps` Actually Does:** It makes normal-speed movement look **hyper-smooth and ultra-sharp** (like live sports, TV news, or a video game—known as the *"soap opera effect"*), **NOT slow motion**.
* **The Catch (Only Works If Shot at High FPS):**
  * Exporting at `60 fps` or `120 fps` **only** looks genuinely smoother if your camera originally recorded at `60+ fps` or `120 fps`.
  * If you filmed at **25 fps or 30 fps** and export at **60 fps or 120 fps**, the editor simply duplicates the exact same frames (`1, 1, 2, 2, 3, 3`), creating a massive file size with **zero real smoothness gain**.
  * Furthermore, Instagram, WhatsApp, and standard 60Hz phones/TVs compress `120 fps` videos back down to `30` or `60 fps` anyway.

| Final Export FPS | How It Looks on Screen | What Happens If Shot at `25/30 fps`? | Best Used For |
| :--- | :--- | :--- | :--- |
| **25 fps** (India PAL) / **30 fps** (NTSC) | **Cinematic & Natural** — natural motion blur like movies & Netflix. | **1:1 Exact Match** — every frame is real and clean. | **Weddings, Cover Songs, Interviews, YouTube, Instagram & Smart TVs.** |
| **50 fps** (PAL) / **60 fps** (NTSC) | **Hyper-Smooth / "Live TV" Look** — ultra-fluid, almost no motion blur. | Duplicates every frame 2x; doubles file size with no real smoothness. | **Gaming, live sports, vlogs & fast action** (only if shot at 50/60+ fps). |
| **120 fps** | **Extreme Smoothness** — requires a 120Hz+ display to see any difference. | Duplicates every frame 4x; causes playback issues and heavy compression. | **Specialized 120Hz gaming monitors** or archive masters. |

---

## Question 4: Even if we captured in higher frame rates (`50/100 fps`) and the video has slow motion, should the final video still be exported in `25 fps`?
* **Yes, 100%—always render your final video at `25.000 FPS` (in India / PAL), even when your raw footage is `50 fps` or `100 fps` and your edit has heavy slow motion.**
* **Why `25.000 FPS` Is Best for Slow-Motion Edits:**
  1. **Slow Motion Already Happens Inside the `25 fps` Timeline:** When you take a `100 fps` clip and slow it down to `25%` speed on a `25 fps` timeline, the editor spreads those 100 real frames evenly across 4 seconds (`25` genuine frames per second). Every single frame is real, so the slow motion stays buttery smooth at `25 fps`.
  2. **Normal-Speed Clips Stay Cinematic:** Any clip left at `100%` speed (walking, talking, rituals) keeps natural movie-like motion blur at `25 fps` instead of looking like a TV news broadcast.
  3. **Universal Playback Compatibility:** Exporting at `25.000 FPS` guarantees smooth playback on all Smart TVs via USB, phones, WhatsApp, Instagram, and YouTube without stutter or file rejection.

---

## Question 5: Which Export Resolution Should I Choose (`1080p`, `2K`, or `4K`)?
* **`1080p` (Full HD — `1920 × 1080`):** Best for WhatsApp, Instagram Reels, mobile viewing, and older Smart TVs. Downscaling **4K** camera footage to **1080p** makes the image extra crisp because 4 pixels of 4K data pack into 1 pixel of 1080p.
* **`2K` (`2560 × 1440`):** Best for YouTube uploads (forces YouTube to assign its higher-quality **VP9 codec**, preventing ugly pixelation in dark reception scenes).
* **`4K` (Ultra HD — `3840 × 2160`):** Best for your **Master Archive Copy** and modern 4K Smart TVs. *(Note: Exporting `1080p` source footage in `4K` does NOT increase sharpness—it only stretches pixels and bloats file size).*

### Final Deliverable Export Cheat Sheet (India / PAL)

| Final Deliverable Purpose | Resolution | Frame Rate | Why? |
| :--- | :--- | :--- | :--- |
| **Master Copy (Hard Drive / 4K TV)** | **4K** (`3840×2160`) | **25.000 FPS** | Maximum detail, cinematic motion blur, future-proof. |
| **YouTube / Social Media Upload** | **4K** or **2K** | **25.000 FPS** | Triggers YouTube's high-bitrate codec so dark scenes stay clean. |
| **Family Pendrive / Older Smart TVs** | **1080p** (`1920×1080`) | **25.000 FPS** | Guaranteed smooth USB playback on every TV without lagging. |
| **WhatsApp / Mobile Sharing** | **1080p** (`1920×1080`) | **25.000 FPS** | Fast upload/download while staying sharp on phone screens. |
