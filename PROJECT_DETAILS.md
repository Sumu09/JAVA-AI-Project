# Butterfly Species Classifier (ButterflyAI) — Complete Project Documentation

---

## 1. Executive Summary & Project Purpose

**ButterflyAI** is a hybrid Java & Web desktop application paired with a Python TensorFlow/MobileNetV2 deep learning and dataset-curation pipeline for automated **butterfly species identification**. Originally bootstrapped on 10 baseline species from the Leeds Butterfly Dataset, the system has been expanded to **125 Lepidopteran species** with a dedicated focus on the rare, endemic, and canopy-adapted butterflies of **Assam and Northeast India** (including *Euthalia zubeengargi*, *Teinopalpus imperialis*, *Elymnias peali*, *Papilio elephenor*, and *Pyroneura margherita*).

By uploading or selecting a photograph of a butterfly, the application predicts the top ranked species with confidence percentages, full biological taxonomy (Kingdom through Species), habitat notes, and geographical distribution—operating completely offline without cloud dependencies.

---

## 2. Core Objectives & System Capabilities

1. **125-Class Visual Species Classification**: Recognizes **125 butterfly and skipper species** (`001` through `125`) across `.png`, `.jpg`, `.jpeg`, and `.webp` formats.
2. **Dual-Interface Architecture**:
   - **Java Swing Control Panel**: Desktop launcher (`ButterflyClassifierApp.java`) that initializes the model, binds an available port starting at `8080`, manages the HTTP server lifecycle, and opens the default browser.
   - **Assamese Cultural & Ecological Web Interface**: Responsive web UI featuring drag-and-drop upload, instant client-side preview, one-click sample selector, ranked Top-5 probability bars, and a 125-species taxonomy library.
3. **Zero-Crash Dual Inference Engine**:
   - **Primary**: Python TensorFlow/Keras bridge (`scripts/predict_image.py` / `predict_image.py`) executed via `.venv/bin/python`, loading `model/butterfly_species_model.keras` (with `.h5` fallback).
   - **Fallback**: Built-in pure Java visual feature and filename/color distribution evaluator (`SpeciesModel.java`) across all 125 `Species` entries so the UI stays functional even if Python or local model weights are absent.
4. **Scientific Context & Biodiversity Database**: Stores complete taxonomy, habitat descriptions, distribution notes, and reference image paths in `SpeciesInfo.java` and `pipeline/config/species_master.csv`.
5. **Forensic Dataset Decontamination & Verification Pipeline (`pipeline/`)**:
   - Multi-phase audit, reversible SHA-256 quarantine, biological quality assessment, and human-in-the-loop review system ensuring scientific reliability across the 125-species dataset.

---

## 3. Technology Stack & Dependencies

### Programming Languages
- **Java (JDK 17 / JDK 21)**: Embedded HTTP web server, Swing GUI controller, RIFF/WebP header & dimension parser, subprocess Python inference bridge, fallback predictor, and dataset partitioner.
- **Python 3.12 (`.venv`)**: TensorFlow/Keras two-phase MobileNetV2 training (`train_model.py`), deep learning inference (`scripts/predict_image.py`), dataset decontamination & audit pipeline (`pipeline/tools/*.py`), and Java code generation (`scripts/generate_java_species.py`).
- **HTML5 / CSS3 / Modern JavaScript (ES6+)**: Single-page frontend (`src/main/resources/web/`).
- **Shell & Batch Scripts**: Cross-platform automation via `build.sh`, `run.sh`, `train.sh` (macOS/Linux) and `build.bat`, `run.bat` (Windows).

### Frameworks, Libraries & Tools
- **Embedded JDK HttpServer (`com.sun.net.httpserver.HttpServer`)**: Multi-threaded HTTP server (`Executors.newFixedThreadPool(8)`) built into the JDK with zero external runtime web container dependencies.
- **TensorFlow / Keras (`MobileNetV2`)**: ImageNet-pretrained MobileNetV2 backbone with in-model augmentation layers (`RandomFlip`, `RandomRotation`, `RandomZoom`) and `[-1.0, 1.0]` rescaling (`layers.Rescaling(1.0 / 127.5, offset=-1.0)`).
- **Pillow & NumPy**: Image decoding, WebP/JPEG/PNG normalization, and tensor formatting.
- **Apache Maven (`pom.xml`)**: Standard project configuration targeting Java 21 (`onnxruntime` dependency remains declared in `pom.xml` for legacy build compatibility, while active runtime inference uses the Python TensorFlow bridge + Java fallback).
- **Java Swing & AWT (`javax.swing.*`, `java.awt.*`)**: Desktop control center window and `BufferedImage` handling.

---

## 4. Machine Learning & Image Inference Pipeline

