# Video Codecs, Containers & Editing Software Reference

---

## 1. Video Format Categories (Capture vs. Edit vs. Delivery)

| Category | Formats / Codecs | Bit Depth & Color | Best Used For |
| :--- | :--- | :--- | :--- |
| **Cinema RAW** | `BRAW`, `R3D`, `ProRes RAW`, `ARRIRAW` | `12-bit` to `16-bit` (Raw sensor data, ISO/WB adjustable in post) | High-budget cinema, commercials, maximum color flexibility (requires fast workstation). |
| **Camera Capture (All-Intra / Long-GOP)** | `XAVC S-I`, `XAVC HS`, `XF-AVC` | `10-bit 4:2:2` or `4:2:0` (`S-Log3` / `C-Log`) | Professional mirrorless/cinema cameras (Sony FX3) — balances rich color grading with manageable file sizes. |
| **Intermediate / Editing & Proxy Codecs** | `Apple ProRes` (`422` / `Proxy`), `Avid DNxHR` (`HQX` / `LB`) | `10-bit` or `8-bit` (Frame-by-frame uncompressed/light compression) | Smooth timeline scrubbing and proxy editing on laptops without CPU/GPU lag. |
| **Final Delivery Codecs** | `H.264 (AVC)`, `H.265 (HEVC)`, `AV1` | `8-bit 4:2:0` (Universal playback) | Final `.mp4` exports for Smart TVs (`H.264 Level 4.1`), YouTube, WhatsApp, and clients. |
| **Container Wrappers** | `.mp4`, `.mov`, `.mkv` | Holds video, audio & metadata tracks together | Use **`.mp4`** for universal TV/phone delivery; **`.mov`** for editing/ProRes workflows. |

---

## 2. Editing Software Comparison for 10-Bit 4:2:2 Footage (Sony FX3)

| Software | Hardware Acceleration for 10-Bit 4:2:2 | Color Grading & CST Tools | Best Strength |
| :--- | :--- | :--- | :--- |
| **DaVinci Resolve Studio** *(Paid)* | **Full GPU Hardware Acceleration** | **Industry Best** (Built-in Color Space Transform for `S-Log3`/`C-Log`/`N-Log`, Vectorscope, Speed Warp) | Best overall for professional 10-bit Log color grading, multi-cam brand matching, and fast rendering. |
| **DaVinci Resolve (Free)** | Limited (10-bit `4:2:2` H.264/HEVC requires Studio or proxies) | Full color tools (no GPU hardware decoding for 10-bit 4:2:2) | Great free option if you generate `DNxHR` / `ProRes` proxies first. |
| **Adobe Premiere Pro** | Good GPU support + easy Proxy toggle | Lumetri Color (good, requires manual LUTs for multi-brand Log) | Seamless integration with After Effects & Photoshop. |
| **Grass Valley EDIUS / Vegas Pro** | Fast timeline playback for standard codecs | Basic color grading compared to Resolve | Traditional fast linear cutting for long-form wedding documentaries. |
