# ButterflyAI — Complete Website Workflow & Process Documentation

**Project:** Rare Butterfly Species Classifier (Assam & Northeast India Biodiversity)  
**Architecture:** Java Swing Control Center + Embedded `ButterflyWebServer` (`http://localhost:8080`) + Python TensorFlow/Keras MobileNetV2 Bridge (`predict_image.py`)  
**Taxonomic Coverage:** 125 Butterfly & Skipper Species across Papilionidae, Nymphalidae, Lycaenidae, and Hesperiidae  
**Visual Design System:** Assamese Cultural & Ecological Aesthetic (Warm Silk Ivory `#FCFBF7`, Muga Silk Gold `#C59B27`, Kaziranga Emerald `#1B4D3E`, Phulam Gamusa Red `#D62828`, Vector Jaapi Emblem)

---

## Overview of the End-to-End Process

When a user launches **ButterflyAI** (`./run.sh` on macOS/Linux or `run.bat` on Windows), the desktop Swing control window (`ButterflyClassifierApp`) verifies the local neural network model (`model/butterfly_species_model.keras` or `.h5` fallback), starts the multi-threaded embedded Java HTTP server (`ButterflyWebServer`), and opens the interactive web application at `http://localhost:8080`.

From start to finish, a user can:
1. Land on the **Home** hero showcase introducing Assam's rare Lepidoptera biodiversity.
2. Navigate to the **Identify** workspace to upload a photo (via file browser, drag-and-drop, or clipboard paste) or choose a rare field sample.
3. Inspect the uploaded specimen preview, dimensions, and file size before running inference.
4. Run deep learning species detection via `POST /api/classify` and inspect the Primary Match score, habitat notes, Top-5 probability distribution, and 7-level biological taxonomy grid.
5. Switch to quick one-click field samples (such as *Teinopalpus imperialis* / Kaiser-i-Hind) to test other endemic species immediately.
6. Browse the full 125-species **Assam Catalog**, search by common/scientific name, filter by taxonomic family, and send any catalog species directly to the classifier.
7. Review the **Ecological AI** conservation methodology and offline-first architecture.

---

## Step 1: Entering the Website (Home / Hero Landing Page)

Opening `http://localhost:8080` brings the user to the **Home** landing screen.

![Home Hero Landing Page](images/01_home_hero_landing_page.png)

