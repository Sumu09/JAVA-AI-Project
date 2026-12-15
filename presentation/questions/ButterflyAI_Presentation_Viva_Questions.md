# ButterflyAI Seminar — Expected Presentation & Viva Questions

**Presentation Deck:** [`ButterflyAI_PPT_main.pdf`](../ButterflyAI_PPT_main.pdf) (13 Slides)  
**Project:** ButterflyAI: Rare Butterfly Species Classifier (Assam & Northeast India Biodiversity)  
**Team:** Champak Handique (`CSE-23-14`), Gargi Hatibaruah (`CSE-23-21`), Milinda Barua (`CSE-23-41`) — 7th Semester Java Mini Project Seminar, Dibrugarh University Institute of Engineering & Technology

---

## Quick Numbers Cheat-Sheet (Memorize Before Presenting)

| Item | Verified Value in Project |
| :--- | :--- |
| **Total Species Supported** | **125** butterfly & skipper species (`001`–`125`) across **4** families (*Papilionidae*, *Nymphalidae*, *Lycaenidae*, *Hesperiidae*) |
| **Active Cleaned Dataset** | **4,067** images (**3,095** train + **972** test) |
| **Quarantined / Separated Images** | **431** unwanted/duplicate/leakage images (from **4,498** original images, 0 bytes lost) |
| **Java Platform & Server** | **JDK 17 / 21**, Java Swing launcher (`ButterflyClassifierApp`), JDK `HttpServer` (`8` threads, ports `8080`–`8129`) |
| **AI Model & Input Size** | **MobileNetV2** (TensorFlow / Keras `.keras` with `.h5` fallback), **`224 × 224` RGB** input |
| **Supported Upload Formats** | `.jpg`, `.jpeg`, `.png`, `.webp` (up to `20 MB` in UI) |
| **Demo Confidence Scores (Slide 9)** | *Zubeen's Baron* (`95.3%` on unseen test photo), *Kaiser-i-Hind* (`54.1%` on built-in sample) |

---

## Part 1: Introduction, Problem Statement & Domain (Slides 1–3)

