# PART 1: Flicker Physics, Shutter Speed Fixes & Frame Rates (India / 50 Hz)

## Question 1: How do 1/50s and 1/100s shutter speeds fix flicker in India's 50 Hz power?
* **The Core Rule:** Matching your camera's shutter speed to **1/50s** or **1/100s** synchronizes the camera sensor with the **100 Hz pulsing cycle** of Indian AC-powered lights, eliminating flickering and dark horizontal banding.
* **The Physics (50 Hz AC = 100 Hz Light Pulse):**
  * In India, electrical grids supply Alternating Current (AC) at **50 Hz**, meaning the electrical current reverses direction 50 times per second.
  * Because an artificial bulb lights up on **both** the positive and negative peaks of each electrical wave, lights actually pulse (dim and brighten) **100 times per second (100 Hz)**.
* **Why Flicker & Banding Happen:**
  * **Out-of-Sync Exposure:** If your shutter speed is set to a mismatched number like **1/60s** or **1/125s**, each frame captures a different slice of the light's brightness cycle—some frames catch peak brightness while others catch the dim dip.
  * **Rolling Shutter Banding:** Most modern digital cameras scan the image sensor line-by-line from top to bottom rather than all at once. When a light pulses mid-scan, dark horizontal bars ("banding") scroll across your photo or video.
* **How the 1/50s and 1/100s Fix Works:**
  * **1/100s (Exact 1-Cycle Match):** Since the light pulses 100 times a second, each full dim-to-bright cycle takes exactly **1/100th of a second**. Setting your shutter to **1/100s** ensures every frame and every line of the sensor captures one complete, identical light cycle, giving uniform brightness.
  * **1/50s (Exact 2-Cycle Match):** A shutter speed of **1/50s** stays open long enough to capture **two complete light pulses** per frame. Because the total amount of light captured in every single frame stays identical (and is double the brightness of 1/100s), exposure remains completely consistent.
  * **Multiples & Divisors (1/25s, 1/200s):** Keeping your shutter speed on an even multiple or fraction of the 100 Hz pulse rate—such as **1/25s** (4 complete cycles) or **1/200s** (half a cycle)—keeps exposure aligned with the wave.
* **Workaround for Cheap / Budget LEDs:**
  * Some inexpensive LED bulbs and tube lights in India use cheap drivers that flicker at irregular frequencies rather than a clean 100 Hz.
  * If **1/50s** or **1/100s** still shows slight banding under a cheap LED, turn on your camera's **Anti-Flicker / Synchro Scan** mode to fine-tune the shutter speed in tiny increments (e.g., **1/98.5s**) until the bars disappear.

### Quick Camera Settings Guide (India / 50 Hz)

| Video Frame Rate | Recommended Shutter Speed | Light Cycles Captured |
| :--- | :--- | :--- |
| **25 fps** (Standard PAL) | **1/50s** or **1/100s** | 2 cycles or 1 cycle |
| **50 fps** (Smooth / Slow-mo) | **1/100s** | 1 cycle |
| **100 fps** (High Slow-mo) | **1/100s** or **1/200s** | 1 cycle or 0.5 cycle |
| **Still Photography** | **1/100s** or **1/50s** | 1 cycle or 2 cycles |

---

