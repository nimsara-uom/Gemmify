# True-Color Engine — Master Engineering & Product Plan

> **Core Philosophy:** Prove the optical and color-calibration science first. Let real-world experiments dictate hardware and UX decisions, and only lock into a final product or business model once the core engine delivers repeatable, mathematically honest color across different smartphones and lighting conditions.

---

## 1. The Problem & North Star

### Why Smartphone Photos Lie
In color-critical fields—especially the **colored gemstone trade** (sapphires, rubies, emeralds, spinels)—subtle shifts in hue, tone, or saturation can swing value by 50% to 80%. Yet modern smartphones are designed to make photos look *pleasing*, not *accurate*:
1. **Non-linear local HDR & tone mapping:** Phone JPEGs brighten shadows, compress highlights, and boost saturation differently depending on scene content.
2. **Sensor & ISP bias:** An iPhone, Samsung, and Xiaomi shooting the exact same object under the exact same lamp will produce three noticeably different colors.
3. **Illuminant distortion:** Warm indoor LEDs, fluorescent shop tubes, and overcast daylight have completely different spectral power distributions (SPDs).
4. **3D optical noise:** Glossy and faceted objects (like gemstones) exhibit bright white specular reflections (glare), dark internal shadows (extinction), and washed-out light leakage (windowing) that distort simple average-color measurements.
5. **Screen-side drift:** Even a perfectly calibrated photo looks wrong when viewed on an OLED phone running "Vivid" mode, True Tone, Eye Comfort Shield, or after WhatsApp strips its ICC color profile.

### The North Star
Build a **pocketable, smartphone-based True-Color Engine** that:
- Takes a **RAW/DNG** (or JPEG fallback) photo of an object placed next to a compact matte reference target.
- Mathematically strips out camera bias and ambient lighting tint in **linear light space**.
- Isolates the subject, filters out specular glare and dark extinction, and outputs:
  1. A **standardized D65 sRGB image**.
  2. **Objective, device-independent CIELAB coordinates** ($L^*, a^*, b^*, C^*, h^\circ$).
  3. A **Calibration Accuracy Score** ($\Delta E_{2000}$) proving the lighting and fit are trustworthy.

---

## 2. System Architecture

```text
[ Smartphone Capture (RAW/DNG preferred, JPEG fallback) ]
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│ 1. Ingestion & Linearization                           │
│    - RAW/DNG -> 16-bit linear float32 RGB (rawpy)      │
│    - JPEG    -> Inverse sRGB gamma curve (colour)      │
└────────────────────────────────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│ 2. Reference Target Detection & Sampling               │
│    - Auto-detect ColorChecker24 (cv2.mcc) OR           │
│      Custom ArUco Marker Strip (cv2.aruco)             │
│    - Perspective-warp flat -> sample inner 40% patches │
│    - Quality check: reject clipped whites / heavy glare│
└────────────────────────────────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│ 3. Color Correction & Validation (Linear RGB)          │
│    - Map measured patches -> D65 ground truth          │
│    - Models: 3x3 CCM / Root-Polynomial (deg 2 & 3)     │
│    - Compute per-patch & mean Delta-E 2000             │
└────────────────────────────────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│ 4. Subject Isolation & 3D Optical Filtering            │
│    - Segment stone/object (ROI + GrabCut / SAM)        │
│    - Mask specular glare (high L*, low C*)             │
│    - Mask dark extinction (very low L*)                │
│    - Compute median L*a*b*, Chroma, Hue & Color Map    │
└────────────────────────────────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│ 5. Standardized Outputs                                │
│    - Calibrated D65 sRGB PNG (embedded ICC profile)    │
│    - JSON Color Report (L*a*b*, C*, h, Delta-E 2000)   │
│    - Optional: Dimension measurement (mm via ArUco)    │
└────────────────────────────────────────────────────────┘
```

### Recommended Project Folder Structure
```text
true-color-engine/
├── data/
│   ├── raw_dataset/          # Multi-phone, multi-light test captures (.dng, .jpg)
│   ├── reference_targets/    # Ground-truth D65 JSON/CSV tables for cards
│   └── outputs/              # Calibrated images, error heatmaps, JSON reports
├── src/
│   ├── loader.py             # RAW/DNG (rawpy) & JPEG linearization
│   ├── detector.py           # cv2.mcc + custom ArUco card detection & sampling
│   ├── calibrator.py         # CCM, Root-Polynomial, Thin-Plate Spline, Delta-E
│   ├── gem_analyzer.py       # Segmentation, specular/extinction masking, CIELAB
│   └── target_generator.py   # Printable ArUco + color strip + mm ruler generator
├── benchmarks/
│   └── run_benchmark.py      # Cross-phone & cross-light accuracy test suite
├── app/
│   └── workbench.py          # Local Streamlit diagnostic UI
├── requirements.txt
└── full_plan.md
```

---

## 3. Phased Engineering Roadmap

Each phase is gated by a concrete **Pass/Fail Check** so we never build UI or business layers on top of shaky math.

### Phase 1: Test Bench, Linearization & Color Math (Weeks 1–2 | ~15 hrs)
**Objective:** Prove that different phones shooting the same samples under different lights converge to the same calibrated color.

