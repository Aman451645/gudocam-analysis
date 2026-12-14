# Complete Technical Breakdown: GudoCam (`com.gudocam.app` v1.5.9 / Build `1591`)

> [!NOTE]
> **Analysis Scope & Verification Boundary:** Every architecture detail, tensor shape, file count, JSON schema, shader/LUT formula, and feature below was verified directly from the extracted `.ipa` bundle at `C:\Users\HP\Downloads\com.gudocam.app`. Because the main ARM64 binary (`GudoCam`) and extension (`GudoCamLockedCamera`) carry Apple App Store **FairPlay DRM** (`LC_ENCRYPTION_INFO_64 cryptid=1`), Swift machine code (`__text`) and encrypted `__TEXT.__cstring` / Swift reflection metadata cannot be disassembled statically; runtime UX flows and cloud orchestration noted below are strictly cross-verified from plaintext CoreML `.mil` graphs, `FilterCatalog.json`, `guideline-registry-v1.json`, `Localizable.strings` (1,120 keys across 12 languages), `.storekit` configs, plists, unencrypted Mach-O sections (`__DATA`, `__DATA_CONST`, `__oslogstring`, dylib imports), and `Assets.car`.

---

## 1. App Identity, Build Environment & Extension Architecture

| Property | Verified Value |
| --- | --- |
| **Bundle ID / Name** | `com.gudocam.app` · `GudoCam: AI Composition Camera` |
| **Version / Build** | `1.5.9` (`CFBundleVersion`: `1591`) · Initial release `2026-02-26T08:00:00Z` |
| **App Store ID / Developer** | `6759212077` · Developer `Seunguk Lee` (Apple Team ID `W78647GWVD`) |
| **Toolchain & SDK** | Xcode `26.6` (`DTXcode 2660`, `17F113`), iOS SDK `26.5` (`23F81a`), Min iOS `16.0` (Extension Min iOS `18.0`) |
| **UI Constraint** | Portrait-only (`UIInterfaceOrientationPortrait`), iPhone (`UIDeviceFamily: [1]`), SwiftUI + UIKit + Metal |
| **App Extension** | `Extensions/GudoCamLockedCamera.appex` (`com.gudocam.app.LockedCamera`, point `com.apple.securecapture`) |
| **App Intents** | `GudoCamCaptureIntent` (`com.apple.link.systemProtocol.CameraCapture` for iOS 18 Lock Screen / Action Button / Camera Control) |
| **Localizations (12)** | `en`, `ko`, `ja`, `zh`, `zh-Hant-TW`, `de`, `es`, `fr`, `it`, `pt-BR`, `th`, `vi` |

### Lock Screen & Hardware Integration (`GudoCamLockedCamera.appex` + Main App)
- Implements iOS 18 `LockedCameraCapture` (`LockedCameraCaptureSession`, `LockedCameraCaptureUIScene`, `NSUserActivityTypeLockedCameraCapture`) and SwiftUI `_AVKit_SwiftUI.onCameraCaptureEvent` (Camera Control button events on supported iPhones).
- Main camera supports `AVCaptureDeviceTypeBuiltInWideAngleCamera`, `BuiltInDualWideCamera`, and `BuiltInTripleCamera`.
- Supports 3 primary capture modes in `en.lproj/Localizable.strings`: **Auto** (including Live Photo with audio + motion capture via `AVFoundation`), **Portrait**, and **Video** (with `_AVMutableVideoComposition` processing and optional date/time stamps).

---

## 2. Complete Bundle File Inventory (`210` Files · `101,975,833` Bytes / ~`97.25 MB`)