## Question 2: What shutter speed should I use for 120 fps in India?
* **The Short Answer:** For **120 fps** in India (50 Hz power), set your shutter speed to **1/200s** or **1/100s** (if your camera allows a 360-degree shutter), or **switch your frame rate to 100 fps instead**.
* **Why 120 fps Clashes:** Because 120 fps is built for 60 Hz regions (like the US / NTSC), it does not divide evenly into India's 100 Hz light pulse cycle.
* **1. Best Shutter Speeds at 120 fps:**
  * **1/200s (Best Option):** Keeps your shutter speed aligned with half of a 100 Hz light pulse while giving you crisp motion blur for slow-motion video. *(Caveat: On some cameras, you may still see a very faint, slow brightness wave because 120 fps doesn't divide evenly into 100 Hz).*
  * **1/100s (Zero Flicker, More Blur):** If your camera lets you use a shutter speed slower than your frame rate (360-degree shutter, found on some Sony, Canon, or cinema cameras), **1/100s** captures one full light cycle per frame and completely removes flicker, though fast movement will look slightly blurred.
* **2. The Better Alternative — Switch to 100 fps (PAL):**
  * Change your camera's video system from **NTSC to PAL** to unlock **100 fps**.
  * Pair **100 fps** with **1/100s** or **1/200s**. Because 100 fps matches India's 100 Hz light cycle 1:1, it eliminates flicker 100% while still giving you smooth 4x slow-motion (when played back at 25 fps).

### 120 fps vs. 100 fps Comparison Table (India)

| Frame Rate | Best Shutter Speed | Flicker Result in India |
| :--- | :--- | :--- |
| **120 fps** (NTSC) | **1/200s** | Minimizes banding, slight brightness pulse possible |
| **120 fps** (NTSC) | **1/100s** | Zero flicker (if camera allows shutter < fps) |
| **100 fps** (PAL) | **1/100s** or **1/200s** | **Completely flicker-free** (Recommended) |


# PART 2: Low-Light Photo, Video & Slow-Motion Settings (India / 50 Hz)

## Question 3: For low-light photos and video, is a lower f-value with a 1/50s shutter speed best?
* **The Short Answer:** **Yes**—using your lowest f-number (widest aperture) paired with a **1/50s** shutter speed is the best low-light baseline for both photos and video in India.
* **1. Why This Combination Works for Low Light:**
  * **Lowest f-number (e.g., f/1.4, f/1.8, f/2.8):** Opens the lens iris wide to let in the maximum amount of light without forcing you to push your ISO too high (keeping images clean and free of digital grain/noise).
  * **1/50s Shutter Speed:** Lets in **twice as much light** as 1/100s while still capturing exactly two full 100 Hz light cycles, keeping artificial lights completely flicker-free.
* **2. Photo vs. Video at 1/50s:**
  * **For Video (24 fps or 25 fps):** **1/50s** is the gold standard. It gives natural, cinematic motion blur, maximum light intake, and zero indoor flicker.
  * **For Photos (Still Subjects):** **1/50s** works great for portraits, indoor rooms, and stationary subjects—just hold the camera steady (or use lens/in-body image stabilization) so hand shake doesn't blur the image.
* **3. The Only Catch — Moving Subjects in Photos:**
  * **Problem:** If you photograph someone walking, dancing, or moving quickly in low light, **1/50s will cause motion blur**.
  * **The Fix:** Bump your shutter speed up to **1/100s** (the next flicker-free step in India) to freeze movement, and raise your **ISO** slightly to compensate for the darker exposure.

### Low-Light Photo & Video Reference Table

| Low-Light Scenario | Aperture (f-value) | Shutter Speed | ISO |
| :--- | :--- | :--- | :--- |
| **Video (24/25 fps)** | Lowest (e.g., f/1.8) | **1/50s** | Adjust for brightness |
| **Photo (Still Subject)** | Lowest (e.g., f/1.8) | **1/50s** | Adjust for brightness |
| **Photo (Moving Subject)** | Lowest (e.g., f/1.8) | **1/100s** | Raise slightly to brighten |

---

## Question 4: For slow-motion video in low light, should I use a lower f-value with 1/100s for 50 fps and 1/200s for 100 fps?
* **The Short Answer:** **Yes, exact match.** For slow-motion video in low light, use your lowest f-number, set **50 fps to 1/100s**, and set **100 fps to 1/200s**.
* **Why This Works:** This follows the **180-degree shutter rule** (`Shutter Speed = 1 / (2 × FPS)`) while staying completely synced to India's 50 Hz / 100 Hz power grid.
* **Two Critical Low-Light Slow-Motion Rules:**
  * **Stick to 50 fps when it's very dark:** Because 100 fps forces a faster shutter speed (1/200s), your camera sensor receives **half as much light per frame**, forcing a higher ISO and adding heavy grain/noise. Unless you strictly need 4x slow-motion, **50 fps at 1/100s** will look much cleaner at night or indoors.
  * **Watch your focus at low f-numbers:** Shooting wide open (like **f/1.4** or **f/1.8**) creates a very shallow depth of field (thin focus plane), so make sure your camera's autofocus is locked onto your subject's face/eyes before hitting record.

### Low-Light Slow-Motion Formula Table

| Frame Rate | Shutter Speed | Aperture (f-value) | Low-Light Tip |
| :--- | :--- | :--- | :--- |
| **50 fps** (2x slow-mo) | **1/100s** | Lowest (e.g., f/1.8) | **Best for low light**—lets in twice as much light as 100 fps |
| **100 fps** (4x slow-mo) | **1/200s** | Lowest (e.g., f/1.8) | Darker image—you will need to raise your **ISO** higher |



# PART 3: Bright Sunlight Settings, ISO & ND Filters

## Question 5: In bright outdoor sunlight, what f-value, shutter speed, and fps should I use for photos and video?
* **The Sunlight Rule:** Natural sunlight **does not flicker** like indoor AC lights, giving you total freedom over shutter speed in photos, while video still relies on the **180-degree shutter rule** (shutter speed = double your fps) to keep motion smooth and natural.
* **Base ISO:** Always lock your ISO to its lowest base value (**usually ISO 100**) for maximum sharpness and zero digital noise.
* **1. Bright Sunlight — Video Settings:**
  * **Frame Rate & Shutter Speed:**
    * **Normal Video:** **25 fps** with **1/50s** shutter speed.
    * **Slow-Motion Video:** **50 fps** with **1/100s** shutter speed (or **100 fps** at **1/200s**).
  * **Aperture (f-number) & Brightness Control:**
    * **Without an ND Filter:** Because 1/50s or 1/100s lets in a huge amount of light, bright sun will overexpose (blow out / turn white) your video at low f-numbers. Close your aperture down to **f/8, f/11, or f/16** at **ISO 100** to bring brightness down.
    * **With an ND Filter (Best for Blurry Backgrounds):** If you want a creamy, blurred background (bokeh) in bright sun at **f/1.8 or f/2.8**, screw a **Neutral Density (ND) filter** (like an **ND16** or **ND32**) onto your lens so you can keep your shutter locked at **1/50s** or **1/100s**.
* **2. Bright Sunlight — Photo Settings:**
  * **Portraits (Blurred Background):**
    * **Aperture:** **f/1.8 to f/2.8**
    * **Shutter Speed:** Very fast—**1/1000s to 1/4000s** (needed to cut down harsh sunlight when your lens is wide open).
  * **Landscapes, Street & Groups (Everything Sharp):**
    * **Aperture:** **f/8 to f/11** (the sharpest optical "sweet spot" for most lenses).
    * **Shutter Speed:** **1/250s to 1/1000s** (plenty fast to freeze all movement).
* **3. Smartphone Camera Caveat:**
  * Most smartphones have a fixed wide aperture (usually around **f/1.8**) and cannot physically close down to f/8 or f/16.
  * In bright sun on a phone, either use a **clip-on ND filter** for video (to keep 1/50s) or let the phone's shutter speed automatically increase (e.g., **1/500s–1/2000s**), since sunlight has zero flicker.

### Bright Sunlight Master Cheat Sheet (ISO 100)

| Shooting Mode | Frame Rate | Shutter Speed | Aperture (f-value) | Extra Gear |
| :--- | :--- | :--- | :--- | :--- |
| **Normal Video** (No ND filter) | **25 fps** | **1/50s** | **f/8 – f/16** | None |
| **Normal Video** (With ND filter) | **25 fps** | **1/50s** | **f/1.8 – f/2.8** | **ND16 / ND32 Filter** |
| **Slow-Mo Video** | **50 fps** | **1/100s** | **f/5.6 – f/11** | Optional ND8 / ND16 |
| **Portrait Photo** (Blurry BG) | — | **1/1000s – 1/4000s** | **f/1.8 – f/2.8** | None |
| **Landscape / Group Photo** | — | **1/250s – 1/1000s** | **f/8 – f/11** | None |

---

## Question 6: What are ISO and ND filters?
* **The Exposure Triangle:** Together with **Aperture (f-number)** and **Shutter Speed**, **ISO** forms the "Exposure Triangle" that controls how bright or dark your photo or video looks.

### 1. What is ISO? (Digital Sensor Brightness Boost)
* **How It Works:** ISO controls how sensitive your camera sensor is to light.
* **Low ISO (e.g., ISO 100 or 200):** Gives you the cleanest, sharpest, highest-quality image. Always use in **bright sunlight**.
* **High ISO (e.g., ISO 1600, 3200, 6400+):** Artificially brightens a dark scene when you can't open your lens wider or slow down your shutter speed any further. Use in **low light / night**.
* **The Trade-off:** Raising ISO too high adds digital **grain (noise)** and makes colors look muddy. Always keep ISO as low as your lighting allows.

### 2. What is an ND Filter? ("Sunglasses for Your Camera Lens")
* **How It Works:** An **ND (Neutral Density) filter** is a dark, tinted glass filter that screws onto the front of a camera lens (or clips onto a phone) to block excess light from entering—without altering image colors.
* **Why You Need It for Video in Bright Sun:**
  * In video, you want to lock your shutter speed to **1/50s** (at 25 fps) for smooth motion.
  * If you also want a blurry background (**f/1.8**) in bright Indian sunlight, way too much light hits the sensor and turns your video completely white (overexposed).
  * Putting an **ND filter** on the lens blocks that extra sunlight so you can keep **f/1.8**, **1/50s**, and **ISO 100** in broad daylight.
* **ND Numbers (Darkness Strengths):**
  * **ND4 / ND8:** Light tint—good for cloudy days, shade, or golden hour.
  * **ND16 / ND32:** Medium-dark tint—best for bright daytime sunlight.
  * **ND64+:** Very dark tint—used for harsh midday sun or long-exposure waterfall/light-trail photography.
  * **Variable ND (VND) Filter:** Lets you twist the front glass ring to adjust darkness smoothly (e.g., **ND2 to ND400**) on the fly without swapping filters.

### Master Reference: When to Use ISO vs. ND Filters

| Lighting Situation | ISO Setting | Need an ND Filter? |
| :--- | :--- | :--- |
| **Bright Sunlight** (Video at f/1.8, 1/50s) | **ISO 100** (Lowest) | **Yes** (ND16 or ND32) |
| **Bright Sunlight** (Photos) | **ISO 100** (Lowest) | **No** (Just use a fast shutter like 1/2000s) |
| **Indoors / Evening** | **ISO 400 – 1600** | **No** (You need all the light you can get) |
| **Dark Night / Low Light** | **ISO 1600 – 6400+** | **No** (Never use an ND filter in the dark) |



# PART 4: PAL (50 Hz) Standard, Flicker Fixes, Frame Rates & Multi-Camera Sync (India)

---

## 1. What is PAL (50 Hz) vs. NTSC (60 Hz)?
**PAL (50 Hz)** is the video and electricity standard used in **India, Europe, the UK, Australia, and the Middle East**, where electrical power pulses **50 times per second (50 Hz)** and cameras record video at **25fps, 50fps, or 100fps** (divisible by 50) so indoor lights never flicker on camera.

Every professional camera has a menu setting asking you to choose between **PAL** and **NTSC**, because different countries run their power grids at different frequencies:

| Video Standard | Countries Where Used | Power Grid Frequency | Camera Frame Rates (FPS) | Matching Shutter Speeds |
| :--- | :--- | :--- | :--- | :--- |
| **PAL (50 Hz)** | India, UK, Europe, Australia, Middle East | **50 Hz** (lights pulse 100x/sec) | **25fps, 50fps, 100fps** | **1/50s, 1/100s, 1/200s** |
| **NTSC (60 Hz)** | USA, Canada, Japan, South Korea | **60 Hz** (lights pulse 120x/sec) | **24fps, 30fps (29.97), 60fps, 120fps** | **1/50s, 1/60s, 1/120s** |

### Why PAL (50 Hz) Matters for Shoots in India
1. **Prevents Rolling Black Flicker Bars:** Because wedding halls, mandaps, and homes in India run on 50 Hz electricity, indoor LED lights flicker 100 times per second. Setting cameras to **PAL (25fps / 50fps)** with **1/50s or 1/100s** shutter speed syncs the camera with India's power grid so the video stays clean.
2. **Fixes Factory-Default NTSC Mismatches (29.970 FPS):** Cameras imported or reset to factory defaults often boot up in **NTSC (30fps / 29.97fps)**. Leaving a second camera in NTSC causes severe frame rate mismatches against a main cinema camera shooting in PAL (25fps). Switching all cameras to **PAL** locks them to **25fps / 50fps**.

---

## 2. How 1/50s and 1/100s Shutter Speeds Fix Flicker in India's 50 Hz Power
* **The Core Rule:** Matching your camera's shutter speed to **1/50s** or **1/100s** synchronizes the camera sensor with the **100 Hz pulsing cycle** of Indian AC-powered lights, eliminating flickering and dark horizontal banding.
* **The Physics (50 Hz AC = 100 Hz Light Pulse):**
  * In India, electrical grids supply Alternating Current (AC) at **50 Hz**, meaning the electrical current reverses direction 50 times per second.
  * Because an artificial bulb lights up on **both** the positive and negative peaks of each electrical wave, lights actually pulse (dim and brighten) **100 times per second (100 Hz)**.
* **Why Flicker & Banding Happen:**
  * **Out-of-Sync Exposure:** If your shutter speed is set to a mismatched number like **1/60s** or **1/125s**, each frame captures a different slice of the light's brightness cycle—some frames catch peak brightness while others catch the dim dip.
  * **Rolling Shutter Banding:** Most modern digital cameras scan the image sensor line-by-line from top to bottom rather than all at once. When a light pulses mid-scan, dark horizontal bars ("banding") scroll across your photo or video.
* **How the 1/50s and 1/100s Fix Works:**
  * **1/100s (Exact 1-Cycle Match):** Since the light pulses 100 times a second, each full dim-to-bright cycle takes exactly **1/100th of a second**. Setting your shutter to **1/100s** ensures every frame and every line of the sensor captures one complete, identical light cycle, giving uniform brightness.
  * **1/50s (Exact 2-Cycle Match):** A shutter speed of **1/50s** stays open long enough to capture **two complete light pulses** per frame. Because the total amount of light captured in every single frame stays identical (and is double the brightness of 1/100s), exposure remains completely consistent.
  * **Multiples & Divisors (1/25s, 1/200s):** Keeping your shutter speed on an even multiple or fraction of the 100 Hz pulse rate—such as **1/25s** (4 complete cycles) or **1/200s** (half a cycle)—keeps exposure aligned with the wave.
* **Workaround for Cheap / Budget LEDs:**
  * Some inexpensive LED bulbs and tube lights in India use cheap drivers that flicker at irregular frequencies rather than a clean 100 Hz.
  * If **1/50s** or **1/100s** still shows slight banding under a cheap LED, turn on your camera's **Anti-Flicker / Synchro Scan** mode to fine-tune the shutter speed in tiny increments (e.g., **1/98.5s**) until the bars disappear.

### Quick Camera Settings Guide (India / 50 Hz)

| Video Frame Rate | Recommended Shutter Speed | Light Cycles Captured |
| :--- | :--- | :--- |
| **25 fps** (Standard PAL) | **1/50s** or **1/100s** | 2 cycles or 1 cycle |
| **50 fps** (Smooth / Slow-mo) | **1/100s** | 1 cycle |
| **100 fps** (High Slow-mo) | **1/100s** or **1/200s** | 1 cycle or 0.5 cycle |
| **Still Photography** | **1/100s** or **1/50s** | 1 cycle or 2 cycles |

---

## 3. What Shutter Speed to Use for 120 fps in India
* **The Short Answer:** For **120 fps** in India (50 Hz power), set your shutter speed to **1/200s** or **1/100s** (if your camera allows a 360-degree shutter), or **switch your frame rate to 100 fps instead**.
* **Why 120 fps Clashes:** Because 120 fps is built for 60 Hz regions (like the US / NTSC), it does not divide evenly into India's 100 Hz light pulse cycle.
* **Best Shutter Speeds at 120 fps:**
  * **1/200s (Best Option):** Keeps your shutter speed aligned with half of a 100 Hz light pulse while giving you crisp motion blur for slow-motion video. *(Caveat: On some cameras, you may still see a very faint, slow brightness wave because 120 fps doesn't divide evenly into 100 Hz).*
  * **1/100s (Zero Flicker, More Blur):** If your camera lets you use a shutter speed slower than your frame rate (360-degree shutter, found on some Sony, Canon, or cinema cameras), **1/100s** captures one full light cycle per frame and completely removes flicker, though fast movement will look slightly blurred.
* **The Better Alternative — Switch to 100 fps (PAL):**
  * Change your camera's video system from **NTSC to PAL** to unlock **100 fps**.
  * Pair **100 fps** with **1/100s** or **1/200s**. Because 100 fps matches India's 100 Hz light cycle 1:1, it eliminates flicker 100% while still giving you smooth 4x slow-motion (when played back at 25 fps).

### 120 fps vs. 100 fps Comparison Table (India)

| Frame Rate | Best Shutter Speed | Flicker Result in India |
| :--- | :--- | :--- |
| **120 fps** (NTSC) | **1/200s** | Minimizes banding, slight brightness pulse possible |
| **120 fps** (NTSC) | **1/100s** | Zero flicker (if camera allows shutter < fps) |
| **100 fps** (PAL) | **1/100s** or **1/200s** | **Completely flicker-free** (Recommended) |

---

## 4. Multi-Camera Frame Rate Mistakes & Editor Timeline Mistakes (Root Cause Breakdown)
When a photography team uses two or more cameras without syncing their menu settings beforehand, each camera records in a different frame rate—and the editor ends up exporting videos at whatever random timeline setting they opened that day:

### Mistake 1: Unsynced Camera Frame Rates on Set
* **Main Cinema Camera (e.g., Sony FX3):** Set properly to **PAL (25fps / 100fps conformed to 25p)**.
* **Second Camera (Traditional / Stage Video Camera):** Left at factory-default **NTSC (29.970 FPS / 30fps)**.
* **Result:** Mixing 25fps and 29.970fps footage locks full-length event edits to **29.970 FPS**, causing frame drops, stutter, and audio drift.

### Mistake 2: Dropping 25fps Footage into a 24.000 FPS Editor Timeline
* **What Happens:** Dropping 25fps cinema camera clips onto a **24.000 FPS** timeline forces the editing software to drop **1 frame every second**.
* **Result:** Subtle micro-stutter and jitter on panning shots and gimbal movements.

### Mistake 3: Exporting Normal-Speed Video at 50.000 FPS
* **What Happens:** Exporting an entire normal-speed event edit at **50.000 FPS** instead of **25.000 FPS** removes natural cinematic motion blur.
* **Result:** Normal walking and talking gets an artificial "TV news / soap opera" look, increases file size, and makes **older Smart TVs refuse to play the file over USB**.

---

## 5. How to Match Different Camera Brands (Sony, Canon, Nikon, DJI)
If the team uses different camera brands (for example, a **Sony FX3** alongside a **Canon**, **Nikon**, or **DJI drone**), they can match seamlessly in editing by following these rules:

* **Log Profiles Speak the Same Language:** Even though Sony calls its Log profile **S-Log3**, Canon calls it **C-Log**, Nikon calls it **N-Log**, and DJI calls it **D-Log**, modern editing software like **DaVinci Resolve Studio** has a built-in **Color Space Transform (CST)** tool. With two clicks, the editor converts both cameras into the exact same **Rec. 709** color space so skin tones and silk saree/outfit colors match across every cut.
* **The Real Culprit Behind Color Mismatches:** Colors usually clash between two cameras not because of the camera brand, but because one cameraman left **White Balance on Auto** while the other set it manually—or one camera shot in **Log** while the second camera shot in standard **Rec. 709**.

### Three Mandatory Rules for Mixed-Brand Multi-Camera Shoots
1. **Same Frame Rate System:** Lock every camera and drone to **PAL (50 Hz) — 25fps / 50fps** (never 24fps or 30fps/29.97fps mixing).
2. **Matching Picture Profile Type:** Either all highlight cameras in **Log** (`S-Log3` / `C-Log` / `N-Log` / `D-Log`), or all traditional stage cameras in **Rec. 709**.
3. **Locked Manual White Balance (Kelvin):** Every cameraman sets the **exact same Kelvin temperature** (e.g., `4200K` or `5200K`) instead of Auto White Balance so skin tones don't shift warm-to-cool when cutting between Camera 1 and Camera 2.

---

## 6. Pre-Shoot & Editor Lock Rules (Copy-Paste Clause)
* **On-Set Lock:** Verify **PAL (50 Hz)**, **25fps / 50fps**, matching Log/Rec. 709 profiles, and identical **manual Kelvin White Balance** across every camera and drone before rolling.