```text
[ Input Image (.png / .jpg / .jpeg / .webp) ]
                     │
                     ▼
   [ ButterflyWebServer (/api/classify) ]
   (Detects dimensions incl. WebP VP8/VP8L/VP8X)
                     │
                     ▼
        [ SpeciesModel.predict(...) ]
                     │
      ┌──────────────┴──────────────┐
      ▼                             ▼
[ Python TF/Keras Bridge ]   [ Pure Java Fallback ]
(.venv + predict_image.py)   (RGB Color & Class ID)
(MobileNetV2 .keras / .h5)          │
      │                             │
      └──────────────┬──────────────┘
                     ▼
     [ Ranked Predictions + Taxonomy ]
     (Top 5 Probabilities via /api/classify)
                     │
                     ▼
      [ Assam Cultural Web UI Display ]
```

1. **Training Pipeline (`train_model.py` & `train.sh`)**:
   - Loads `dataset/train/` and `dataset/test/` using `image_dataset_from_directory` (`224 x 224`, batch size `32`, seed `42`).
   - **Phase 1**: Freezes the ImageNet MobileNetV2 base and trains the global average pooling + dropout (`0.3`) + 125-class softmax head (`Adam(lr=0.001)`).
   - **Phase 2**: Unfreezes upper MobileNetV2 layers for fine-tuning with learning-rate scheduling.
   - Exports both `model/butterfly_species_model.keras` and `model/butterfly_species_model.h5` alongside `model/labels.txt`.
2. **Inference Bridge (`scripts/predict_image.py` / `predict_image.py`)**:
   - Prioritizes `model/butterfly_species_model.keras` (native Keras format) and falls back to `model/butterfly_species_model.h5` if needed.
   - Resizes uploaded RGB images (including WebP) to `224 x 224` and outputs JSON predictions mapped to class IDs `001`–`125`.

---

## 5. System Architecture & Repository Layout

### Directory Structure

```text
JAVA-AI-Project/
├── src/main/
│   ├── java/com/butterfly/classifier/
│   │   ├── ButterflyClassifierApp.java        # Swing GUI Control Panel & browser launcher
│   │   ├── ButterflyWebServer.java            # Embedded HTTP server, WebP parser & REST API
│   │   ├── SpeciesModel.java                  # Python TF/Keras bridge + Java fallback engine
│   │   ├── Species.java                       # Enum for all 125 butterfly/skipper species
│   │   ├── SpeciesInfo.java                   # Scientific metadata & taxonomy store (125 classes)
│   │   └── DatasetPreparer.java               # Seeded 80/20 Train/Test folder splitter utility
│   └── resources/web/
│       ├── index.html                         # Single-page web app (Assam cultural layout + Jaapi SVG)
│       ├── styles.css                         # Assam cultural & ecological CSS design system
│       └── app.js                             # Frontend event handling & /api/* client
├── pipeline/
│   ├── config/
│   │   └── species_master.csv                 # Authoritative 125-species taxonomy & class ID master
│   └── tools/
│       ├── backup_dataset.py                  # Full pre-quarantine snapshot backup creator
│       ├── audit_dataset.py                   # Phase 1 forensic contamination & leakage audit
│       ├── quarantine_manager.py              # Atomic SHA-256-verified quarantine & restore CLI
│       ├── phase2_analysis.py                 # Phase 2 distribution, duplicate & quality analysis
│       ├── generate_phase3a.py                # Phase 3A mega-cluster visual review generator
│       ├── validate_phase3_review.py          # Phase 3A decision ledger validator
│       ├── mega_cluster_quarantine_manager.py # Phase 3B reversible mega-cluster quarantine
│       ├── generate_phase3c.py                # Phase 3C pairwise duplicate review generator
│       └── validate_phase3c_review.py         # Phase 3C decision ledger validator
├── reports/                                   # Audit CSVs, JSON manifests & HTML contact sheets
│   ├── phase2/                                # Species distribution, MobileNet screening & quality
│   └── phase3/                                # Mega-cluster (3A/3B) & pairwise (3C) review artifacts
├── scripts/
│   ├── extract_structure_dataset.py           # Scraper & structuring script (legacy acquisition)
│   ├── download_and_structure_rare_species.py # Rare Assam species downloader (legacy acquisition)
│   ├── generate_java_species.py               # Generator for Species.java & SpeciesInfo.java
│   ├── predict_image.py                       # Python deep learning inference bridge
│   └── restructure_dataset.py                 # Folder naming normalization utility
├── dataset/                                   # Local dataset & quarantine (ignored in Git; .gitkeep kept)
│   ├── train/                                 # 125 species folders (3,095 active training images locally)
│   ├── test/                                  # 125 species folders (972 active testing images locally)
│   └── quarantine/                            # Local reversible quarantine holding (431 isolated files)
├── model/
│   ├── labels.txt                             # Tracked 125-class label list
│   ├── butterfly_species_model.keras          # Local trained Keras weights (.gitignore)
│   └── butterfly_species_model.h5             # Local HDF5 trained weights (.gitignore)
├── build.sh / build.bat                       # Cross-platform Java build scripts
├── run.sh / run.bat                           # Cross-platform application launchers
├── train.sh / train_model.py                  # Two-phase MobileNetV2 retraining launcher & script
├── predict_image.py                           # Root alias of Python inference bridge
├── pom.xml                                    # Maven configuration
├── Butterfly_Species_Classifier_Presentation.pptx # Full presentation slide deck
├── Butterfly_Classifier_3_Slide_Intro.pptx    # 3-slide executive summary deck
├── PROJECT_DETAILS.md                         # Comprehensive technical documentation
└── README.md                                  # Project overview and quickstart guide
```