| File / Directory | Size | Role |
| --- | --- | --- |
| `Payload/GudoCam.app/CompositionModel.mlmodelc/` | **47.13 MB** | Compiled CoreML **ResNet-50** 14-class composition classifier (`weight.bin` `47,027,292 B` + `model.mil` `98,422 B` + `metadata.json` + `coremldata.bin`) |
| `Payload/GudoCam.app/Assets.car` | **27.15 MB** (`27,145,128 B`) | Compiled Apple `BOMStore` asset catalog (app icons, filter preview assets, onboarding sample photos [`onboarding_alpine_town_lane`, `onboarding_coastal_milky_way`, `onboarding_night_skateboarder`, etc.], tier vector badges [`tier_bronze.pdf`..`tier_maestro.pdf`], UI glyphs) |
| `Payload/GudoCam.app/GudoCam` | **13.65 MB** (`13,650,688 B`) | Main ARM64 Mach-O executable (`96` load commands, `76` linked dylibs; FairPlay encrypted `[16,384..11,747,328)`) |
| `Payload/GudoCam.app/YOLOv8n.mlmodelc/` | **6.51 MB** | Compiled CoreML pipeline (`model0`: Ultralytics YOLOv8n FP16 `6,362,976 B` weights + `140,670 B` MIL; `model1`: CoreML NMS `1,035 B`) |
| `Payload/GudoCam.app/Frameworks/` | **5.16 MB** | `FBSDKCoreKit.framework` (`4.27 MB`), `FBAEMKit.framework` (`634 KB`), `FBSDKCoreKit_Basics.framework` (`173 KB`), `GoogleMobileAds.framework` v12.14.0 (`46.5 KB`), `UserMessagingPlatform.framework` v3.1.0 (`43.7 KB`) |
| `Payload/GudoCam.app/*.lproj/` | **~1.56 MB** | `Localizable.strings` (`1,120` keys per primary locale) + `InfoPlist.strings` across 12 languages |
| `Payload/GudoCam.app/Extensions/GudoCamLockedCamera.appex/` | **~445 KB** | iOS 18 Locked Camera capture extension binary (`318,912 B`), `Assets.car`, `extract.actionsdata`, `en.lproj` (`1,120` strings), `SC_Info/` |
| `Payload/GudoCam.app/FilterCatalog.json` | **21.4 KB** (`21,370 B`) | Complete mathematical spec & parameters for all 14 LUT filters (`catalog_version: "2026-10-28.2"`) |
| `Payload/GudoCam.app/guideline-registry-v1.json` | **9.8 KB** (`9,787 B`) | Canonical 31-guideline registry across 5 groups with turn/mirror/legacy flags |
| `Payload/GudoCam.app/*.storekit` & `OnboardingFixtureProducts.json` | **~29.7 KB** | StoreKit 2 definitions for US (`GudoCam.storekit`), Korea (`GudoCam-Korea.storekit`), and onboarding fixtures |
| `Payload/GudoCam.app/SC_Info/` (+ sub-bundle `SC_Info/`) | **~420 KB** | Apple FairPlay DRM `.supp`/`.supf`/`.supx` + `Manifest.plist` |
| `Payload/GudoCam.app/GoogleService-Info.plist`, `Info.plist`, `PrivacyInfo.xcprivacy`, Firebase/Google SDK bundles, `iTunesMetadata.plist`, `META-INF/` | **~85 KB** | Firebase project config (`gudocam`), SKAdNetwork (50 networks), ATT (`ep1.facebook.com`), privacy manifests, App Store metadata |

---

## 3. On-Device CoreML Vision Pipeline (Exact `model.mil` & `metadata.json` Specs)

GudoCam ships **two separate compiled CoreML models** working alongside Apple's `Vision` framework (`_VNCoreMLModel`, `_VNCoreMLRequest`, `_VNTrackObjectRequest`):

```mermaid
flowchart LR
    Cam["AVFoundation Camera Feed<br/>(Wide / DualWide / Triple)"] --> Yolo["YOLOv8n.mlmodelc (640x640 RGB)<br/>Pipeline: mlProgram FP16 + CoreML NMS"]
    Cam --> Comp["CompositionModel.mlmodelc (224x224)<br/>ResNet-50 TorchScript FP16"]
    Yolo -->|"[0.., 4] coords + [0.., 80] conf"| Tracker["Vision Object Tracker<br/>(VNTrackObjectRequest + Double-Tap Lock)"]
    Comp -->|"[1, 14] softmax probabilities"| Classifier["14-Class Composition Classifier"]
    Tracker --> HUD["Live Target Box / Alignment Ring"]
    Classifier --> HUD
```

