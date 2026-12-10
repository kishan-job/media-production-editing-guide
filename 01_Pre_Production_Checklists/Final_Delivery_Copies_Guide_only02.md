# Final Delivery Copies: What to Ask For (WhatsApp, Instagram, YouTube, Old & New TV)

You're right, asking for nine formats is too much. The good news is you only need **2 copies** from the studio. You can make the rest yourself for free in a few minutes.

## 0. What the studio's package already includes

| Item | Shape | What to ask for (no extra editing needed) |
| :--- | :--- | :--- |
| **Teaser** | 16:9 | **4K Master** |
| **Save-the-date Reels** | **9:16 vertical** (already made for Reels) | **Original 1080×1920 file**, H.264, 25 fps, 15–20 Mbps — can go straight to Instagram Reel, Story & WhatsApp Status |
| **Cover Songs (2–3)** | 16:9 | **4K Master** of each song |
| **Photo shoot** (pre-wedding) | — | **Full-resolution edited JPEGs** (+ 2048 px copies if they have them) |
| **Haldi** | 16:9 | **4K Master** of the Haldi video |
| **Marriage** | 16:9 | **Need to ask:** **Highlights in 4K Master** + **Full-length video as 1080p TV copy** |
| **Reception** | 16:9 | **Need to ask:** **Highlights in 4K Master** + **Full-length video as 1080p TV copy** |

**Important:** ask for every file on a **pendrive, hard drive or Google Drive link** — never sent through WhatsApp, which compresses and ruins the quality.

## 1. Why some copies cost extra and others don't

| Type of work | Effort for the studio | Will they charge extra? |
| :--- | :--- | :--- |
| **Exporting the same edit in another size** (4K → 1080p) | Low. Just render time, the computer does it | Usually no |
| **Making a new edit** (vertical 9:16 Reel, 30-sec Status cut) | High. Someone has to re-frame and re-cut every shot | **Yes, usually** |

So ask the studio only for what needs their editing skill. Do the simple conversions yourself.

## 2. Ask the studio for only these 2 copies

| Copy | For which videos | Why only they can do it |
| :--- | :--- | :--- |
| **1. 4K Master** (3840×2160, H.264, 25 fps, 35–50 Mbps) | Teaser, Cover Songs, Haldi, Marriage Highlights, Reception Highlights | It's the best-quality final edit. Every other copy gets made from it |
| **2. 1080p TV copy** (1920×1080, H.264 High@L4.1, 25 fps, 12–18 Mbps) | **Full Marriage & Full Reception** (and the highlights too if they agree) | Full-length videos are 2–4 hours, and converting them yourself takes a long time on a laptop. For them it's one extra export |

**Save-the-date Reels:** these are already vertical, so just ask for the **original files** (not WhatsApp-forwarded copies).

**Optional, only if the price is fair:** **one vertical Reel** (9:16, 60–90 sec) of a cover song or the teaser. If they charge a lot, make it yourself in CapCut (see below).

Plus the free things that cost them nothing: **raw footage on your hard drive**, **edited photos (full resolution)**, and the **list of songs used**.

## 3. Make the rest yourself (free)

| You need | How to make it | Tool (free) | Time |
| :--- | :--- | :--- | :--- |
| **New 4K TV** | Use the 4K Master as it is | — | 0 min |
| **YouTube** | Upload the 4K Master directly | YouTube | 0 min (just upload time) |
| **Old TV pendrive** (teaser, cover songs, Haldi, highlights) | Convert master → 1080p, 25 fps, **H.264 High, Level 4.1**, Constant Framerate, RF 20, AAC audio | **HandBrake** | 5–15 min per video |
| **WhatsApp chat** | Convert master → 1080p, 25 fps, RF 22–23 (keeps it under ~100 MB), then send as **HD** or **Document** | **HandBrake** | 5 min |
| **Instagram Reel / YouTube Short** | Save-the-date Reels: upload as they are. For cover songs / teaser: import the 4K master, set the canvas to **9:16**, then drag each shot so faces stay in frame (or use **Auto Reframe**) | **CapCut** (phone or PC) | 0 min / 20–40 min |
| **WhatsApp Status / Insta Story** | Trim 15–60 sec from a Reel (save-the-date or your own vertical cut) | CapCut or phone gallery | 5 min |
| **Status / Story photos** | Crop the best photos to 9:16 | Phone gallery | 2 min |