### Lightweight Git Storage Policy (`.gitignore`)
To keep cloning and downloading from GitHub lightweight (~2.5 MB `.git` pack) while keeping training assets intact locally:
- **Ignored locally**: `dataset/train/*` (except `.gitkeep`), `dataset/test/*` (except `.gitkeep`), `dataset/quarantine/`, `backups/`, `dataset_backup/`, `dataset/_temp_downloads/`, `images/`, `target/`, `model/*.keras`, `model/*.h5`, `model/backup/`, `.venv/`, and archive bundles (`*.zip`, `*.tar.gz`, etc.).
- **Tracked in Git**: Source code, `model/labels.txt`, `pipeline/`, `reports/`, `scripts/`, web assets, build/launch scripts, and documentation.

---

## 6. Supported Taxonomy Scope (125 Species)

All 125 species belong to **Kingdom**: *Animalia*, **Phylum**: *Arthropoda*, **Class**: *Insecta*, **Order**: *Lepidoptera*, spanning four families:

| Family | Coverage Highlights | Example Species |
| :--- | :--- | :--- |
| **Nymphalidae** | Brush-footed butterflies, forester/palmfly satyrines, Rajahs, Nawabs, Barons, Sergeants, Lascars | *Danaus plexippus* (`001`), *Euthalia zubeengargi* (`081`), *Elymnias peali* (`099`), *Charaxes delphis* (`101`) |
| **Papilionidae** | Swallowtails, Birdwings, Dragontails, Gorgons, Windmills, Zebras | *Papilio cresphontes* (`007`), *Papilio elephenor* (`082`), *Lamproptera curius* (`086`), *Teinopalpus imperialis* (`098`) |
| **Lycaenidae** | Coppers, Blues, Hairstreaks, Silverstreaks, Royals, Oakblues, Gems | *Lycaena phlaeas* (`005`), *Ancema blanka minturna* (`013`), *Tajuria maculata* (`109`), *Poritia hewitsoni* (`117`) |
| **Hesperiidae** | Skippers, Aces, Flats, Awls, Darts, Lancers, Angels | *Aeromachus pygmaeus* (`011`), *Halpe aucma* (`035`), *Pyroneura margherita* (`119`), *Polytremis minuta* (`125`) |

See [`README.md`](README.md) or [`pipeline/config/species_master.csv`](pipeline/config/species_master.csv) for the full 125-species class table (`001`–`125`).

---

## 7. Embedded Web Server & REST API Reference

The embedded `ButterflyWebServer` runs on `http://localhost:8080` (or the next free port) with an 8-thread executor.

### Endpoints Overview

1. **`GET /` (Static Asset Handler)**
   - Serves `index.html`, `styles.css`, `app.js`, and static media from `target/classes/web/` (with classpath fallback).
   - Supports MIME types including `text/html`, `text/css`, `application/javascript`, `image/png`, `image/jpeg`, `image/webp`, and `image/svg+xml`.

2. **`GET /api/species`**
   - Returns a JSON array of all **125 species** with `id`, `commonName`, `scientificName`, `family`, `genus`, `speciesName`, `kingdom`, `phylum`, `className`, `order`, `habitat`, `distribution`, `description`, and `sampleImagePath`.

3. **`POST /api/classify`**
   - Accepts raw image bytes or `multipart/form-data` payloads (PNG, JPG, JPEG, WebP).
   - Parses image dimensions (including WebP `RIFF...WEBP` chunk inspection for VP8/VP8L/VP8X headers) and preserves original image extensions when passing temporary files to `SpeciesModel.predict(...)`.
   - Returns primary match, full taxonomy details, detected `imageDimensions`, and Top-5 ranked predictions.

4. **`GET /api/sample?path={image_path}`**
   - Serves specimen images locally for the interactive gallery and sample selector.
   - If the exact path does not exist, `resolveFallbackImage` resolves the 3-digit class ID and serves the first sorted `.jpg`/`.jpeg`/`.png`/`.webp` file inside `dataset/train/{id}_*`.