### 3.1 Model 1: `YOLOv8n.mlmodelc` — 80-Class COCO Object Detector & Built-In NMS
- **Origin & Build:** Ultralytics `8.4.14` (`2026-02-13`, AGPL-3.0 license metadata), CoreML Spec v6, Min OS iOS `15.0`, storage precision `Float16`, compute `Mixed (Float16, Float32, Int32)`.
- **Pipeline Structure (`MLModelType_pipeline`):**
  1. **`model0` (`MLModelType_mlProgram`, `309` blobs, `6.36 MB` weights):**
     - Input: `image` (`Color 640 × 640`, RGB `[1, 3, 640, 640]`).
     - Preprocessing: Scales pixels by `1/255` (`0x1.010102p-8`) and casts to `fp16`.
     - CSP/C2f Backbone + PAN-FPN Neck + Decoupled DFL Head: `64` `conv`, `57` `silu`, `17` `concat`, `10` `split`, `8` `add`, `8` `reshape`, `3` `max_pool`, `2` `upsample_nearest_neighbor`, `1` `softmax` (across 16 DFL distribution bins), `1` `sigmoid` (across 80 class scores).
     - Box Decode inside MIL: Integrates DFL bin probabilities via `[1, 16, 1, 1]` conv (`model_22_dfl`), adds/subtracts `anchor_points` (`[1, 2, 8400]`), multiplies by strides (`8/16/32`), transposes `[1, 84, 8400]` -> `[8400, 84]`, splits into 80 class probabilities (`var_838_1`) and 4 box coords (`var_842`), and normalizes coordinates to `[0..1]` via `* 1/640` (`0x1.998p-10`).
  2. **`model1` (`MLModelType_nonMaximumSuppression`):**
     - Inputs: `var_838_1`, `var_842`, `iouThreshold` (default `0.7`), `confidenceThreshold` (default `0.25`).
     - Outputs: Dynamic variable-count `confidence` (`[0... × 80] Float32`) and `coordinates` (`[0... × 4] Float32` `[x, y, width, height]` relative to image) across all 80 standard COCO classes (`person` through `toothbrush`).

### 3.2 Model 2: `CompositionModel.mlmodelc` — ResNet-50 (14-Class Composition Classifier)
- **Origin & Build:** Author `GudoCam`, CoreML Spec v7, Min OS iOS `16.0`, converted with `torch==2.10.0` (TorchScript) + `coremltools==7.2`, storage `Float16`, compute `Mixed (Float16, Int32)`. Weight blob: `47,027,292 B` (`~44.85 MB`).
- **Exact MIL Graph (`523` lines, `235` weight/bias blobs):**
  - Input: `input` `MultiArray (Float16 [1, 224, 224, 3])` (NHWC).
  - Stem: `transpose([0,3,1,2])` -> `pad(3,3,3,3)` (`[1, 3, 230, 230]`) -> `7×7 conv` stride 2 (`64 ch`, `activation_1_Relu`, `[1, 64, 112, 112]`) + `relu` -> `pad(1,1,1,1)` -> `3×3 max_pool` stride 2 (`[1, 64, 56, 56]`).
  - Residual Stages (**BatchNorm fused directly into `conv` weights/biases**, retaining Keras/TF-style naming `bn2a_branch1`..`bn5c_branch2c`):
    - **Stage 2 (`3` bottleneck blocks):** `bn2a`, `bn2b`, `bn2c` -> `[1, 256, 56, 56]`
    - **Stage 3 (`4` bottleneck blocks):** `bn3a`, `bn3b`, `bn3c`, `bn3d` -> `[1, 512, 28, 28]`
    - **Stage 4 (`6` bottleneck blocks):** `bn4a`..`bn4f` -> `[1, 1024, 14, 14]`
    - **Stage 5 (`3` bottleneck blocks):** `bn5a`, `bn5b`, `bn5c` -> `[1, 2048, 7, 7]`
    - **Total core ops:** `53 Conv`, `49 ReLU`, `16 Add` residual skips, `1 MaxPool`.
  - Classifier Head: `reduce_mean` (`[1, 2048]`) -> `linear(2048 -> 14)` (`fc1000_BiasAdd_Gemm__109`) -> `softmax(axis=-1)` -> output `var_780` (`Float16 [1, 14]`) labeled `"Composition classification (14 types)"`.

> [!IMPORTANT]
> Because Swift strings in `__TEXT.__cstring` are FairPlay-encrypted, the exact string label mapping for indices `0..13` of `var_780` is stored inside the encrypted binary rather than in plaintext JSON. Plaintext resources show two related composition taxonomies: the **18 numbered legacy guidelines** (`composition_1`..`composition_18` in `Localizable.strings`) and the expanded **31-guideline registry** (`guideline-registry-v1.json`).

---