* **Tasks:**
  1. Set up Python environment (`opencv-contrib-python`, `colour-science`, `rawpy`, `numpy`, `scipy`).
  2. Create a printable matte ArUco test strip for immediate detection testing, and acquire a physical matte **Calibrite ColorChecker Classic Nano** (or Passport) for lab-grade ground truth.
  3. Capture a structured **Phase 1 Benchmark Dataset**:
     - 5 to 10 colored samples (include tricky hues: deep royal blue, vivid pink/ruby, pastel/padparadscha, emerald green).
     - 2 to 3 different phones (e.g., iPhone, Samsung, Xiaomi).
     - 2 to 3 lighting setups (open daylight shade, warm indoor LED, overhead fluorescent/shop light).
     - Both **RAW/DNG** and **JPEG** for every shot to quantify the exact JPEG tone-mapping penalty.
  4. Build `loader.py`, `detector.py`, and `calibrator.py`.
  5. Add **automated shot-hygiene checks**: detect clipped/overexposed white patches (values $> 0.98$), severe uneven lighting gradients across the card, and specular glare on the matte swatches.
  6. Run `run_benchmark.py` comparing:
     - $3 \times 3$ Linear Color Correction Matrix (CCM)
     - Finlayson (2015) Root-Polynomial Regression (degree 2 and degree 3)
     - Vandermonde / Thin-Plate Spline (check for overfitting on out-of-gamut colors)
* **Pass Gate:**
  - Mean calibration error $\Delta E_{2000} < 2.5$ on RAW/DNG captures under diffused daylight and decent LEDs.
  - Cross-phone agreement (same stone shot on two different phones) within $\Delta E_{2000} < 3.0$.

---

### Phase 2: 3D Optics, Glare Masking & Local Workbench (Weeks 3–4 | ~12–15 hrs)
**Objective:** Move from flat 2D color patches to glossy, faceted 3D objects, and build a fast visual tool to inspect results.

* **Tasks:**
  1. Build `gem_analyzer.py` to isolate the subject cleanly (interactive bounding box + GrabCut; evaluate lightweight segmentation models if needed).
  2. Implement **3D Optical Filtering** in CIELAB space:
     - **Specular glare mask:** Exclude pixels with high lightness ($L^* > 88$) and low chroma ($C^* < 12$).
     - **Extinction mask:** Exclude dead-black shadow facets ($L^* < 8$).
     - **Windowing awareness:** Track the distribution of lightness/chroma rather than relying solely on a single mean/median.
  3. Output both **single summary coordinates** (median $L^*, a^*, b^*, C^*, h^\circ$) and a **body-color distribution profile** (e.g., % primary body color, % dark extinction, % glare).
  4. Build `app/workbench.py` (local Streamlit app):
     - Drag-and-drop RAW/DNG or JPEG upload.
     - Visual overlay showing detected card corners and per-patch $\Delta E_{2000}$ heatmap.
     - Interactive stone bounding-box selector + live toggle to visualize the specular/extinction masks.
     - Side-by-side **Before vs. After** calibrated comparison + downloadable calibrated PNG and JSON report.
* **Pass Gate:**
  - Visual check: calibrated images consistently match what your naked eye sees in natural daylight across dark, glossy, and highly saturated samples.
  - Glare mask cleanly strips white facet reflections without eating into pastel or light-colored stones.

---

### Phase 3: Real-World Stress Testing & Hardware Exploration (Weeks 5–6 | Open)
**Objective:** Break the system in messy real environments and determine the minimum physical kit needed for reliable field use.

* **Tasks:**
  1. **Real-world field tests:** Test under actual desk lamps, mixed fluorescent + window light, on glossy parcel paper, and with gemstones held in tweezers.
  2. **Lighting & Spectral Limits:** Identify where software math hits a physics wall (e.g., cheap low-CRI shop bulbs missing red wavelengths). Evaluate two hardware assists:
     - **Option A (Passive/Simple):** A pocketable, high-CRI ($>95$) diffused daylight clip-on LED.
     - **Option B (Active/Experimental):** A low-cost multi-channel spectral sensor (e.g., **AS7341** 11-channel spectrometer on an ESP32/Pico) to measure ambient illuminant SPD directly.
  3. **Custom Macro Reference Card:** Design a coin-sized, ultra-matte reference card combining:
     - 4 tiny ArUco corner markers (for instant sub-pixel perspective warp).
     - 12 to 24 calibrated color & neutral gray patches.
     - A printed **millimeter scale** so a single photo extracts **both true color and exact stone dimensions** ($\text{length} \times \text{width}$ in mm).
* **Pass Gate:**
  - End-to-end capture-to-result takes under 15 seconds in a real room (not a photo studio) with repeatable results.

---

### Phase 4: Productization & Trust Layer (Week 7+ | Optional / Flexible)
**Objective:** Once Phases 1–3 are proven, package the engine into a remarkable user-facing product.

