# BankShield

> **A Multimodal Identity Verification & Anti-Spoofing Pipeline with Human-in-the-Loop Review for Digital Banking**

BankShield is an identity verification and deepfake fraud telemetry system designed for remote banking operations such as high-value loan sanctions, pension life-certificate proofing, and digital KYC onboarding. 

Rather than relying on an opaque, automated black-box decision engine, BankShield couples a **durable asynchronous background processing queue** with a **six-check biometric and forensic evaluation pipeline**. Model telemetry is presented side-by-side with original and processed evidence in an administrative review console, enabling human officers to make auditable, informed verification decisions.

---

## 🏛️ System Architecture

```mermaid
flowchart LR
    subgraph Client ["Client Browser (React)"]
        A[Guided Biometric Capture]
        B[Timed Video + Challenge Voice]
    end

    subgraph Backend ["Backend & Security (Flask)"]
        C[PyAV Container Timing Validator]
        D[CSRF & Scoped Access Layer]
        E[Durable SQLite Job Queue]
    end

    subgraph InferenceEngine ["Inference Engine (PyTorch / OpenCV)"]
        F1["Visual Deepfake (ViT)"]
        F2["Face Identity (YuNet + SFace)"]
        F3["Liveness (Chrominance rPPG)"]
        F4["Synthetic Speech (Wav2Vec2)"]
        F5["Speaker Match (WavLM)"]
        F6["Signature Forgery (ResNet-34)"]
    end

    subgraph OfficerConsole ["Human-in-the-Loop Review"]
        G[6 Independent Signals Dashboard]
        H[Officer Verdict & Audit PDF]
    end

    A --> D
    B --> C --> D --> E
    E --> InferenceEngine
    F1 & F2 & F3 & F4 & F5 & F6 --> G
    G --> H
```

---

## 🔍 The 6-Check Verification Pipeline

BankShield evaluates submitted identity evidence across visual, acoustic, physiological, and behavioral modalities using local pretrained neural networks:

| Check | Target Risk | Architecture / Pretrained Model | Inputs & Processing | Output Telemetry |
| :--- | :--- | :--- | :--- | :--- |
| **1. Visual Fake Detection** | Face swaps & generated video | Vision Transformer (`google/vit-base-patch16-224-in21k`) | Dual-view evaluation: 1.5x face crops + 1.8x context crops across 4 sampled frames | Fake probability (%) & view agreement flag |
| **2. Face Identity Match** | Identity mismatch / impersonation | OpenCV YuNet + SFace | Aligned live face crops compared against approved enrollment reference photos | Cosine similarity score (%) |
| **3. Physiological Liveness** | Static masks & presentation replay | Chrominance rPPG (Remote Photoplethysmography) | Temporal face ROI green/red channel chrominance extraction | Estimated Pulse Rate (BPM) / Inconclusive |
| **4. Synthetic Audio Fake** | Voice clones & TTS audio | HuggingFace Wav2Vec2 (`facebook/wav2vec2-base-960h`) | Butterworth bandpass filtered (80–7500 Hz) speech audio | Synthetic voice probability (%) |
| **5. Speaker Identity Match** | Impersonation / third-party speaker | Microsoft WavLM (`wavlm-base-plus-sv`) | Extracted X-vector embeddings compared against enrolled reference phrase | Cosine similarity score (%) |
| **6. Signature Forgery** | Traced or simulated signatures | ResNet-34 (CEDAR offline signature dataset) | Aspect-preserved signature bounding box crop | Forgery probability (%) & feature similarity (%) |

---

## 🛡️ Core Engineering Highlights

- **Hardware Presentation Timestamp (PTS) Validation (`video_validation.py`):** Uses PyAV to inspect container-level packet timestamps, decodable frame counts, and true presentation timestamps. Guarantees videos are 10–45s in length and prevents client-side playback rate tampering or frame injection.
- **Asynchronous Durable Job Queue (`worker.py`):** Decouples compute-heavy PyTorch model forward passes from the web server. Uses SQLite in Write-Ahead Logging (WAL) mode with explicit state machines (`queued` → `running` → `completed`/`failed`) and safe crash recovery.
- **Human-in-the-Loop Review Workflow:** Model outputs serve as forensic telemetry rather than automated approval gates. Final decisions require an authenticated officer verdict with mandatory rationale logging.
- **Security & Privacy Layer:**
  - Strict Cross-Site Request Forgery (CSRF) protection.
  - Salted `bcrypt` password hashing with administrative out-of-band approval for password resets.
  - Role-based media access control (`/media/` endpoints enforce session ownership).
  - Information asymmetry: Raw AI diagnostic scores are strictly restricted to admin officers, preventing adversarial attackers from probing decision boundaries.