## 4. Composition Engine, Guideline Registry (`31` Armatures) & HUD UX

### 4.1 `guideline-registry-v1.json` — Complete 31-Guideline Registry
`guideline-registry-v1.json` (`geometryVersion: 1`, `source: "manual_guideline"`) defines **31 composition overlays** (**19 Free**, **12 Premium**) across **5 groups**, supporting quarter-turn rotation (`quarterTurnStates`) and horizontal mirroring (`supportsMirror`):

| Group | ID | English Name | Free / Pro | Rotations (`90°` steps) | Mirror | Legacy `#` |
| --- | --- | --- | --- | --- | --- | --- |
| **Grids & Lines** (`basic`, 11) | `thirds` | Rule of Thirds | Free | `[0]` | No | `null` |
| | `center_v` / `center_h` | Center Vertical / Center Horizontal | Free | `[0]` | No | `1` / `13` |
| | `third_v1` / `third_v2` | 1/3 Vertical / 2/3 Vertical | Free | `[0]` | No | `2` / `3` |
| | `third_h1` / `third_h2` | 1/3 Horizontal / 2/3 Horizontal | Free | `[0]` | No | `17` / `18` |
| | `thirds_v` / `thirds_h` | Vertical Thirds / Horizontal Thirds | Free | `[0]` | No | `4` / `5` |
| | `cross` | Cross | Free | `[0]` | No | `6` |
| | `grid4` | 4×4 Grid | **Premium** | `[0]` | No | `null` |
| **Golden Ratio** (`golden`, 2) | `spiral` | Golden Spiral | **Premium** | `[0, 2]` | **Yes** | `null` |
| | `phi` | Phi Grid | **Premium** | `[0, 1]` | No | `null` |
| **Diagonals** (`diagonal`, 7) | `diag_down` / `diag_up` | Diagonal ↘ / Diagonal ↗ | Free | `[0]` | No | `15` / `16` |
| | `triangle` | Triangle / V | Free | `[0, 1, 2, 3]` | No | `12` |
| | `diagonal_x` | X Diagonal | **Premium** | `[0]` | No | `null` |
| | `golden_triangle` | Golden Triangle | **Premium** | `[0]` | **Yes** | `null` |
| | `harmonious` | Harmonious Triangle | **Premium** | `[0]` | **Yes** | `null` |
| | `baroque` | Baroque Diagonal | **Premium** | `[0]` | **Yes** | `null` |
| **Frames & Shapes** (`framing`, 4) | `circle` | Circle | Free | `[0]` | No | `14` |
| | `frame` | Frame in Frame | **Premium** | `[0]` | No | `null` |
| | `diamond` | Diamond | **Premium** | `[0]` | No | `null` |
| | `l_shape` | L Arrangement | **Premium** | `[0, 1, 2, 3]` | No | `null` |
| **Depth & Curves** (`depth`, 7) | `radial` | Radial (Center) | Free | `[0]` | No | `7` |
| | `radial_tl` / `radial_tr` / `radial_bl` / `radial_br` | Radial Upper Left / Upper Right / Lower Left / Lower Right | Free | `[0]` | No | `8 / 9 / 10 / 11` |
| | `converging` | Converging Lines | **Premium** | `[0, 1, 2, 3]` | No | `null` |
| | `compound` | S-Curve (`Compound Curve`) | **Premium** | `[0, 1]` | **Yes** | `null` |

### 4.2 Two Live Viewfinder Composition Tools (Verified via `Localizable.strings` & Frameworks)
1. **`Liner` (`Tools -> Liner`, Free / Zero Tokens):**
   - Picks up to **2 instant local composition line recommendations** tailored to the live scene (`guide_line_b1_title`: "No tokens, right away"; draws first line -> tap again for second line -> tap once more to clear).