**Tip:** in HandBrake, save your settings once as a **custom preset** (for example "Old TV 1080p25"). After that, every conversion is just: open file → pick preset → Start.

## 4. HandBrake settings, step by step

Open HandBrake → **Open Source** → pick the 4K Master file, then set each tab:

| Tab | Setting | Old TV copy | WhatsApp copy |
| :--- | :--- | :--- | :--- |
| **Summary** | Format | `MP4` | `MP4` |
| | Web Optimized (Fast Start) | ✅ Tick | ✅ Tick |
| **Dimensions** | Resolution Limit | `1080p` (1920×1080) | `1080p` (1920×1080) |
| **Video** | Video Encoder | `H.264 (x264)` | `H.264 (x264)` |
| | Framerate (FPS) | `25` | `25` |
| | Constant / Peak Framerate | **Constant Framerate** | **Constant Framerate** |
| | Quality | **RF 20** | **RF 22–23** (raise if file is over 100 MB) |
| | Encoder Preset | `Medium` (or `Slow` for slightly better quality) | `Medium` |
| | Encoder Profile | `High` | `High` |
| | Encoder Level | **`4.1`** | `4.1` |
| **Audio** | Codec | `AAC` | `AAC` |
| | Mixdown | `Stereo` | `Stereo` |
| | Samplerate | `48` kHz | `48` kHz |
| | Bitrate | `256` kbps | `192` kbps |

Then: **Presets → Save New Preset** (name it "Old TV 1080p25" or "WhatsApp 1080p25") → choose where to save → **Start Encode**.

**Check the result:** open the new file in **MediaInfo** — it should show `25.000 FPS`, `Constant`, `High@L4.1`, `8 bits`, `4:2:0`, `AAC 48.0 kHz`.

## 5. Short message to send

```
Hi! For the final delivery, please share just these (on pendrive / hard drive / Google Drive — not via WhatsApp):

1. *4K Master copy* (3840x2160, H.264 .MP4, 25fps, 35–50 Mbps) of the Teaser, all Cover Songs, Haldi, Marriage Highlights & Reception Highlights.
2. *1080p TV copy* (1920x1080, H.264 High@L4.1, 25fps, 12–18 Mbps) of the Full Marriage & Full Reception videos.
3. *Save-the-date Reels:* original vertical files (1080x1920).
4. *Photos:* full-resolution edited photos from the photo shoot and all events.
5. All raw camera files on our hard drive, and the list of songs used.

We'll make the WhatsApp and Instagram versions ourselves from the 4K master. Thank you! 🙏
```

That last line tells them upfront that you're not asking for extra versions, so there's nothing for them to charge extra for.

---

# Reference: Full Platform List (if ever needed)

Here's the full list: what final copies to ask the studio for, the settings for each, and a ready message to send.

## 1. Settings by platform

All videos: **H.264 .MP4, 8-bit 4:2:0, Rec. 709, constant frame rate, AAC 48 kHz stereo audio, "Fast Start" ticked.**

| Copy | Shape | Resolution | FPS | Bitrate | Length / size | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **4K Master** (keep forever) | 16:9 | 3840×2160 | 25 | 50+ Mbps | Full | Best quality. Every other copy is made from this |
| **New 4K TV** | 16:9 | 3840×2160 | 25 | 35–50 Mbps | Full | Can be the same file as the master |
| **Old TV (USB pendrive)** | 16:9 | 1920×1080 | **25 only** | 12–18 Mbps | Full | **High@L4.1**, no H.265. Pendrive formatted NTFS (MBR) |
| **YouTube (normal video)** | 16:9 | 4K (or 2560×1440) | 25 | 35–45 Mbps for 4K | Full | Uploading 4K/2K gives better quality even for 1080p viewers |
| **YouTube Shorts** | **9:16** vertical | 1080×1920 | 25 | 10–15 Mbps | Up to 3 min | Same vertical edit as the Reel |
| **Instagram Reel** | **9:16** vertical | 1080×1920 | 25 | 10–15 Mbps | Up to 3 min (best under 90 sec) | Keep faces and text in the middle, away from the top and bottom edges |
| **Instagram Story** | **9:16** vertical | 1080×1920 | 25 | 8–12 Mbps | **60 sec per story** (longer gets split) | Short cuts, 15–60 sec |
| **WhatsApp Status** | **9:16** vertical | 1080×1920 | 25 | 6–10 Mbps | About **60 sec per status** (longer gets split) | Send in **HD** quality. Short cut of the highlights |
| **WhatsApp chat / family** | 16:9 | 1920×1080 | 25 | 8–12 Mbps | Under ~100 MB | Send as **HD**, or as a **Document** to stop WhatsApp compressing it |