---

## 8. Web Application Frontend Redesign

Redesigned in `src/main/resources/web/` around an **Assamese Cultural & Ecological Design System**:
- **Color Palette**: Warm Silk Ivory (`#FCFBF7`), Cream Tint (`#F7F4EC`), Muga Silk Gold (`#C59B27` / `#D4A017`), Kaziranga Emerald (`#1B4D3E`), and Phulam Gamusa Red (`#D62828`).
- **Header & Typography**: Vector Jaapi emblem paired with `Cinzel`, `Plus Jakarta Sans`, and `Inter` typography.
- **Features**: Drag-and-drop dropzone with full `.webp` support, instant image preview, interactive species gallery across all 125 classes, Top-5 animated confidence bars, and biological taxonomy cards.

---

## 9. Dataset Decontamination & Quality Pipeline (`pipeline/` & `reports/`)

To eliminate web-scraped noise, duplicates, and train-test data leakage while preserving all 125 species IDs without synthetic over-sampling:

| Phase | Scripts | Outcome & Artifacts |
| :--- | :--- | :--- |
| **Phase 1: Backup, Audit & Quarantine** | `backup_dataset.py`, `audit_dataset.py`, `quarantine_manager.py` | Created full byte-for-byte backup (`backups/`), audited 4,498 original images via SHA-256 hashing & MobileNetV2 screening, and reversibly quarantined **413** duplicate/leakage files (10/10 verification checks passed). |
| **Phase 2: Biological & Quality Assessment** | `phase2_analysis.py` | Computed per-class train/test distributions across all 125 species and generated HTML contact sheets for 60 cross-species clusters and 155 MobileNetV2-flagged candidates (`reports/phase2/`). |
| **Phase 3A & 3B: Mega-Cluster Review & Purge** | `generate_phase3a.py`, `validate_phase3_review.py`, `mega_cluster_quarantine_manager.py` | Inspected the 5 clusters spanning 3+ species; human review confirmed `CSD-001`, `CSD-002`, and `CSD-008` as non-butterfly anatomical diagrams. Safely quarantined **18** active training files (total quarantine: **431**; active dataset: **4,067** — `3,095` train, `972` test). Kept `CSD-009` (*Graphium*) and `CSD-010` (*Athyma*) held for taxonomist verification. |
| **Phase 3C: Pairwise Cross-Species Review** | `generate_phase3c.py`, `validate_phase3c_review.py` | Generated contact sheets, CSV decision ledger (`cross_species_review.csv`), and review validator for the remaining **55** pairwise duplicate clusters (18 historic train-test leakage clusters prioritized). |

---

## 10. How to Build, Train, and Run

### Prerequisites
- **Java**: JDK 17 or JDK 21 on `PATH` (`java`, `javac`).
- **Python**: Python 3.10–3.12 in `.venv` with `tensorflow`, `numpy`, and `pillow`.

### macOS & Linux
```bash
# 1. Build Java classes & copy web resources
chmod +x build.sh run.sh train.sh
./build.sh

# 2. (Optional) Train MobileNetV2 weights locally if model/*.keras / *.h5 are not present
./train.sh

# 3. Launch Desktop Control Center & Web Server (http://localhost:8080)
./run.sh
```

### Windows
```cmd
build.bat
run.bat
```

### Maven Build & Launch
```bash
mvn clean compile
mvn exec:java
```

---

## Summary of Accomplishments

| Component | Status | Technology Used |
| :--- | :--- | :--- |
| Deep Learning Inference Bridge & Fallback | Complete | Python TensorFlow/Keras (MobileNetV2) + Java Fallback (125 Classes) |
| Embedded Multi-Threaded Web Server & WebP Support | Complete | JDK `com.sun.net.httpserver`, Custom RIFF/WebP Dimension Parser |
| Assam Cultural & Ecological Web UI | Complete | HTML5 / CSS3 (Muga Gold, Kaziranga Emerald, Gamusa Red) / ES6 JS |
| Control Center GUI Launcher | Complete | Java Swing & AWT |
| Taxonomic Knowledge Store | Complete | `Species.java`, `SpeciesInfo.java`, `species_master.csv` (125 Species) |
| Two-Phase Retraining Engine | Complete | `train_model.py` + `train.sh` (`.keras` & `.h5` output) |
| Dataset Audit, Quarantine & Review Pipeline | Complete (Phase 1–3C) | `pipeline/tools/*.py`, SHA-256 Manifests, Visual Contact Sheets |
| Git History Cleanup & Lightweight Repo | Complete | `git-filter-repo` (`2.5 MB` `.git` across all branches; local data intact) |