### What Happens Here
- **Navigation Header & Cultural Identity**: Displays the **ButterflyAI** logo with a vector **Jaapi** emblem, Assamese subtitle (`অসমৰ আপুৰুগীয়া পখিলা • Assam Biodiversity`), woven **Phulam Gamusa** border, four section links (`Home`, `Identify`, `Assam Catalog`, `Ecological AI`), and a shortcut **Identify Species** button.
- **Featured Species Showcase**: Displays a curated photograph of *Euthalia zubeengargi* (Basar Duke / Zubeen's Baron, described in 2024 from Panbari Reserve Forest, Assam), served from `/api/sample?path=dataset/train/081_Euthalia_zubeengargi/0810002.jpg`.
- **Pipeline Metrics Bar**: Highlights `125+` Species Classes, `4,500+` Field & Specimen Images in the research baseline, `224px` RGB Tensor Pipeline, and `<50ms` inference speed.
- **Next Action**: Clicking **Identify a Butterfly** (`#heroCta`) or **Identify Species** smoothly transitions the user to the image upload section.

---

## Step 2: Opening the Upload & Identification Section

Navigating to **Identify** displays the **Neural Vision Classifier** workspace in its ready state.

![Identify Upload Dropzone Empty State](images/02_identify_upload_dropzone_empty_state.png)

### What the User Can Do Here
- **Upload a Photo**: Click **browse from your computer** or drag and drop any `.jpg`, `.jpeg`, `.png`, or `.webp` image (up to 20 MB) into the dashed upload card.
- **Paste from Clipboard**: Click **Paste from Clipboard (`Ctrl+V` / `Cmd+V`)** to paste an image directly from memory.
- **Quick Field Sample Bar**: Select any of six pre-configured rare Assam butterfly samples below the upload card:
  - **Zubeen's Baron** (*Euthalia zubeengargi*)
  - **Pallid Forester** (*Lethe satyavati*)
  - **Notched Flat** (*Seseria sambara sambara*)
  - **Dragontail** (*Lamproptera curius*)
  - **Kaiser-i-Hind** (*Teinopalpus imperialis*)
  - **Golden Birdwing** (*Troides aeacus*)
- **Result Panel (Right Column)**: Shows *Awaiting Specimen Photograph* until the user submits an image.

---

## Step 3: Uploading a Specimen Image & Inspecting the Preview

When the user selects an image—for this demonstration, the unseen test-split specimen [`specimen_test_upload_euthalia_zubeengargi.jpg`](images/specimen_test_upload_euthalia_zubeengargi.jpg) (`dataset/test/081_Euthalia_zubeengargi/0810117.jpg`)—the frontend renders it immediately using `FileReader`.

![Uploaded Image Preview](images/03_identify_uploaded_image_preview.png)

### What Happens Here
- **Instant Visual Preview**: Displays the uploaded butterfly photograph inside the dropzone card.
- **Image Metadata Bar**: Automatically reads and displays the filename (`specimen_test_upload_euthalia_zubeengargi.jpg`), exact resolution (`736 × 610 px`), and file size (`0.3 MB`).
- **Action Controls**: The user can **Replace** the photo, **Remove** it to return to the empty dropzone, or click **Identify Species** to run AI classification.

---

## Step 4: Detecting the Species & Viewing Biological Details

Clicking **Identify Species** sends the uploaded file to `POST /api/classify`. On the backend, `ButterflyWebServer` extracts image dimensions (supporting PNG, JPEG, and RIFF/WebP formats), invokes `SpeciesModel.predict(...)` -> `.venv/bin/python scripts/predict_image.py`, runs MobileNetV2 (`model/butterfly_species_model.keras`), and returns JSON predictions enriched with taxonomy from `SpeciesInfo.java`.

![Detection Result for Uploaded Zubeen's Baron](images/04_identify_species_detection_result_zubeens_baron.png)

### Detection Output Shown
- **Primary Match**: **Zubeen's Baron** (*Euthalia zubeengargi*) — **`95.3%` Match Score**, visualized with a dynamic confidence bar.
- **Family & Habitat Summary**:
  - **Family**: `Nymphalidae`
  - **Assam Habitat**: `Panbari Reserve Forest, lowland wet evergreen rainforest understorey, Golaghat / Kaziranga landscape`
- **Species Notes**: Explains the species' 2024 description from Panbari Reserve Forest and its cryptic understorey dorsal-ventral wing pattern.
- **Top 5 Model Predictions**:
  1. **Zubeen's Baron** (*Euthalia zubeengargi*) — `95.3%`
  2. **Blue Baron** (*Euthalia telchinia*) — `2.4%`
  3. **Snowy Angle** (*Darpa pteria*) — `0.4%`
  4. **Mourning Cloak** (*Nymphalis antiopa*) — `0.3%`
  5. **Broad-branded Brilliant** (*Simiskina phalena*) — `0.2%`
- **Biological Classification Grid**: Displays the full 7-rank hierarchy—Kingdom (`Animalia`), Phylum (`Arthropoda`), Class (`Insecta`), Order (`Lepidoptera`), Family (`Nymphalidae`), Genus (`Euthalia`), and Species (`Euthalia zubeengargi`).

---

## Step 5: Testing Built-In Rare Assam Samples

Clicking one of the quick sample chips below the uploader fetches that sample from `/api/sample?path=...` into the preview box so the user can test another species immediately. Selecting **Kaiser-i-Hind** and clicking **Identify Species** runs MobileNetV2 inference on *Teinopalpus imperialis*.

![Detection Result for Kaiser-i-Hind Sample](images/05_identify_sample_detection_result_kaiser_i_hind.png)

### Detection Output Shown
- **Loaded Sample**: `kaiser_i_hind.jpg` (`996 × 924 px • 0.3 MB`).
- **Primary Match**: **Kaiser-i-Hind** (*Teinopalpus imperialis*) — **`54.1%` Match Score**.
- **Family & Habitat**: `Papilionidae` • `High montane broadleaf canopy, cloud forest ridges above 2,000 meters`.
- **Top 5 Predictions**:
  1. **Kaiser-i-Hind** (*Teinopalpus imperialis*) — `54.1%`
  2. **Common Gem** (*Poritia hewitsoni*) — `5.6%`
  3. **Yellow Rajah** (*Charaxes marmax marmax*) — `4.4%`
  4. **Blue Nawab** (*Polyura schreiber*) — `4.1%`
  5. **Three-spot Silverstreak** (*Yasuda tripunctata tripunctata*) — `3.2%`

---

## Step 6: Exploring the Assam & Northeast India Lepidoptera Catalog

Clicking **Assam Catalog** in the navigation bar opens the full interactive catalog fetched from `GET /api/species`.

![Assam Catalog All Species](images/06_assam_catalog_all_125_species.png)

### Catalog Features
- **Specimen Cards**: Displays each species' verified thumbnail (via `/api/sample`), family badge, common name, scientific name, and natural history summary.
- **Direct Classification Shortcut**: Clicking **Test Sample Image →** on any species card loads that specimen straight into the **Identify** panel and runs detection.

---

## Step 7: Searching & Filtering by Taxonomic Family

Users can filter the 125 species live using the search box (common or scientific name) or the family filter pills (`All Species`, `Papilionidae`, `Nymphalidae`, `Lycaenidae`, `Hesperiidae`). Selecting **Papilionidae** isolates swallowtails and birdwings such as **Tailed Jay** (*Graphium agamemnon*), **Paris Peacock** (*Papilio paris*), and **Golden Birdwing** (*Troides aeacus*).

![Assam Catalog Filtered to Papilionidae](images/07_assam_catalog_filtered_papilionidae.png)

---

## Step 8: Viewing the Ecological AI Methodology & Cultural Footer

Clicking **Ecological AI** navigates to the project's scientific and technical overview cards along with the Assamese cultural footer.

![Ecological AI Methodology and Footer](images/08_ecological_ai_methodology_and_footer.png)

### Methodology Highlights
1. **Indo-Burma Biodiversity Hotspot**: Focuses on rare, canopy-adapted, and endemic species across Dehing Patkai, Kaziranga, and the Barail ranges.
2. **MobileNetV2 Transfer Learning**: Fine-tuned across 125 classes to differentiate ventral wing bands, ocelli, and scale patterns.
3. **Offline-First Java Architecture**: Zero cloud dependencies or telemetry—runs locally on field laptops via the embedded JVM HTTP server and Python bridge.

---

## Complete Asset Inventory (`presentation/images/`)

All screenshots of the workflow and every butterfly specimen photograph used on the website during this walkthrough are saved inside [`presentation/images/`](images/) for presentation reuse:

### 1. Website Workflow Screenshots (PNG)
| File | Workflow Stage |
| :--- | :--- |
| [`01_home_hero_landing_page.png`](images/01_home_hero_landing_page.png) | Step 1 — Home landing page with Jaapi logo, metrics bar, and featured *Euthalia zubeengargi* showcase |
| [`02_identify_upload_dropzone_empty_state.png`](images/02_identify_upload_dropzone_empty_state.png) | Step 2 — Identify screen with dropzone, clipboard paste button, and 6 rare Assam sample chips |
| [`03_identify_uploaded_image_preview.png`](images/03_identify_uploaded_image_preview.png) | Step 3 — Uploaded test image preview with filename, resolution (`736 × 610 px`), and file size (`0.3 MB`) |
| [`04_identify_species_detection_result_zubeens_baron.png`](images/04_identify_species_detection_result_zubeens_baron.png) | Step 4 — Detection result (`95.3%` Zubeen's Baron), Top-5 scores, habitat card, and biological classification |
| [`05_identify_sample_detection_result_kaiser_i_hind.png`](images/05_identify_sample_detection_result_kaiser_i_hind.png) | Step 5 — Sample chip detection result (`54.1%` Kaiser-i-Hind / *Teinopalpus imperialis*) |
| [`06_assam_catalog_all_125_species.png`](images/06_assam_catalog_all_125_species.png) | Step 6 — Searchable Assam & Northeast India Lepidoptera Catalog |
| [`07_assam_catalog_filtered_papilionidae.png`](images/07_assam_catalog_filtered_papilionidae.png) | Step 7 — Catalog filtered by `Papilionidae` family |
| [`08_ecological_ai_methodology_and_footer.png`](images/08_ecological_ai_methodology_and_footer.png) | Step 8 — AI & Ecological Methodology cards and footer |

### 2. Specimen Images Used on the Website
| File | Species & Website Role | Dataset Source |
| :--- | :--- | :--- |
| [`specimen_hero_and_sample_euthalia_zubeengargi.jpg`](images/specimen_hero_and_sample_euthalia_zubeengargi.jpg) | *Euthalia zubeengargi* — Hero showcase & "Zubeen's Baron" sample chip | `dataset/train/081_Euthalia_zubeengargi/0810002.jpg` |
| [`specimen_test_upload_euthalia_zubeengargi.jpg`](images/specimen_test_upload_euthalia_zubeengargi.jpg) | *Euthalia zubeengargi* — Unseen test-split photo uploaded in Steps 3–4 | `dataset/test/081_Euthalia_zubeengargi/0810117.jpg` |
| [`specimen_sample_lethe_satyavati_pallid_forester.jpg`](images/specimen_sample_lethe_satyavati_pallid_forester.jpg) | *Lethe satyavati* — "Pallid Forester" sample chip | `dataset/train/046_Lethe_satyavati/0460001.jpg` |
| [`specimen_sample_seseria_sambara_notched_flat.jpg`](images/specimen_sample_seseria_sambara_notched_flat.jpg) | *Seseria sambara sambara* — "Notched Flat" sample chip | `dataset/train/070_Seseria_sambara_sambara/0700004.jpg` |
| [`specimen_sample_lamproptera_curius_dragontail.jpg`](images/specimen_sample_lamproptera_curius_dragontail.jpg) | *Lamproptera curius* — "Dragontail" sample chip | `dataset/train/086_Lamproptera_curius/0860001.jpg` |
| [`specimen_sample_teinopalpus_imperialis_kaiser_i_hind.jpg`](images/specimen_sample_teinopalpus_imperialis_kaiser_i_hind.jpg) | *Teinopalpus imperialis* — "Kaiser-i-Hind" sample chip tested in Step 5 | `dataset/train/098_Teinopalpus_imperialis/0980014.jpg` |
| [`specimen_sample_troides_aeacus_golden_birdwing.jpg`](images/specimen_sample_troides_aeacus_golden_birdwing.jpg) | *Troides aeacus* — "Golden Birdwing" sample chip | `dataset/train/079_Troides_aeacus/0790001.jpg` |
