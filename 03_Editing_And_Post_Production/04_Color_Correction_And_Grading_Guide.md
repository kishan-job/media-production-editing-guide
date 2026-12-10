# Video Color Correction & Grading Guide (Rec. 709 vs. Log)

---

## Question: How should normal videos vs. cinema Log videos be color corrected and graded in post-production?

### 1. Color Correction vs. Color Grading
1. **Color Correction (Fixing & Balancing — Mandatory for ALL Videos):** Making the video look **natural, clean, and consistent** before adding any creative style (fixing exposure, White Balance, contrast, and matching Camera A to Camera B).
2. **Color Grading (Creative Mood — Used for Highlights, Reception & Cover Songs):** Applying a cinematic mood (warm golden wedding glow, soft film contrast, or moody reception tones) *after* color correction is complete.

---

### 2. Workflow A: Color Correcting "Normal" Videos (Shot in Rec. 709)
For full-length wedding, stage, or casual videos recorded in **Standard / Rec. 709** mode:
1. **Step 1 — Fix Exposure (Luma / Brightness):** Adjust **Shadows, Midtones, and Highlights** so faces are bright and clear, dark suits retain detail, and white outfits aren't blown out.
2. **Step 2 — Fix White Balance (Temperature & Tint):** Use the **White Balance eyedropper** on a neutral white object (shirt, plate, backdrop) or tweak **Temperature** (Blue <-> Yellow) and **Tint** (Green <-> Magenta) until skin tones look natural.
3. **Step 3 — Boost Contrast & Vibrance Gently:** Add a subtle S-curve in Contrast and use **Vibrance** (rather than heavy Saturation) to enrich sarees and decor without turning faces orange/red.
4. **Step 4 — Match Multiple Cameras:** Compare Camera 1 and Camera 2 side-by-side and adjust Temperature/Brightness on Camera 2 so cuts between angles are seamless.

---

### 3. Workflow B: Color Grading Cinema / Log Footage (`S-Log3`, `C-Log`, `N-Log`)
Log footage looks flat and grey straight out of the camera because it captures maximum dynamic range. Follow this exact node/layer order:
1. **Node 1 — Exposure & White Balance (Pre-LUT):** Fix overall brightness and Kelvin color temperature *before* converting the Log profile.
2. **Node 2 — Color Space Transform (CST) / Conversion LUT:** Convert each camera's Log profile (**Sony S-Log3**, **Canon C-Log**, **Nikon N-Log**, or **DJI D-Log**) into **Rec. 709 (Gamma 2.4)** so mixed camera brands match identically.
3. **Node 3 — Skin Tone Check (Vectorscope):** Mask a small patch of the subject's cheek/forehead and adjust Hue/Tint until the trace sits directly on the **Vectorscope Skin Tone Line**.
4. **Node 4 — Creative Look / Mood:** Add subtle warmth in Midtones/Highlights for **Wedding/Haldi**, or cool/teal depth in Shadows for **Reception/Cover Songs**.
5. **Node 5 — Final Noise Reduction & Sharpening:** Apply light noise reduction on high-ISO night clips and subtle sharpening (`+10` to `+15`) before exporting at **25.000 FPS**.

---

### 4. Golden Rules for Indian Wedding & Event Color Correction
* **Protect Skin Tones First:** Use **HSL / Hue vs. Sat** curves to tame neon magenta/blue stage lights without desaturating natural skin tones.
* **Control Stage DJ Lights:** Turn off flashing RGB disco lights during key couple moments—purple/blue DJ beams ruin skin tones and cannot be fully fixed in editing.
* **Copy Base Grades Across Scenes:** Apply the same base correction node across all clips from the same lighting setup so colors don't jump between shots.
