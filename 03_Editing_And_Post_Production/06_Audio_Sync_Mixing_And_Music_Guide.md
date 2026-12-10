# Audio Sync, Dialogue Mixing & Music Selection Guide

---

## Question: How should audio from multiple cameras, external recorders, and background music be synced and balanced during editing?

### 1. Multi-Camera Audio Syncing
* **Clap / Flash Sync on Set:** Have someone clap loudly on camera (or trigger a camera flash) at the start of each scene if timecode isn't synced.
* **Waveform Auto-Sync in Editing:**
  * Even if Camera A and Camera B have scratch audio, select all clips from the same scene in **DaVinci Resolve** or **Premiere Pro** -> Right-click -> **Auto Sync Audio -> Based on Waveform**.
  * Always mute the camera scratch mics and keep **only** the clean audio from the **Zoom recorder / DJ mixer / wireless lapel mic**.

---

### 2. Exact Audio Volume Levels (dB Mixing Standards)
Never guess audio volume by ear—watch your editor's audio meters so dialogue is crisp and music never drowns out speeches or mantras:

| Audio Track Type | Target Volume Level (`dBFS`) | Mixing Rule |
| :--- | :--- | :--- |
| **Main Dialogue / Speeches / Priest Mantras** | **`-6 dB` to `-12 dB`** | Must stay clear, centered (`Mono` or dual-mono), and easy to understand on phone & TV speakers. |
| **Background Music (When Someone Is Speaking)** | **`-24 dB` to `-30 dB`** | Drop ("duck") music volume smoothly whenever vows, speeches, or laughter happen. |
| **Featured Music (Highlights / Cover Song / Dance)** | **`-6 dB` to `-10 dB`** | Full energy when no one is speaking. |
| **Ambient Crowd / Applause / Clapping** | **`-18 dB` to `-24 dB`** | Keep subtle room sound underneath music so videos feel alive, not sterile. |
| **Master Output Peak Ceiling** | **Never exceed `-1.0 dB` to `-3.0 dB`** | Prevents harsh digital clipping/distortion on Smart TVs and phones. |

---

### 3. Essential Audio Cleanup Steps
1. **High-Pass Filter (Low Cut at `80 Hz – 100 Hz`):** Removes low air-conditioner hum, wind rumble, and mic handling thumps from speech tracks.
2. **Vocal Compression & De-Esser:** Evens out loud laughter vs. soft whispers so family members don't have to keep reaching for the TV volume remote.
3. **Export Audio Format:** Always export at **`AAC`, `320 kbps` (or `256 kbps` for TV), `48 kHz`, `Stereo`**.