### Q1. Why did you choose butterflies of Assam & Northeast India instead of a standard global dataset?
- **Answer:** We started from the 10-class Leeds Butterfly Dataset baseline and expanded it to **125 species** to address a real regional biodiversity need. Northeast India (Indo-Burma hotspot — Kaziranga, Dehing Patkai, Barail) has rare canopy and understorey butterflies like *Euthalia zubeengargi* (Zubeen's Baron, described in 2024 from Panbari Reserve Forest), *Teinopalpus imperialis* (Kaiser-i-Hind), and *Lamproptera curius* (White Dragontail) that are hard to distinguish visually in the field.

### Q2. Why is "offline execution" emphasized in your slides?
- **Answer:** Field surveys in reserve forests and hill tracts often have poor or zero internet connectivity. Because our Java web server and trained model weights run completely locally on the user's laptop (`http://localhost:8080`), researchers and students can classify field photos without cloud APIs, internet access, or API costs.

### Q3. Why is identifying these species manually so difficult?
- **Answer:** Many species live in high canopies or shaded bamboo thickets, have very similar wing spots/bands, or exhibit mimicry (where palatable species mimic unpalatable ones). Subtle wing-scale patterns and underside markings make quick manual identification error-prone.

---

## Part 2: Java Concepts, Architecture & System Design (Slides 4–6)

### Q4. If the AI model runs in Python (TensorFlow/Keras), what is Java's actual role in this project?
- **Answer:** Java is the **entire application backbone and runtime server**:
  1. **Desktop Control Center (`ButterflyClassifierApp`):** A Java Swing `JFrame` that initializes the model, scans for a free TCP port (`8080`–`8129`), and opens the user's browser automatically.
  2. **Multi-Threaded Web Server (`ButterflyWebServer`):** Uses the JDK's built-in `com.sun.net.httpserver.HttpServer` with `Executors.newFixedThreadPool(8)` to serve the frontend and expose REST APIs (`/api/species`, `/api/classify`, `/api/sample`).
  3. **Image Validation & WebP Parsing:** Extracts `multipart/form-data` payloads and reads image dimensions (including custom binary RIFF/WebP parsing).
  4. **Process Bridge & Fallback (`SpeciesModel`):** Invokes Python via `ProcessBuilder`, parses the JSON predictions using `java.util.regex.Pattern`, and provides a pure-Java fallback predictor if Python or model files are unavailable.
  5. **Taxonomic Knowledge Store (`Species`, `SpeciesInfo`) & Splitter (`DatasetPreparer`):** Stores all 125 species, 7-rank taxonomy, and habitat notes in Java enums/maps, and handles reproducible 80/20 dataset splitting.

### Q5. Why did you build a web interface (HTML/CSS/JS) served by `HttpServer` instead of designing the whole UI inside Java Swing?
- **Answer:** Swing is great for our lightweight desktop launcher and status window, whereas HTML5/CSS3/JavaScript lets us deliver a responsive drag-and-drop and clipboard-paste (`Ctrl+V`) upload experience, animated Top-5 probability bars, instant `FileReader` previews, and a searchable 125-species card catalog cleanly inside any modern browser — all without needing an external server like Tomcat because `com.sun.net.httpserver.HttpServer` is built directly into the JDK.

### Q6. Why didn't you use MySQL or another SQL database? How is data stored?
- **Answer:** Since all 125 species' biological taxonomy and habitat descriptions are static reference data, we store them in **`Species.java`** (a 125-constant Java `enum`), **`SpeciesInfo.java`** (a `HashMap<Species, Details>`), and **`pipeline/config/species_master.csv`**. This keeps the app **zero-configuration and portable** (no database server installation required for offline field laptops). *(In Slide 12, we note SQLite + JDBC as future scope if we add dynamic user sighting logs.)*

### Q7. How does Java communicate with Python? Is it safe for concurrent requests?
- **Answer:** `SpeciesModel.predictWithPythonBridge(File)` uses **`java.lang.ProcessBuilder`** to run `.venv/bin/python scripts/predict_image.py <tempFilePath>`, redirects stderr into stdout, and reads the JSON result through a UTF-8 `BufferedReader`. For concurrency, `ButterflyWebServer` uses an 8-thread pool and `File.createTempFile("bfly_", ...)` creates a unique temporary file per upload request and deletes it right after `predict()` returns.

### Q8. How does your "Java backup predictor" work when the AI model is missing?
- **Answer:** Be transparent here: `SpeciesModel.predictFallback(File, BufferedImage)` is a **zero-crash heuristic fallback**, not a neural network. First, it checks if the filename contains a known 3-digit species ID (like `016`) or species name. Otherwise, it samples pixel RGB averages across the image to compute a deterministic class distribution across the 125 `Species` values so the web UI always returns valid ranked JSON and never crashes if Python or weights are missing.

### Q9. Why did you use `SwingWorker` in `ButterflyClassifierApp`?
- **Answer:** Model verification, port scanning (`ServerSocket`), and starting `ButterflyWebServer` perform I/O operations. Running them inside `SwingWorker.doInBackground()` keeps the Swing **Event Dispatch Thread (EDT)** responsive so the desktop control window never freezes during startup, and `done()` safely updates the status label and opens the browser.

---

## Part 3: Deep Learning & MobileNetV2 Questions (Slides 5, 6, 7, 11)

### Q10. Why did you choose MobileNetV2 instead of heavier CNNs like VGG16 or ResNet50?
- **Answer:** MobileNetV2 uses depthwise separable convolutions and inverted residual blocks, making it lightweight, fast on CPU-only field laptops, and well-suited for transfer learning on medium-sized datasets (~4,000 images) without excessive memory usage.

### Q11. What is Transfer Learning and how did you train the model (`train_model.py`)?
- **Answer:** Transfer learning reuses visual features (edges, textures, shapes) already learned on ImageNet:
  - **Phase 1 (5 epochs):** We freeze the ImageNet-pretrained `MobileNetV2` base (`base_model.trainable = False`) and train only the new classification head (`GlobalAveragePooling2D` → `Dropout(0.3)` → 125-class `Softmax` with `Adam lr=0.001`).
  - **Phase 2 (6 epochs):** We unfreeze the upper convolutional layers (from layer `100` onward) and fine-tune with a lower learning rate (`1e-4` + `ReduceLROnPlateau`) so the network adapts to subtle butterfly wing patterns and venation.
  - **Data Augmentation:** Uses `RandomFlip("horizontal")`, `RandomRotation(0.15)`, and `RandomZoom(0.1)` inside the model.

### Q12. Why did you resize images to `224 × 224` and why does Slide 11 mention "Used the same normalization in training and prediction"?
- **Answer:** Standard ImageNet `MobileNetV2` expects `224 × 224 × 3` RGB inputs scaled to `[-1.0, 1.0]`. Earlier, using functional `preprocess_input` caused Keras H5 serialization issues or training/inference mismatches. We embedded `layers.Rescaling(1.0 / 127.5, offset=-1.0)` directly inside the model graph in `train_model.py`, so `scripts/predict_image.py` simply passes raw `[0, 255]` RGB `float32` tensors resized to `224 × 224`, guaranteeing identical preprocessing.

### Q13. What happens if someone uploads an image that is NOT a butterfly (e.g., a flower, car, or person)?
- **Answer (Good Viva Honesty):** Because the output layer uses a 125-class **Softmax**, probabilities always sum to `100%` across the 125 known species — meaning the model will still pick the closest-looking butterfly class, usually with lower/spread-out confidence. Adding a confidence threshold or an explicit `"Non-Butterfly / Unknown"` rejection class is a practical enhancement we can add next.

---

## Part 4: Demo & Prediction Output Questions (Slides 8–10)

### Q14. On Slide 9, why is Zubeen's Baron `95.3%` while Kaiser-i-Hind is `54.1%`?
- **Answer:** Those percentages are **Softmax confidence scores for those two specific input images**, not overall accuracy.
  - The *Zubeen's Baron* test photo had clear dorsal wing markings that strongly matched the learned features (`95.3%`).
  - *Kaiser-i-Hind* (`Teinopalpus imperialis`) is a rare montane swallowtail with fewer/more varied training angles, so while it is still ranked **#1 (`54.1%`)** ahead of the #2 guess (`5.6%`), the model distributes some probability across other species.

### Q15. What is the overall test accuracy of your 125-species model?
- **Answer Tip:** Quote only what you have actually run and observed on the current 125-class cleaned dataset (`train_model.py` prints `Test Top-1 Accuracy` and `Test Top-5 Accuracy` at Step `[5/5]`). *Note: Do **not** cite the older 80-species baseline metric (`77.82%` Top-1 / `93.74%` Top-5 from `handoff-14-Oct.md`) as if it were the 125-species score — clarify that you expanded to 125 classes and decontaminated the dataset afterward.*

### Q16. Why do you show Top-5 predictions instead of just the single top prediction?
- **Answer:** Across 125 species — especially within closely related genera like *Euthalia*, *Lethe*, or *Halpe* — two species may differ by tiny wing spots or angle/lighting. Showing the **Top-5 ranked predictions** alongside habitat notes helps the user verify the most plausible candidates instead of blindly trusting a single label.

---

## Part 5: Testing & Engineering Challenges (Slide 11)

### Q17. Why wasn't WebP supported by Java, and how did you fix it?
- **Answer:** Standard JDK `javax.imageio.ImageIO` supports JPEG, PNG, BMP, and GIF out of the box, but returns `null` for `.webp` images. In `ButterflyWebServer.java`, we wrote `isWebP()` (checking the `RIFF....WEBP` magic bytes) and `getWebPDimensions()` to decode image width and height directly from `VP8` (lossy), `VP8L` (lossless), and `VP8X` (extended) chunk headers, and preserved the `.webp` extension on the temp file so Python's `Pillow` library decodes it cleanly.

### Q18. How did you detect and remove the `431` unwanted images (`4,498 → 4,067`)?
- **Answer:** We built a multi-phase audit pipeline (`pipeline/tools/`):
  1. **Full Backup:** Saved a byte-for-byte snapshot first.
  2. **SHA-256 Hashing & Structural Checks (`audit_dataset.py`):** Identified exact **train-test data leakage** (`196` files in `test/` that were exact copies of training images), **internal duplicates** (`209` redundant copies), and **extreme aspect-ratio web banners** (`8` files) — `413` files in Phase 1.
  3. **Visual Screening & Human Review (Phase 2 & 3A/3B):** MobileNetV2 similarity screening flagged cross-species clusters; visual contact-sheet review caught `18` non-butterfly images (medical/anatomy diagrams) across mega-clusters, bringing total quarantined files to **`431`** (`4,498 - 431 = 4,067` active: `3,095` train + `972` test).
  4. **Reversible Quarantine:** Files were moved to `dataset/quarantine/` with SHA-256 manifests (`quarantine_manifest.json`) rather than deleted, conserving all `1,140.56 MB` with zero data loss and keeping all `125` train + `125` test folders populated.

### Q19. Why couldn't SHA-256 alone catch all bad images?
- **Answer:** SHA-256 is a cryptographic hash — even a 1-pixel resize, re-compression, or crop produces a completely different hash. That is why we paired SHA-256 exact-match checks with aspect-ratio filtering and MobileNetV2 visual screening + human contact-sheet review.

### Q20. What happens if port `8080` is already in use on the examiner's laptop?
- **Answer:** `ButterflyClassifierApp.findAvailablePort(8080)` attempts to bind a `ServerSocket` from `8080` up to `8129`, picks the first free port, starts `ButterflyWebServer` on that port, and displays the exact active URL (`http://localhost:<port>`) in the Swing window.

---

## Part 6: Future Scope & Rapid-Fire Questions (Slide 12)

### Q21. Why does `pom.xml` mention `onnxruntime` if you are currently calling Python?
- **Answer:** `onnxruntime` (`1.17.1`) is included in `pom.xml` as part of our planned architecture to run inference natively inside the JVM. Currently, the active runtime uses the TensorFlow/Keras Python bridge (`.keras`/`.h5`) because our training and dataset-curation pipeline is in TensorFlow, and migrating to pure JVM ONNX inference is our #1 future upgrade so users won't need Python installed at all.

### Q22. How would SQLite + JDBC improve the project?
- **Answer:** Right now the app is stateless regarding user observations — it classifies an image and displays info, without saving history. Adding SQLite via JDBC would let researchers store field sightings locally (species ID, timestamp, GPS location, confidence score, and notes) and export survey reports.

### Q23. Which design patterns or core Java OOP concepts did you apply?
- **Answer:**
  - **Enum with Lookup:** `Species` enum (`SPECIES_001`–`SPECIES_125`) with `getById()`.
  - **Encapsulation / Immutable DTOs:** `SpeciesInfo.Details` and `SpeciesModel.PredictionResult`.
  - **Strategy / Handler Pattern:** `HttpHandler` implementations (`StaticHandler`, `SpeciesApiHandler`, `ClassifyApiHandler`, `SampleImageHandler`) registered on `HttpServer` contexts.
  - **Background Worker & Thread Pool:** `SwingWorker` + `Executors.newFixedThreadPool(8)`.
  - **Resource Safety:** `try-with-resources` for sockets, file streams, and `BufferedReader`.

---

## Quick Tips for the Seminar Q&A
1. **Be clear on Java vs Python:** Emphasize that Java handles the desktop GUI, multi-threaded HTTP server, REST APIs, binary WebP header parsing, taxonomy store, and subprocess orchestration — Python is invoked purely as the TensorFlow inference worker.
2. **Don't mix up confidence vs accuracy:** When asked about `95.3%` and `54.1%` on Slide 9, immediately explain they are per-image confidence scores, and why Top-5 ranking helps with similar species.
3. **Highlight the Dataset Cleanup (Slide 11):** Examiners love hearing that you didn't blindly trust downloaded data — finding and quarantining `196` train-test leaks and `18` non-butterfly diagrams shows strong engineering rigor.
