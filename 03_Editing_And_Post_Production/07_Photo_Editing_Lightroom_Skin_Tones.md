# Photo Editing & Skin Tone Workflow (Lightroom / Camera RAW)

---

## Question: How should low-light indoor photos and bright outdoor Haldi/wedding photos be edited for natural skin tones and consistent colors?

### 1. Shoot RAW for Photos (Why It Matters)
* Always capture event photos in **RAW (`.ARW` / `.CR3` / `.NEF`)** instead of JPEG. RAW retains highlight details in white bridal outfits and lets you fix mixed yellow/magenta hall lighting cleanly without color banding.

---

### 2. Step-by-Step Photo Editing Order
1. **Step 1 — Lens Corrections & Straightening:** Enable **Remove Chromatic Aberration** and **Enable Profile Corrections**, then level horizons/pillars.
2. **Step 2 — White Balance (`Temp` & `Tint`):**
   * Indian indoor halls often cast heavy yellow (`Temp`) or green/magenta (`Tint`) light on faces.
   * Use the **White Balance Eyedropper** on a neutral white garment/plate, then warm `Temp` slightly (`+200K to +400K`) so skin looks healthy and golden rather than pale.
3. **Step 3 — Tone Curve & Exposure Recovery:**
   * Pull **Highlights (`-40` to `-80`)** down to recover embroidery details on bright silk sarees and white kurtas.
   * Lift **Shadows (`+20` to `+50`)** to reveal detail in dark suits and hair.
   * Hold `Alt` (Windows) / `Option` (Mac) while dragging **Whites** and **Blacks** to set true black and white points without clipping.
4. **Step 4 — Skin Tone Protection (`HSL / Color Mixer`):**
   * **Orange Luminance (`+10` to `+25`):** Brightens and smooths Indian skin tones naturally.
   * **Red & Magenta Saturation (`-10` to `-25`):** Tames harsh red lehengas and neon pink/purple stage lights so they don't reflect onto faces.
   * **Yellow & Green Hue:** Shift harsh neon greens slightly toward warm emerald/olive for a timeless editorial look.
5. **Step 5 — AI Denoise for Low-Light Shots:**
   * For night reception or indoor shots taken at **ISO 3200–6400+**, run **Lightroom Denoise (`30–50%`)** before applying sharpening.

---

### 3. Photo Export Settings (Print vs. WhatsApp/Instagram)
* **Album Print / Master Copy:** `JPEG`, **100% Quality**, `sRGB` color space, Full Original Resolution, `300 DPI`.
* **WhatsApp / Instagram Sharing:** `JPEG`, **85% Quality**, `sRGB` color space, Long Edge resized to **`2048 px`** (prevents WhatsApp/Instagram from aggressively re-compressing and blurring your photos).