2. **`Guide` (Tokenized AI Shooting Advice, Cloud-Backed):**
   - Sends frame + optional **Shooting Intent** (`manual_context_*`: **Automatic**, **Person**, or **Background** emphasis when a person is detected, plus optional **Double-Tap Main Subject** lock) to GudoCam's backend API. *(Exact backend endpoint URLs live inside encrypted `__TEXT.__cstring`; mach-o imports confirm HTTPS `URLRequest` calls alongside Firebase Auth/App Infrastructure).*
   - Returns structured guidance across **9 axes** (`Summary`, `Composition`, `Distance`, `Angle`, `Exposure`, `Lighting`, `Focus`, `Timing`, `Zoom`) + optional **Precision mode** (`"Precision advice ON · slightly slower"`) + **Voice Guidance** (TTS readout of summary; higher-quality voice on Ultimate).
   - **Visual Overlay (`legend_composition` & `legend_placement`):**
     - **Orange lines:** Background/structural composition guideline armatures.
     - **Green box / focus ring:** Single-subject focus box aligned onto a target ring (`"Align the green dot with the center"` -> turns green `"Subject aligned with guideline!"`) or **Multi-subject labeled placement boxes** naming what belongs in each zone.
     - **One-Tap Action Cards:** `"Apply %@ zoom"` (`zoom_framing_apply`) waits for alignment and switches optical zoom cleanly; `"Tap the exposure card"` applies suggested EV compensation.
     - **Subject Tracking & Lock:** Double-tapping a subject sets it as main AF + composition target via Vision tracking (`_VNTrackObjectRequest`), showing `"Looking for your subject…"` / `"Finding the framing again…"` or `"Lost track of your subject"` toast if occluded.
     - **Horizon & Pitch Angle Guide (`camera_angle`):** Tracks both horizon roll (`a11y_level_indicator` in degrees) and front/back camera pitch (`"Adjust front/back tilt"` -> `"Straight angle aligned"`).

---

## 5. Complete Color & Film LUT Engine (`FilterCatalog.json`)

GudoCam implements a deterministic, color-managed **CoreImage `33×33×33` sRGB 3D LUT + Metal/CI spatial pipeline** (explicitly documented inside `FilterCatalog.json`, `catalog_version: "2026-10-28.2"`):

### 5.1 Mathematical Pipeline (Exact 10-Stage Execution Order)
- **Color Spaces:** Input `sRGB [0,1]` -> `CIColorCubeWithColorSpace` (`33 × 33 × 33` `float32` RGBA LUT, `alpha=1`, `R` varies fastest, then `G`, then `B`, cached by recipe) -> `CIContext` working space **`linear sRGB`** -> spatial overlays -> output/export **`sRGB`**.
- **Ordered Processing Chain:**
  1. **HSV Selective Color & Global Saturation:** Per-entry circular cubic-smooth falloff (`center ± radius` degrees on original hue) applying `hue_shift`, `saturation_scale`, and `value_scale`, followed by global `saturation`.
  2. **Midtone Warmth & Tint:** `warmth` adds `R` / subtracts `B` weighted by `4Y(1-Y)` in encoded sRGB (`Y = [0.2126, 0.7152, 0.0722]`). `tint` adds `[tint/2, -tint, tint/2] * 4Y(1-Y)`.
  3. **Shadow/Highlight Split Tint:** RGB delta = `(shadow_tint * (1-Y)^2 + highlight_tint * Y^2) * 4Y(1-Y)`.
  4. **Skin-Like Color Preservation Heuristic:** Centered at **Hue `28° ± 32°`** with smooth saturation & luminance gates (`skin_protection` factor `0.00..0.98`) attenuating creative color shifts (tone curve still applies; heuristic color range rather than face segmentation).
  5. **Per-Channel Monotone Cubic Hermite Tone Curve:** 5 knots `[0, 0.25, 0.5, 0.75, 1]` using nearest secant endpoint slopes and harmonic-mean interior slopes.
  6. **Optional Monochrome Conversion:** Weighted RGB channel sum (`weights` summing to 1.0, replicated to R/G/B).
  7. **Highlight Halation (Spatial):** Thresholds *ungraded* linear luminance, clamps `[0,1]`, edge-clamped Gaussian blur (`radius * shortSide`), multiplies by `color * amount`, and screen-blends over graded image.
  8. **Deterministic Film Grain (Spatial):** `256px` tile generated with fixed `xorshift64*` seed (`20261028`, mean of two uniforms), neutral `0.5` linear RGB, soft-light blended by `amount` at scale `size * shortSide`, anchored to extent origin.
  9. **Vignette:** `CIVignetteEffect` centered on extent (`radius = 0.66 * shortSide`, `falloff = 0.55`, `intensity = vignette`).
  10. **Intensity Mix:** `0.0` = original, `1.0` = full recipe, intermediate linearly mixed via alpha mask in `linear sRGB` (so partial monochrome preserves hint of original color).