* **Core Capabilities to Unlock:**
  1. **Anti-Tamper Cloud Pipeline (FastAPI):** Direct RAW/DNG ingestion on the server so images cannot be secretly edited in Lightroom/Photoshop before calibration.
  2. **Screen-Proof "Digital Color Passport" Viewer:**
     - Hosted web link (bypassing WhatsApp compression and ICC profile stripping).
     - Embedded sRGB / Display-P3 color management tags.
     - Live **D65 Neutral Gray Check Bar** next to the stone (immediately exposes if the buyer's phone has Night Shift, True Tone, or Eye Comfort Shield enabled).
     - Objective $L^*a^*b^*$ + Hue/Tone/Saturation readouts + side-by-side comparison against reference master stones.
  3. **Multi-Light Color-Change Mode:** Capture the same stone under daylight (D65) and incandescent/warm light (Illuminant A) to quantify color-change stones (e.g., Alexandrite, color-change sapphire).

---

## 4. Key Technical & Mathematical Specifications

| Component | Standard / Method | Rationale |
| :--- | :--- | :--- |
| **Color Space (Working)** | Linear floating-point RGB (`float32`, $[0, 1]$) | Camera sensors respond linearly to photons; fitting matrices on gamma-encoded sRGB introduces severe hue errors. |
| **Reference Ground Truth** | ColorChecker24 (Post-Nov 2014) adapted to D65 via **Bradford** transform | Industry-standard daylight reference matching sRGB and gemological daylight grading norms. |
| **Primary Regression** | **Finlayson (2015) Root-Polynomial** (`degree=2`) | Exposure-invariant (unlike standard polynomials) and handles non-linear camera spectral sensitivities better than a $3 \times 3$ matrix. |
| **Accuracy Metric** | **CIEDE2000** ($\Delta E_{2000}$) | Perceptually uniform distance metric; $\Delta E_{2000} < 1.0$ is virtually invisible, $< 2.5$ is strong for smartphone calibration. |
| **Output Coordinates** | **CIELAB** ($L^*, a^*, b^*$) & **CIELCh** ($L^*, C^*, h^\circ$) | Device-independent 3D color space; maps cleanly to gemological **Tone** ($L^*$), **Saturation** ($C^*$), and **Hue** ($h^\circ$). |

---

## 5. Risk Register & Failure Modes

| Risk / Failure Mode | Why It Happens | Mitigation |
| :--- | :--- | :--- |
| **Low-CRI Shop Lighting** | Cheap LEDs/fluorescents lack specific wavelengths (often deep red or cyan); missing light cannot be invented by math. | Flag high $\Delta E_{2000}$ automatically; recommend open shade or pair with a $95+$ CRI pocket light. |
| **Glossy Card Reflections** | Specular glare on the reference card washes out patch readings and ruins the regression matrix. | Use strictly **matte** reference cards; tilt light at $45^\circ$; add automated patch-variance glare detection. |
| **Fluorescence (e.g., Rubies, Spinels)** | UV in daylight excites fluorescence, making a stone emit extra red light that behaves differently than passive reflection. | Document UV presence in test notes; optionally compare under UV-filtered vs. daylight lighting in Phase 3. |
| **Pleochroism** | Many colored gems show different hues depending on viewing angle. | Standardize capture orientation (table-up, perpendicular to lens) and note orientation in metadata. |
| **Overfitting the Matrix** | High-degree polynomials fit the 24 patches perfectly ($\Delta E \approx 0$) but explode on vivid, out-of-gamut gemstones. | Default to **degree 2 Root-Polynomial**; always validate using leave-one-out cross-validation or out-of-sample test colors. |
| **Buyer Screen Bias (OLED)** | Vivid mode, True Tone, and WhatsApp compression alter calibrated images on the viewer's device. | Serve via dedicated web viewer with ICC profiles, neutral-gray check bar, and numeric CIELAB readouts. |

---

## 6. Future Product & Business Paths (Keep Open Until Phase 3 Passes)

Once the True-Color Engine is proven, three distinct directions become viable:
1. **B2B Gem Trade Platform (Hardware + SaaS):** Sell a sleek pocket kit (calibrated matte ArUco + mm card + high-CRI clip-on light) bundled with a monthly subscription for unlimited tamper-proof **Digital Color Passports**.
2. **Verification API for Marketplaces:** License the calibration and verification engine to online gem/jewelry marketplaces and auction houses to standardize seller listings.
3. **General-Purpose True-Color Utility:** Expand beyond gems into dentistry (shade matching), cosmetics, textiles, art restoration, and paint matching—any industry where smartphone color accuracy matters.

---

## 7. Immediate Day 1 Action Plan

1. **Create the local repo** using the folder structure in Section 2 and install `opencv-contrib-python`, `colour-science`, `rawpy`, `numpy`, and `streamlit`.
2. **Print a temporary matte ArUco reference strip** (to verify detection and perspective warping immediately) and plan to source a physical matte ColorChecker Nano/Passport for true ground-truth benchmarking.
3. **Shoot your first 10 test photos** (2 phones $\times$ 2 lights $\times$ RAW+JPEG) of 3–5 colored objects/stones.
4. **Run the Phase 1 benchmark** and inspect your first real $\Delta E_{2000}$ numbers.