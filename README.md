# VERIFEX

**Document forensics and signed-issuer verification for PDFs and images.**

VERIFEX helps reviewers inspect certificates, invoices, receipts, and bills for signs of editing. It extracts text, highlights suspicious regions, and builds a signed forensic report. Institutions can also register original documents and share a QR link so anyone can check an uploaded copy against the signed record.

[Quick start](#quick-start) · [Features](#features) · [Analysis pipeline](#analysis-pipeline) · [Datasets and evaluation](#datasets-and-evaluation) · [APIs and integrations](#apis-and-integrations)

## Features

| Feature | What you can do |
| --- | --- |
| **Document analyzer** | Submit a PDF, JPEG, PNG, or WebP up to 10 MiB. PDFs must be unlocked and contain 1–8 pages. Images must be single-frame. Track live progress and reanalyze a saved upload while keeping the previous report. |
| **Evidence viewer** | Inspect extracted text and fields, OCR boxes, OpenCV findings, and U-Net heatmaps or masks. See which engines contributed and open previous analyses from your workspace. |
| **Forensic reports** | Download a signed PDF with the verdict, visual findings, and issuer check. Verify the report with its detached signature or ask follow-up questions using the report assistant. |
| **Institutional issuance** | Register an original, sign its fingerprint and canonical issuance fields, and share the public verification link or QR code. Check submitted copies and see whether the issuance record was revoked. |
| **Accounts and access** | Use Clerk with Google or Apple, local password sign-in, or a guest demo workspace. Verifiers own their analyses. Institutions can issue documents, and administrators manage roles and review security events. |
| **Demo and model performance** | Explore genuine, modified, unknown, and model-failure scenarios with fictional documents. Inspect recorded metrics and see where the detector missed edits or flagged genuine pages. |

| Synthetic original | Edited grade | Ground-truth mask |
| :---: | :---: | :---: |
| <img src="ml/samples/original/synth-00023.png" width="245" alt="Synthetic certificate with grade B"> | <img src="ml/samples/tampered/synth-00023.png" width="245" alt="Same synthetic certificate with grade changed to A plus"> | <img src="ml/samples/masks/synth-00023.png" width="245" alt="Ground-truth mask marking the edited grade region"> |

## Quick start

Use 64-bit Python 3.12 or 3.13 and Node.js 22. From the repository root in Windows PowerShell, install the dependencies and start with SQLite.

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt -r backend/requirements-ocr.txt
.\.venv\Scripts\python.exe -m pip install --index-url https://download.pytorch.org/whl/cpu 'torch>=2.8,<3'
npm.cmd --prefix frontend ci
.\.venv\Scripts\python.exe backend/setup_env.py
.\run.ps1 -LocalDatabase
~~~

Open [VERIFEX](http://localhost:3000) and choose **Analyze a document** to sign in, or open the [live demo lab](http://localhost:3000/demo) for a fictional sample. The setup script generates the local application secret and encryption key. The supplied [checkpoint](ml/models/best_model.pth) and [document classifier](ml/models/document_assessment.json) run on CPU without downloading the training datasets.

For macOS or Linux, install the dependencies in a virtual environment and run `bash ./run.sh --local-database`. To use Supabase PostgreSQL, set `DATABASE_URL` in the root `.env` and start without the local database flag. Docker Compose also supports both databases. PaddleOCR is optional for local development. Auto mode can fall back to installed Tesseract or visible embedded PDF text. [Setup and troubleshooting](documentation/SETUP.md) · [Docker and operations](documentation/OPERATIONS.md)

<details>
<summary>Run the shipped model from the command line</summary>

~~~powershell
.\.venv\Scripts\python.exe -m ml.inference.predict ml/samples/tampered/synth-00023.png --out .verifex/model-outputs
~~~

The command prints the model version, page scores, and regions as JSON and writes page heatmaps and masks to the output directory.

</details>

## Analysis pipeline

~~~mermaid
flowchart TD
    A["Upload PDF or image"] --> B["Validate and encrypt upload"]
    B --> C["Queue analysis and render pages"]
    C --> D["Extract text and fields with OCR"]
    D --> E["OpenCV and texture anomaly checks"]
    E --> F["Balanced U-Net scores and localization"]
    F --> G["Document verdict classifier"]
    G --> H["Optional Gemini visual evidence"]
    H --> I["Combine verdict and evidence"]
    B --> J["Match SHA-256 to issuer record"]
    J --> K["Check Ed25519 signature and revocation"]
    K --> I
    I --> L["Local explanation or optional Groq"]
    L --> M["Save encrypted result and export signed PDF"]
~~~

- **Render and measure.** FastAPI stores the encrypted upload and returns a job ID. A worker renders its pages with PyMuPDF or Pillow, extracts text, and uses OpenCV to mark texture, text-height, JPEG compression, and possible copy-move anomalies. The UI receives progress through server-sent events.
- **Assess visible editing.** The `mixed-unet-v3` checkpoint uses letterboxed 320 × 320 RGB input plus a grayscale residual channel. It produces a score and a localization map per page. A separate gradient-boosted tree classifier uses U-Net features, localization output, and scan statistics. The document score takes the highest page assessment. Configured Gemini observations can adjust the visual verdict within a bounded range.
- **Check registered originals.** VERIFEX compares the SHA-256 fingerprint of the uploaded bytes with the issuer record and checks its Ed25519 signature and revocation status. A valid, unrevoked match verifies the registered version. Resaving or rescanning can change the fingerprint.
- **Deliver the evidence.** The report brings together the findings and verification result. Groq can explain the saved evidence when configured. VERIFEX uses AES-256-GCM to protect stored uploads, reports, private issuer metadata, and issuer keys. [Architecture and access controls](documentation/ARCHITECTURE.md)

## Datasets and evaluation

The shipped checkpoint used **12,491 training pages**, **5,586 matched crop views**, and **2,239 validation pages**. The held-out test set contains **3,059 pages**. These are counts for the VERIFEX run.

| Source | Train | Validation | Test | How it was used |
| --- | ---: | ---: | ---: | --- |
| AIForge-Doc v2 | 4,166 | 702 | 1,225 | Paired original and edited documents. Matched pages stay together and the official test split is reserved. [Dataset card](https://huggingface.co/datasets/Scam-AI/AIForge-Doc-v2) |
| Kriyam TamperFlow | 1,026 | 241 | 338 | Genuine and altered documents across C0, C2, and C4 compression tiers. Views from one document stay in the same split. [Dataset card](https://huggingface.co/datasets/kriyam-ai/kriyam-tamperflow) |
| DocTamper | 5,899 | 996 | 1,196 | Sampled LMDB pages supply pixel-level supervision. The VERIFEX test subset contains altered pages only. [Project and dataset access](https://github.com/qcf-568/DocTamper) |
| VERIFEX synthetic certificates | 1,400 | 300 | 300 | Generated originals, localized edits, and ground-truth masks. Splits group pages by template family. [Sample manifest](ml/samples/manifest.jsonl) |

Dataset archives and processed training data are used for retraining and evaluation. The repository includes the model artifacts, evaluation outputs, and a small set of synthetic examples. The [model card](documentation/ML.md) explains how to obtain the sources and regenerate the inputs under their respective terms.

### Held-out page results

| Metric on all 3,059 pages | Balanced U-Net cutoff | Document verdict classifier |
| --- | ---: | ---: |
| Accuracy | 55.0% | 53.5% |
| Balanced accuracy | 51.7% | 56.0% |
| ROC-AUC | 0.526 | 0.568 |
| Recall on altered pages | 58.6% | 50.7% |
| False-positive rate on genuine pages | 55.2% | 38.6% |

The test set contains 795 genuine and 2,264 altered pages. Balanced accuracy averages the detection rates for both classes. The verdict classifier reduced false alerts at the selected thresholds and caught fewer altered pages. These figures describe the local models on the recorded test set. Visual confidence reflects model support around the decision threshold. [U-Net metrics](ml/results/metrics.json) · [Verdict classifier results](ml/models/document_assessment.json)

| Source | U-Net result | Verdict classifier result |
| --- | --- | --- |
| AIForge-Doc v2 | ROC-AUC 0.502 · accuracy 50.2% | ROC-AUC 0.500 · accuracy 49.9% |
| Kriyam TamperFlow | ROC-AUC 0.909 · accuracy 90.5% | ROC-AUC 0.921 · accuracy 91.4% |
| DocTamper | Recall 43.7% | Recall 39.8% |
| VERIFEX synthetic certificates | ROC-AUC 0.833 · accuracy 79.7% | ROC-AUC 0.816 · accuracy 80.0% |

Both models performed near chance on AIForge-Doc v2. On TamperFlow, the verdict classifier still flagged 27.3% of genuine pages. DocTamper supports measuring recall in this evaluation because the subset contains only altered pages. A visual verdict is evidence for review. A valid issuer signature and matching fingerprint independently verify the registered bytes.

| U-Net confusion matrix | U-Net precision–recall curve |
| :---: | :---: |
| <img src="ml/results/confusion_matrix.png" width="390" alt="Held-out U-Net confusion matrix on 3,059 pages"> | <img src="ml/results/precision_recall.png" width="390" alt="Held-out U-Net precision–recall curve"> |

[Training curves](ml/results/training_curves.png) · [Training and evaluation instructions](documentation/ML.md)

## APIs and integrations

| Service or component | Use in VERIFEX | Configuration |
| --- | --- | --- |
| **FastAPI REST and SSE** | Handles sessions, uploads, progress events, issuer verification, and reports. Next.js proxies the same-origin `/api/*` routes. | `PUBLIC_URL`, `API_ORIGIN` |
| **Google Gemini API** | Optional visual observations from rendered page images. [Gemini image API](https://ai.google.dev/gemini-api/docs/image-understanding) | `GEMINI_API_KEY`, `GEMINI_MODEL` |
| **Groq API** | Optional explanations and report Q&A from structured evidence, including relevant extracted fields. [Groq chat API](https://console.groq.com/docs/text-chat) | `GROQ_API_KEY`, `GROQ_MODEL` |
| **Clerk** | Optional Google and Apple sign-in. FastAPI validates the Clerk session and enforces workspace roles. [Clerk social connections](https://clerk.com/docs/guides/configure/auth-strategies/social-connections/overview) | `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` |
| **Supabase PostgreSQL or SQLite** | Stores users, issuance, audit events, and the durable analysis queue via SQLAlchemy. Alembic applies migrations on startup. [Database setup](documentation/SETUP.md#choose-a-database-and-start) | `DATABASE_URL` |
| **Local OCR, vision, and reporting** | PaddleOCR or Tesseract extracts text. OpenCV and scikit-learn measure visual signals, PyTorch runs the U-Net, and ReportLab generates PDFs. | `OCR_ENGINE`, `TESSERACT_CMD` |

### Common endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /api/analyses` | Queue a multipart document upload and receive a job ID with HTTP 202. |
| `GET /api/analyses/{job}/events` | Stream analysis progress over SSE. |
| `GET /api/analyses/{job}` | Read an owned result. Use `/pages/{page}` for individual image layers. |
| `GET /api/analyses/{job}/report.pdf` | Download the signed report. Use `?signature=true` for its detached signature. |
| `POST /api/certificates` | Register and sign an original as an institution or administrator. |
| `GET /api/verify/{ref}`, `POST /api/verify/{ref}` | Read a public issuance record or submit a file for fingerprint comparison. |
| `POST /api/reports/verify` | Verify a PDF report with its detached signature. |
| `GET /api/ai/model-performance`, `GET /api/health` | Inspect checkpoint metadata, recorded metrics, and service health. |

Write requests use `X-Verifex-Request: 1` and a valid `Content-Length`. Protected endpoints also require an authorized session. [Full API reference and upload example](documentation/API.md) · [Local Swagger UI](http://localhost:3000/api/docs)

## Project layout

| Path | Contents |
| --- | --- |
| `frontend/` | Next.js and React workspace, TypeScript API client, evidence viewer, and admin UI |
| `backend/` | FastAPI service, analysis worker, migrations, issuer registry, and tests |
| `ml/models/` | Deployed U-Net checkpoint, configuration, and verdict classifier |
| `ml/results/` and `ml/samples/` | Evaluation artifacts, manifests, and synthetic examples |
| `ml/scripts/`, `ml/training/`, and `ml/inference/` | Data preparation, training, evaluation, and CLI inference |
| `documentation/` | [Setup](documentation/SETUP.md) · [Workflows](documentation/WORKFLOWS.md) · [Architecture](documentation/ARCHITECTURE.md) · [API](documentation/API.md) · [Model card](documentation/ML.md) · [Operations](documentation/OPERATIONS.md) · [Demo](documentation/DEMO.md) |

The [GitHub Actions workflow](.github/workflows/ci.yml) runs the backend tests and the frontend production build.