### 5.2 All 14 Filters (`7` Basic + `7` Retro Film)

| Pack | ID (UI Name) | Def Int | Warmth | Sat | Skin Prot | Mono / Grain / Halation / Vig | Aesthetic Intent |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Basic** | `clear_sky` (Clear Sky) | `0.85` | `-0.008` | `1.025` | `0.98` | — | Deepen cyan/blue (`215°`, `180°`), keep clouds/skin clean |
| **Basic** | `fresh_green` (Fresh Green) | `0.85` | `0.000` | `1.020` | `0.98` | — | Shift yellow-green (`90°`, `55°`) greener, foliage depth |
| **Basic** | `warm_cafe` (Warm Café) | `0.80` | `+0.075` | `0.940` | `0.90` | — | Golden indoor amber wood (`38°`) + warm highlight split |
| **Basic** | `soft_portrait` (Soft Portrait) | `0.85` | `+0.006` | `0.890` | `0.55` | — | Lifted midtones (`0.5->0.57`), calmed reds/greens/blues |
| **Basic** | `fresh_food` (Fresh Food) | `0.85` | `+0.003` | `1.060` | `0.93` | — | Crisp reds/ambers/greens (`8°, 36°, 58°, 110°`), neutral whites |
| **Basic** | `sunset_glow` (Sunset Glow) | `0.80` | `+0.025` | `1.080` | `0.93` | — | Golden-amber highlights + plum-blue shadows |
| **Basic** | `cool_city` (Cool City) | `0.85` | `-0.042` | `0.790` | `0.95` | — | Steel-blue urban contrast, muted greens/yellows |
| **Film** | `travel_negative` (Travel Film) | `0.80` | `+0.058` | `1.030` | `0.88` | Grain `0.16` · Vig `0.28` | Warm golden negative, olive greens, cyan shadows |
| **Film** | `portrait_negative` (Portrait Film) | `0.85` | `+0.032` | `0.830` | `0.88` | Grain `0.12` · Vig `0.18` | Creamy matte floor (`0.065`), compressed highlights (`0.94`) |
| **Film** | `vivid_slide` (Vivid Slide) | `0.80` | `0.000` | `1.130` | `0.96` | Grain `0.055` · Vig `0.18` | Punchy S-curve (`0.18..0.825`), rich blues/greens |
| **Film** | `documentary_chrome` (Vintage Chrome) | `0.85` | `-0.005` | `0.650` | `0.87` | Grain `0.18` · Vig `0.28` | Muted editorial (`0.65` sat), dark structured midtones, cyan shadows |
| **Film** | `instant_memory` (Instant Memory) | `0.80` | `+0.024` | `0.730` | `0.82` | Grain `0.22` · Vig `0.38` | Heavy faded shadow lift (`0.13`), rosy highlights, olive shadows |
| **Film** | `tungsten_night` (Night Cinema) | `0.80` | `-0.045` | `0.930` | `0.90` | Grain `0.23` · **Hala `0.45`** (`r=0.014, t=0.35`, red `[1, 0.12, 0.035]`) · Vig `0.30` | CineStill-inspired teal shadows + glowing red halation |
| **Film** | `silver_documentary` (Silver Mono) | `1.00` | `0.000` | `1.000` | `0.00` | **Mono `[0.30, 0.59, 0.11]`** · Grain `0.065` · Vig `0.10` | Classic B&W luminance mix + subtle film texture |

Additional Filter Features (from `Localizable.strings` & `Assets.car`):
- **AI Pick (`filter.advice.*`):** Sends viewfinder snapshot for scene-matched filter suggestion (`1` click `Apply`).
- **Favorites** & **Timestamp Stamp (`filter.stamp.*`):** `Off` / `Date` / `Date & time` in `White` or `Amber` at bottom-right.
- **Border Framing in Review (`review_frame_color_*`):** Exportable photo frames (`Default`, `White`, `Charcoal`, `Slate`, `Mocha`, `Olive`).

---

## 6. Gamification, AI Review, Monetization & Cloud Ecosystem