App limits like story and status lengths change from time to time, so check the current limit before cutting.

**Important:** vertical (9:16) copies have to be **re-framed in editing**, not just squeezed or cropped automatically, or heads and faces get cut off. Ask for it as a separate edit.

## 2. Final copies to ask for, per video

| Video | 4K master | 1080p TV copy | YouTube 4K | Vertical Reel / Short (9:16) | Story / Status (9:16, ≤60s) | WhatsApp 1080p |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Teaser** (1–2 min) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Wedding Highlights** (5–10 min) | ✅ | ✅ | ✅ | ✅ (60–90 sec cut) | ✅ | ✅ |
| **Cover Song** | ✅ | ✅ | ✅ | ✅ (best part of the song) | ✅ | ✅ |
| **Reception Highlights** | ✅ | ✅ | optional | ✅ | ✅ | ✅ |
| **Haldi Highlights** | ✅ | ✅ | optional | ✅ | ✅ | ✅ |
| **Full Marriage** (2–4 hrs) | ✅ | ✅ | ❌ (too long, keep private) | ❌ | ❌ | ❌ (too big) |
| **Full Reception** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

**Also ask for:**
- **Photos:** full-resolution JPEGs for print, 2048 px JPEGs for WhatsApp/Instagram, vertical 1080×1920 crops of the best 10–20 photos for Stories/Status, and the album PDF before printing.
- **Thumbnails:** a 1280×720 thumbnail for YouTube and a 1080×1920 cover frame for Reels.
- **Raw footage:** all original camera files (with folder structure) on your hard drive.
- **Music list:** which songs were used, so you know what's safe to post publicly.

## 3. Ready-to-send WhatsApp message

```
Hi! For the final delivery, please share these copies of each video (all H.264 .MP4, 25fps, Rec. 709, AAC 48kHz audio):

📺 *TV & MASTER COPIES (16:9)*
1. *4K Master (3840x2160, 35–50 Mbps):* Teaser, Highlights, Cover Song, Reception, Haldi, Full Marriage & Full Reception — for 4K TV and archive.
2. *1080p TV Copy (1920x1080, High@L4.1, 12–18 Mbps, 25fps only):* Same videos, so they play on older TVs via USB pendrive.

▶️ *YOUTUBE*
3. *4K or 2K upload copy (16:9):* Teaser, Highlights & Cover Song.

📱 *VERTICAL (9:16, 1080x1920) — re-framed in editing, not auto-cropped*
4. *Instagram Reel / YouTube Short:* 60–90 sec cut of Teaser, Highlights & Cover Song.
5. *Instagram Story & WhatsApp Status:* 15–60 sec cuts (one per event).

💬 *WHATSAPP SHARING*
6. *1080p copy (8–12 Mbps, under 100 MB):* Teaser, Highlights & Cover Song.

📸 *PHOTOS*
7. Full-resolution JPEGs for print, 2048px JPEGs for sharing, 10–20 vertical (1080x1920) photos for Status/Stories, and the album design PDF before printing.

🖼️ *EXTRAS*
8. YouTube thumbnail (1280x720), Reel cover image (1080x1920), and the list of songs used.

📂 *RAW FILES*
9. All original camera files with folder structure on our external hard drive.

Please confirm the delivery date for each. Thank you! 🙏
```