- **Pinned Model Assets & Integrity (`model_catalog.py`):** All local model checkpoints and ONNX files are verified against pinned SHA-256 digests prior to initialization.

---

## ⚠️ Limitations & Ethical Considerations

BankShield is an academic engineering prototype and research system. Responsible deployment requires understanding its deliberate boundaries:

1. **Pretrained Checkpoint Integration:** Models are integrated pretrained weights (e.g., CEDAR signature classifier, HuggingFace audio models), not custom-trained foundation models.
2. **Static Signature Classification:** The signature model operates on static 2D pen strokes and cannot measure dynamic stroke velocity, pen pressure, or acceleration.
3. **Absence of Hardware-Level Anti-Spoofing:** The visual ViT is a frame-level deepfake classifier; it does not replace active IR structured-light sensors, depth cameras, or temporal challenge-response protocols.
4. **Experimental rPPG:** Remote photoplethysmography is lighting- and motion-sensitive. Inconclusive pulse extraction is treated as insufficient signal rather than automatic evidence of fraud.
5. **No Automated Decisions:** AI outputs are uncalibrated decision-support telemetry. A human officer is always required for the final verdict.

---

## 👥 Contributors & Roles

This project was developed by a team of three engineers:

- **Vaishnavi Muley** ([GitHub](https://github.com/vaishnavimuley)):
  - Model pipeline integration & inference optimization (`inference.py`, `legacy_analysis.py`).
  - Input conditioning, signature bounding-box normalization, and dual-crop visual evaluation.
  - Video presentation timing validation and PyAV integration (`video_validation.py`).
  - System testing, verification suites, and bug triage.
- **[Teammate 1 Name]**:
  - Backend infrastructure, Flask REST API endpoints, and SQLite schema migrations.
  - Asynchronous background worker (`worker.py`) and queue persistence.
  - CSRF authentication, session security, and role-based media access control.
- **[Teammate 2 Name]**:
  - Frontend development with React, Vite, and responsive CSS styling.
  - Client-side camera and audio capture workflows (hardware stream lifecycle, monotonic stopwatch).
  - Administrative telemetry dashboard, score explanation cards, and PDF audit generation.

---

## 🚀 Quickstart & Installation

### Prerequisites
- **OS:** Windows 10/11, macOS, or Linux
- **Python:** 3.12 (64-bit recommended)
- **Node.js:** v18+ (Optional: only needed if modifying or rebuilding frontend source)

### 1. Clone the Repository
```powershell
git clone https://github.com/<your-username>/BankShield.git
cd BankShield
```

### 2. Set Up Virtual Environment & Dependencies
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
```

### 3. Download Model Checkpoints (~1.3 GB)
```powershell
python setup_models.py
```
> This script verifies SHA-256 checksums and performs diagnostic forward passes for all models.

### 4. Initialize Database & Create Admin Account
```powershell
flask --app app create-admin
```

### 5. Start the Application
```powershell
python app.py
```
Open **`http://localhost:5000`** in Google Chrome or Microsoft Edge.

---

## 🧪 Running Automated Tests

Run the full pytest backend verification suite:
```powershell
python -m pytest -q tests
```

Optional React frontend component tests:
```powershell
cd frontend
npm ci
npm test
```

---

## 📂 Project Structure

```
BankShield/
├── app.py                  # Flask REST API, authentication & routing
├── inference.py            # Multimodal model loading & inference engine
├── legacy_analysis.py      # Face detection tracking & rPPG pulse extraction
├── video_validation.py     # PyAV presentation timing & frame validation
├── worker.py               # Durable SQLite background queue processor
├── model_catalog.py        # Model weights catalogue & pinned SHA-256 digests
├── setup_models.py         # Model download & forward-pass verification tool
├── requirements.txt        # Python dependency manifest
├── VALIDATION.md           # System validation & acceptance test record
├── docs/                   # Architecture diagrams, screenshots & documentation
│   ├── ARCHITECTURE.md     # Detailed architecture specification
│   └── README.md           # Documentation guide
├── frontend/               # React (Vite) frontend source code
├── static/react/           # Compiled production bundle (no Node required to run)
└── tests/                  # Pytest verification & security test suites
```

---

## 📄 License
This project is developed for educational, academic, and research demonstration purposes.
