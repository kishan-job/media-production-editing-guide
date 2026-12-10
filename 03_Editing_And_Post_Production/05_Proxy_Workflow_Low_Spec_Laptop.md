# Proxy Editing Workflow for Low-Spec Laptops (Sony FX3 10-Bit / RAW)

---

## Question: Why does Sony FX3 10-bit 4:2:2 or RAW video lag/stutter during editing on a standard laptop (e.g., Intel i5, 8GB RAM, MX250 GPU), and how do we edit smoothly without losing quality?

### 1. Why High-End Camera Footage Lags on Standard Laptops
* **Heavy Decoding Math:** Professional cameras record in **10-bit `4:2:2` XAVC S-I / XAVC HS** or **RAW** formats. Older/mid-range laptop GPUs (like NVIDIA MX250 or integrated graphics) lack hardware decoders for 10-bit `4:2:2` HEVC/H.264, forcing the CPU to hit 100% and drop frames.
* **The Solution — Proxy Workflow:** A **Proxy** is a lightweight, low-resolution copy (e.g., `1080p` or `720p` in an easy-to-decode codec like **ProRes Proxy** or **DNxHR LB**) linked to your original 4K camera file. You edit using the smooth proxy file, and when you click **Render/Export**, the software automatically switches back to the **full-quality 4K 10-bit camera originals**.

---

### 2. Two Ways to Create & Use Proxies

#### Method A: In-Camera Proxy Recording (Fastest — Zero Wait Time)
* **On Sony FX3:** Go to `Menu -> Shooting -> Image Quality -> Proxy Settings -> Proxy Recording = On` (`1920×1080` or `1280×720`, `XAVC S HD 9Mbps/16Mbps`).
* **How It Works:** The camera records the heavy 4K master file and the lightweight proxy file onto the SD card simultaneously. Drop the proxies into your editor, cut smoothly, and relink the 4K originals for final export.

#### Method B: Generating Proxies in Your Editing Software
* **DaVinci Resolve Studio:**
  1. Import your 4K clips into the Media Pool.
  2. Select all clips -> Right-click -> **Generate Proxy Media**.
  3. Set Proxy Resolution to **Half** or **Quarter** and format to **DNxHR LB** (Windows) or **ProRes 422 Proxy** (Mac).
  4. Top menu: **Playback -> Proxy Handling -> Prefer Proxies**.
  5. Set **Playback -> Timeline Proxy Resolution -> Half / Quarter** while cutting.
* **Adobe Premiere Pro:**
  1. Select clips in Project Panel -> Right-click -> **Proxy -> Create Proxies**.
  2. Choose **QuickTime -> ProRes Low Resolution Proxy**.
  3. Click the **Toggle Proxies** button (blue icon) under the Program Monitor so it turns blue while editing.

---

### 3. Essential Laptop Optimization Rules
* **Always Edit from an Internal SSD:** Never edit directly off a slow USB pendrive or external HDD—copy raw footage to your laptop's internal NVMe SSD first.
* **Turn Off Heavy Effects While Cutting:** Apply **Noise Reduction**, **Optical Flow**, and **Film Grain** *last* (right before rendering), as they slow down timeline playback.
* **Export Quality Guarantee:** Even when editing with blurry `720p` proxies, **your final exported video uses 100% of the original 4K 10-bit camera quality**.