### 6.1 Post-Capture AI Review, Portfolio & Photographer Tiers
- **Before / After Compare Slider:** Scrubbing comparison between the pre-advice viewfinder frame and the captured photo (`review_compare`).
- **5-Element Scoring:** Scores out of `10.0` across **Composition**, **Lighting**, **Color**, **Focus**, **Aesthetics**, plus **Overall**, itemized breakdowns, `"For Your Next Shot"` tips, and deep links into `Photography Basics` lessons (`guide_*`).
- **Portfolio & 10 Top Slots:** Only photos captured natively inside GudoCam qualify (`External` photos receive a review only). Filling **10 Top Slots** computes an average score unlocking **6 Tiers** (`tier_0` Apprentice -> `tier_1` Bronze -> `tier_2` Silver -> `tier_3` Gold -> `tier_4` Pro -> `tier_5` Maestro) with one-time permanent token rewards.
- **Weekly Challenges:** Weekly themed contests scored by target criterion average; tracks weekly streaks and reveals leaderboard rankings once 5+ photographers join.

### 6.2 StoreKit 2 Plans & Token Quotas (`GudoCam.storekit` / `GudoCam-Korea.storekit`)
Tokens are divided into **Daily** (refills at `00:00`) and **Owned** (permanent top-up / reward tokens consumed after daily quota):

| Plan / Product ID | US Price | KR Price (`KOR`) | Daily Quota / Entitlements |
| --- | --- | --- | --- |
| **Free** | `$0` | `₩0` | `3` welcome Live tokens (no daily refill), `1` Review/day, rewarded Ad (`+1` review), `19` free guidelines, free `Liner` |
| **Pro** (`com.gudocam.subscription.pro.monthly` / `.annual` / `.weekly`) | `$4.99/mo` · `$39.99/yr` · `$1.99/wk` | `₩6,600/mo` · `₩49,000/yr` · `₩4,400/wk` | **`25` Live + `5` Review daily**, Full 31 guidelines + 14 filters, Precision mode, AI filter pick, Instant Save, Ad-free, Pro challenge bonus |
| **Ultimate** (`com.gudocam.subscription.ultimate.monthly` / `.annual` / `.weekly.v2`) | `$9.99/mo` · `$79.99/yr` · `$6.99/wk` | `₩12,000/mo` · `₩99,000/yr` | **`80` Live + `10` Review daily**, Everything in Pro + **Natural Voice Guidance** + Ultimate challenge multiplier |
| **Permanent Top-Ups (Consumables)** | Live S `30` (`$2.99`), Live L `150` (`$6.99`), Rev S `8` (`$1.99`), Rev L `25` (`$4.99`) | Live S `₩4,400`, Live L `₩15,000`, Rev S `₩3,300`, Rev L `₩7,700` | Permanent `Owned` tokens (never expire; legacy bundles `topup.basic` / `topup.plus` also present) |

### 6.3 Backend, Auth, Ad Tech & Telemetry (`GoogleService-Info.plist`, `Info.plist`, `PrivacyInfo.xcprivacy`)
- **Firebase Project (`gudocam`):** Firebase Core, Crashlytics, Installations, Auth (Apple Sign-In, Google Sign-In `GIDClientID`, Email/Password), Realtime Database / Storage (`gudocam.firebaseio.com`, `gudocam.firebasestorage.app`).
- **Ads & Attribution:** Google Mobile Ads (`v12.14.0`, `ca-app-pub-9504288663747163~8344564846`, 50 `SKAdNetworkIdentifiers`, `UserMessagingPlatform` v3.1.0), Facebook SDK (`FBSDKCoreKit`, `FBAEMKit`, `AppID 2205557710208500`) + ATT tracking domain `ep1.facebook.com`.
- **Diagnostics:** Subscribes to Apple `MetricKit` (`MXMetricPayload`, `MXDiagnosticPayload`, memory/thermal logging in `__oslogstring`).

---

## 7. Repository Sanitization Notes

To safely archive the full 210-file `.ipa` bundle in a private repository:
- **`iTunesMetadata.plist`**: Personal Apple ID fields (`apple-id`, `userName`) were redacted to `<REDACTED_PERSONAL_APPLE_ID>`.
- **`Payload/GudoCam.app/GoogleService-Info.plist`**: Firebase `API_KEY` was redacted to `<REDACTED>`.
- **`Payload/GudoCam.app/Info.plist`**: `FacebookClientToken` was redacted to `<REDACTED_FACEBOOK_CLIENT_TOKEN>`.
- **`docs/Localizable_en.txt`**: Plaintext UTF-8 extraction of all 1,120 English string keys from the binary `en.lproj/Localizable.strings` plist for easy browsing on GitHub.
