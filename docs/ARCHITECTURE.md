# BankShield System Architecture

BankShield is a multimodal human-in-the-loop identity verification and fraud telemetry pipeline built for high-trust banking workflows (e.g., loan sanctioning, pension life-certificate proofing, and KYC).

---

## 1. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Client ["Client Browser (React / Vite)"]
        UI_Enroll["Live Camera & Audio Enrollment\n(Front/Left/Right Photos, Voice, Signature)"]
        UI_Verify["Verification Session\n(Timed Video 12–25s, Voice Challenge, Signature)"]
        UI_Status["Customer Status & PDF Download"]
    end

    subgraph Backend ["Backend Service (Flask + Waitress)"]
        API["REST API & CSRF Layer"]
        Auth["Session Auth & Bcrypt Hash"]
        MediaSec["Scoped Access Control\n(/media/ endpoints)"]
        VideoVal["PyAV Video Timing &\nDecodable Frame Validator"]
        JobQueue["Durable SQLite Job Queue\n(WAL Mode)"]
    end

    subgraph Worker ["Inference Worker Engine (worker.py)"]
        InferenceEngine["inference.py Pipeline"]
        
        subgraph Models ["Pretrained Inference Models"]
            M1["ViT Deepfake Classifier\n(Face Crop + Context)"]
            M2["OpenCV YuNet + SFace\n(Face Match Cosine Sim)"]
            M3["Chrominance rPPG\n(Pulse / BPM Extraction)"]
            M4["Wav2Vec2\n(Synthetic Audio Classifier)"]
            M5["WavLM Base+\n(Speaker X-Vector Sim)"]
            M6["ResNet-34 CEDAR\n(Signature Forgery Classifier)"]
        end
    end

    subgraph OfficerConsole ["Human Review Console (Admin)"]
        AdminDashboard["Application Review Queue"]
        TelemetryCards["6 Independent Scores &\nEvidence Playback"]
        DecisionAction["Officer Decision\n(Approve / Deny + Rationale)"]
    end

    UI_Enroll -->|Multi-step form| API
    UI_Verify -->|Upload Video, Audio, Signature| VideoVal
    VideoVal --> API
    API --> MediaSec
    API --> JobQueue
    JobQueue --> Worker
    Worker --> InferenceEngine
    InferenceEngine --> Models
    Models -->|6 Unfused Telemetry Signals| JobQueue
    JobQueue --> AdminDashboard
    AdminDashboard --> TelemetryCards
    TelemetryCards --> DecisionAction
    DecisionAction --> UI_Status
```

---

## 2. Multi-Stage Pipeline Details

### Step 1: Guided Biometric Enrollment
- **Facial Capture:** Client-side camera workflow captures Front, Left, and Right perspective frames directly from the webcam stream (no file upload permitted for live faces).
- **Voice Enrollment:** Language-selected audio recording of a predetermined passphrase.
- **Signature Reference:** High-resolution digital signature scan.
- **Admin Pre-Approval:** Each enrollment section (faces, voice, signature) must be individually approved by a human officer before the customer account becomes eligible for banking transactions.

### Step 2: Verification Challenge & Timing Validation
- When requesting a financial verification, the customer submits:
  1. A timed camera clip (guided 12–25 seconds; hardware-validated 10–45s).
  2. Spoken verification audio reciting a live challenge phrase and an expiring 6-digit code.
  3. A fresh signature sample.
- **Hardware Timestamp Validation (`video_validation.py`):** Uses PyAV to inspect container-level packet timestamps, decodable frame counts, and true presentation timestamps (PTS) to prevent playback injection or frame-rate spoofing.

### Step 3: Durable Asynchronous Queue (`worker.py`)
- Applications are enqueued into a SQLite task queue running in Write-Ahead Logging (WAL) mode.
- Worker threads process verification jobs asynchronously, isolating heavy PyTorch model inference from HTTP request-response cycles.
- Jobs record granular execution states (`queued` -> `processing` -> `completed` / `failed`).

### Step 4: The 6-Point Independent Model Telemetry
Rather than collapsing predictions into an opaque single score, BankShield computes six independent signals for human officer review:

| Check | Model / Method | Input | Output Metric |
| :--- | :--- | :--- | :--- |
| **Visual Fake Detection** | Vision Transformer (`google/vit-base-patch16-224-in21k`) | 4 temporal frames (1.5x face crop + 1.8x context crop) | Fake Probability (%) + View Disagreement Flag |
| **Facial Identity Match** | OpenCV YuNet + SFace | Aligned live face crops vs. enrolled reference photos | Cosine Similarity Score (%) |
| **Physiological Liveness** | Chrominance rPPG (Remote Photoplethysmography) | Temporal face ROI green/red channel chrominance | Estimated Pulse Rate (BPM) / Inconclusive |
| **Synthetic Audio Fake** | HuggingFace Wav2Vec2 (`facebook/wav2vec2-base-960h`) | Spoken audio waveform (Butterworth filtered) | Synthetic Voice Probability (%) |
| **Speaker Identity Match** | Microsoft WavLM (`wavlm-base-plus-sv`) | Audio x-vector embeddings vs. enrolled voice | Cosine Similarity Score (%) |
| **Signature Verification** | ResNet-34 (CEDAR offline signature weights) | Bounding-box cropped signature vs. reference | Forgery Probability (%) + Feature Similarity (%) |

### Step 5: Human Officer Decisioning & Security
- **No Automated Black-Box Rejections:** AI outputs provide diagnostic signals; the final verdict requires a logged human officer decision with a mandatory justification note.
- **Information Asymmetry:** Raw AI telemetry scores and forensic flags are accessible strictly by authorized officers. Customers only see high-level status updates (`Pending`, `Approved`, `Disapproved`), preventing adversaries from iteratively probing threshold boundaries.
- **Audit & Export:** Approved/disapproved verifications generate an immutable audit PDF containing timestamped officer notes and application metadata.
