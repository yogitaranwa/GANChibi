# GAN Chibi — Technical Documentation

## Project Overview

**GAN Chibi** is an async image-generation service built around a custom-trained **Generative Adversarial Network (GAN)**. The stack exposes a **FastAPI** HTTP API with a **vanilla HTML/CSS/JavaScript** frontend, persists job metadata in **Supabase (PostgreSQL)**, offloads inference to a **RabbitMQ**-backed worker process, and uploads finished images to **Cloudinary**. Generated outputs are **256×256 RGB** anime-style faces produced by a **PyTorch** `Generator256` loaded from `generator_256_256_3.pth`.

---

## Architecture Overview

### System Architecture

- **API & static hosting**: FastAPI (`src/fastapi/api_main.py`) serves REST routes and mounts `static/` at `/static`; `GET /` returns `index.html`.
- **Frontend**: Single-page UI — `static/index.html`, `static/styles.css`, `static/app.js` (no framework).
- **Job queue**: RabbitMQ (`pika`); publisher in `src/queue/publisher.py`, consumer in `src/worker/image_worker.py`.
- **Inference**: PyTorch generator in `src/inference/utils/gan_model_inference_utils.py`; batch job path in `src/inference/gan_model_inference_image.py`.
- **Optional GIF pipeline**: Latent interpolation and `imageio` export in `src/inference/gan_model_inference_gif.py` (GIF **queue publisher** exists; the bundled worker **only consumes** the image queue — see *Scope Notes*).
- **Metadata**: Supabase client in `src/database_operation/metadata_db.py`; table name from `config/config.yaml`.
- **Media**: Cloudinary uploads from tensors in `src/database_operation/media_storage.py`.
- **Configuration**: `config/config.yaml` plus environment variables (secrets).
- **Container**: `Dockerfile` installs CPU PyTorch wheels, copies `src`, `config`, `static`, `model`, and runs **worker + Uvicorn** in one container.

### Communication Flow

```
Browser (GAN Chibi Studio)
  → POST /generate/image  { num_images }
           ↓
    FastAPI: UUID job_id, insert Supabase (pending), publish RabbitMQ
           ↓
    Response 202 { job_id, status: "pending" }
           ↓
    Browser: poll GET /job/{job_id}/details every 2s
           ↓
RabbitMQ → image_worker: PROCESSING → GAN infer → Cloudinary → COMPLETED + output_paths
           ↓
    Browser: receives output_paths (HTTPS URLs), renders <img> grid
```

### Request–Response Pipeline (Image Job)

```
1. Client submits JSON body with num_images (1–5).
2. API creates job_id, writes row to Supabase with job_status = pending.
3. API publishes JSON message { job_id, num_images, type: "image" } to durable queue.
4. API returns 202 with job_id and pending status.
5. Worker receives message, sets job_status = processing.
6. Worker runs job_generate_image → tensors → local PNG files + Cloudinary uploads.
7. Worker sets job_status = completed and stores output_paths (URL list), or failed on exception.
8. Client polls /job/{id}/details until status is completed or failed, then displays images or error.
```

---

## Technology Stack

### Backend & Worker

| Technology | Version (pinned) | Purpose |
|------------|------------------|---------|
| **Python** | 3.10 (Docker base) | Runtime |
| **FastAPI** | 0.115.12 | HTTP API, routing, Pydantic models |
| **Uvicorn** | 0.35.0 | ASGI server |
| **Pydantic** | 2.12.5 | Request/response validation |
| **PyTorch** | 2.5.0 | GAN inference |
| **Torchvision** | 0.20.0 | `save_image`, tensor utilities |
| **PyYAML** | 6.0.3 | `config/config.yaml` loading |
| **pika** | 1.3.2 | RabbitMQ client |
| **supabase** | 2.27.2 | Supabase / PostgREST client |
| **python-dotenv** | 1.0.0 | `.env` loading |
| **cloudinary** | 1.44.1 | Image upload API |
| **Pillow** | 10.4.0 | PNG encoding for upload buffer |
| **NumPy** | 1.26.4 | Numeric array bridge for GIF frames |
| **imageio** | 2.37.2 | GIF writing (GIF pipeline) |

### Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **HTML5** | — | Structure, accessibility hooks |
| **CSS3** | — | Layout, theme, animations (`prefers-reduced-motion` supported) |
| **JavaScript (ES modules-free)** | — | Form handling, `fetch`, polling, DOM updates |
| **Google Fonts** | — | Fraunces + Kulim Park (declared in `styles.css`) |

### External Services

| Service | Purpose | Auth / Config |
|---------|---------|----------------|
| **Supabase** | Job metadata table | `DEMO_SUPABASE_URL`, `DEMO_SUPABASE_KEY` |
| **RabbitMQ** | Task queue | `RABBITMQ_HOST` (AMQP URL for `pika.URLParameters`) |
| **Cloudinary** | Hosted image URLs | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |

---

## Database Schema (Supabase)

### Table

The application targets a single table whose name is **`generated_images_metadata`** by default (`metadata_database.supabase_table_name` in `config/config.yaml`). Column expectations inferred from insert/update code:

```
generated_images_metadata  (logical schema — align with your Supabase table)
├── job_id             text / uuid     PRIMARY KEY (unique per job)
├── job_created_at     timestamptz / text   ISO insert time
├── number_of_images   integer                Batch size requested
├── job_status         text                   pending | processing | completed | failed
├── job_updated_at     timestamptz / text   (optional on insert; set on updates)
├── job_completed_at   timestamptz / text   Set when status is completed or failed
└── output_paths       jsonb / text / array List of Cloudinary secure URLs (or JSON string)
```

**Behaviour notes**

- `insert_image_generation_metadata_record` sends: `job_id`, `job_created_at`, `number_of_images`, `job_status`.
- `update_job_status` always sets `job_status`, `job_updated_at`; adds `output_paths` when provided; sets `job_completed_at` when status (uppercased) is `COMPLETED` or `FAILED` — compatible with lowercase enum values from `JobStatus`.
- `get_image_generation_metadata_record` selects `*` filtered by `job_id`.
- If `output_paths` is returned as a JSON string, `GET /job/{job_id}/details` attempts `json.loads` to normalize to a list.

---

## Authentication & Authorization

### Current Model

- **No end-user authentication** is implemented on the FastAPI layer: `POST /generate/image`, `GET /job/{job_id}`, and `GET /job/{job_id}/details` are **unauthenticated** as shipped.
- **Service credentials** (Supabase keys, RabbitMQ URL, Cloudinary secrets) are **server-side only** via environment variables.
- **Operational recommendation** for public deployments: place the API behind a reverse proxy with TLS, rate limiting, API key or OIDC, and network restriction on AMQP/Supabase dashboards.

---

## API Endpoints

### Base URLs

| Environment | URL |
|-------------|-----|
| **Local** | `http://localhost:8080` (or `PORT` in Docker) |
| **Static assets** | `http://localhost:8080/static/...` |

### Routes

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/` | Serves `static/index.html` | No |
| GET | `/static/*` | Static files (CSS, JS) | No |
| POST | `/generate/image` | Creates job, enqueues work | No |
| GET | `/job/{job_id}` | Returns `{ job_id, status }` from DB | No |
| GET | `/job/{job_id}/details` | Returns job_id, status, num_images, output_paths | No |

### POST `/generate/image`

- **Status code**: `202 Accepted`
- **Body** (JSON):

```json
{
  "num_images": 3,
  "status": "pending"
}
```

- **Constraints**: `num_images` must satisfy `1 ≤ num_images ≤ 5` (`ImageGenerationRequest`). The `status` field defaults to `pending` on the model and matches `JobStatus.PENDING.value`.

- **Response** (JSON):

```json
{
  "job_id": "uuid-string",
  "status": "pending"
}
```

### GET `/job/{job_id}`

- **Response**: `JobResponse` — `job_id` and `job_status` value from the first matching row.
- **Note**: If no row exists, the Supabase client may return empty `data`; the current code assumes `response.data[0]` exists (operationally ensure callers use valid IDs or harden this path).

### GET `/job/{job_id}/details`

- **404**: If no record for `job_id`.
- **Response** (`JobDetailsResponse`):

```json
{
  "job_id": "uuid-string",
  "status": "processing",
  "num_images": 3,
  "output_paths": ["https://res.cloudinary.com/...", null]
}
```

`output_paths` entries may be `null` if an upload failed for that slot.

---

## GAN Image Generation Pipeline

### Generator Architecture (`Generator256`)

- **Latent dimension**: 512 (constructor default; must stay consistent with trained `generator_256_256_3.pth`).
- **Head**: `Linear` → `Unflatten` to `512×4×4`, `BatchNorm2d`, `ReLU`.
- **Upsampling**: Six blocks of `ConvTranspose2d(4, stride 2)` + `BatchNorm2d` + `ReLU`, channel pattern `512→512→256→256→128→64→32`.
- **Output**: `Conv2d(32→3, kernel 3)` + `Tanh` → RGB in **[-1, 1]** before post-processing.

### Inference Steps (`job_generate_image`)

```
1. Sample z ~ N(0, I) with shape (num_images, LATENT_DIM) on DEVICE.
2. Forward through generator (eval, no_grad).
3. Normalize from Tanh range: images = (images + 1) / 2, clamp to [0, 1].
4. For each index i:
     save_image to {output_dir}/{job_id}_{i}.png
     upload_image_to_cloudinary(images[i]) → HTTPS URL
5. Return list of URLs (may contain None if upload errors).
```

### Device Selection

- `DEVICE` is `cuda` if available, else `cpu` (`gan_model_inference_utils.py`).
- **Dockerfile** installs **CPU** PyTorch wheels from `download.pytorch.org/whl/cpu`.

### GIF / Latent Interpolation (Supporting Module)

- `job_generate_gif(job_id)` interpolates between two random latent vectors with `torch.linspace`, renders frames, writes a GIF under `output_gif_dir_256_256_3` via `imageio.mimsave`.
- `publish_gif_job` can publish to `gif_generation_queue`, but **`image_worker.py` only registers a consumer on `image_generation_queue`** and never calls `job_generate_gif`. Treat GIF as **library-ready**, not fully wired in the default worker.

---

## Frontend Architecture

### Page Structure

```
index.html
├── Decorative layers (noise, ambient glow)
├── header.site-header (brand, repo link, status pill)
├── main.layout
│   ├── section.hero-panel (copy, form, status card)
│   └── section.gallery-panel (grid of images / placeholders)
└── footer.site-footer (attribution + repo)
```

### Client Logic (`app.js`)

| Concern | Implementation |
|---------|----------------|
| **Count sync** | Number input + range slider capped **1–5** (`syncCount`) |
| **Submit** | `POST /generate/image` with `{ num_images }` |
| **Polling** | `setInterval(..., 2000)` + immediate `pollStatus()` |
| **Status UI** | Maps API `status` string to copy, progress bar, rainbow blink line |
| **Gallery** | Placeholder cards → `output_paths` mapped to `<img loading="lazy">` |
| **Errors** | Failed HTTP, failed job, or missing URLs surfaced in `#error-text` |

### Styling Notes (`styles.css`)

- Dark theme, CSS variables, glass-style panels, Fraunces + Kulim Park.
- Indeterminate progress animation during pending/processing/submitting.
- `prefers-reduced-motion: reduce` dampens animations.

---

## Key Features Implementation

### 1. Async Job Creation

- FastAPI never runs GAN inference inline; it only records state and publishes to RabbitMQ, keeping request latency low and enabling horizontal worker scaling.

### 2. Durable Queue Messaging

- `basic_publish` uses `delivery_mode=2` (persistent messages).
- Queue is declared `durable=True` on both publisher and consumer.

### 3. Worker Prefetch

- `basic_qos(prefetch_count=1)` ensures one in-flight message per consumer for back-pressure.

### 4. Dual Persistence

- **Supabase**: authoritative job status and output URL list.
- **Local disk**: PNG files under `output_dir_256_256_3` per job index (in addition to Cloudinary).

### 5. Frontend Polling Model

- Simple interval polling (no WebSockets). Suitable for low-to-moderate concurrency; consider SSE/Webhooks if many clients poll simultaneously.

---

## Security Measures

### Implemented

- **Secrets in environment**: Supabase, RabbitMQ, Cloudinary credentials are not hard-coded in the repository.
- **Supabase**: Uses service-role–style key from env (`DEMO_SUPABASE_KEY` naming is historical; treat as privileged).

### Gaps / Hardening Opportunities

- **No auth** on generation endpoints (any client who can reach the API can enqueue jobs).
- **No rate limiting** in application code.
- **Error surfaces**: Worker prints stack traces to stdout; API prints DB insert responses; avoid exposing raw server logs in production.
- **CORS**: Default FastAPI CORS — tighten when frontend is on a separate origin.
- **Job ID guessing**: UUIDs reduce enumeration risk; still rely on network policy for sensitive deployments.

---

## Project Structure

```
GANChibi/
├── config/
│   ├── config.yaml              # Model paths, queue names, table name, Cloudinary folder
│   └── yaml_utils.py            # read_yaml / write_yaml / update_yaml_param
├── docs/
│   └── TECHNICAL DOCUMENTATION.md
├── model/
│   └── generator_256_256_3.pth  # Trained generator weights
├── src/
│   ├── core/
│   │   └── job_enum.py          # JobStatus string enum
│   ├── database_operation/
│   │   ├── media_storage.py     # Cloudinary upload / HTTP retrieve
│   │   └── metadata_db.py       # Supabase CRUD for jobs
│   ├── fastapi/
│   │   └── api_main.py          # FastAPI app, routes, static mount
│   ├── inference/
│   │   ├── gan_model_inference_image.py
│   │   ├── gan_model_inference_gif.py
│   │   └── utils/
│   │       └── gan_model_inference_utils.py
│   ├── queue/
│   │   └── publisher.py         # RabbitMQ publish helpers
│   └── worker/
│       └── image_worker.py      # Consumer process
├── static/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## Environment Variables

### Required for full stack

```bash
DEMO_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
DEMO_SUPABASE_KEY=your_service_or_anon_key

RABBITMQ_HOST=amqps://user:pass@host:5671/vhost

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### Optional / deployment

```bash
PORT=8080
```

**YAML config** (`config/config.yaml`) holds non-secret settings: model path, latent size, local output directories, queue names, Supabase **table name**, Cloudinary **folder** name.

---

## Development Workflow

### Local Python (API + worker in separate terminals)

Prerequisites: Python 3.10+, RabbitMQ reachable, Supabase table created, Cloudinary account, checkpoint file `model/generator_256_256_3.pth`.

```bash
cd GANChibi
python -m venv .venv
.venv\Scripts\activate
pip install --extra-index-url https://download.pytorch.org/whl/cpu -r requirements.txt
```

**Terminal A — worker**

```bash
set PYTHONPATH=.
python -m src.worker.image_worker
```

**Terminal B — API** (from repo root so `config/config.yaml` resolves)

```bash
set PYTHONPATH=.
uvicorn src.fastapi.api_main:app --reload --host 0.0.0.0 --port 8080
```

Open `http://localhost:8080`.

### Docker

```bash
docker build -t ganchibi .
docker run --env-file .env -p 8080:8080 ganchibi
```

The container starts `image_worker` in the background and `uvicorn` in the foreground (`Dockerfile` `CMD`).

---

## Build & Deployment

### Docker Image

- Base: `python:3.10-slim-bullseye`
- System deps: `libgl1`, `libglib2.0-0`, `ffmpeg` (ffmpeg useful for media tooling; GIF path uses `imageio`).
- PyTorch installed from CPU wheel index in `requirements.txt` step.

### Process Model

| Process | Role |
|---------|------|
| **uvicorn** | HTTP, static files, enqueue jobs |
| **image_worker** | Dequeue, GAN inference, Cloudinary, Supabase updates |

**Scaling**: Run additional worker containers pointing at the same RabbitMQ queue; ensure Supabase row updates remain per-`job_id`.

---

## Testing Considerations

### Manual / Integration

- **Health**: `GET /` returns HTML; exercise `POST /generate/image` and poll `/job/.../details`.
- **Queue**: Purge queue and verify job stays `pending` if no worker.
- **Cloudinary failure**: Missing env or upload error yields `None` in `output_paths`; UI shows per-slot error cards.
- **Validation**: `num_images=0` or `6` → `422` from FastAPI.
- **Latency**: First inference after container start includes model load (modules initialize generator at import time).

### Suggested automated tests (not present in repo)

- Unit tests for `read_yaml` edge cases.
- Mock Supabase and `publish_image_job` for API contract tests.
- Mock model forward pass for shape smoke tests.

---

## Data Flow Example — Successful Batch

```
User sets batch size 3 → Submit
  → POST /generate/image
  → DB row pending, RabbitMQ message enqueued
  → 202 { job_id, pending }

Worker consumes:
  → status processing
  → GAN generates 3 tensors
  → 3× save_image locally, 3× Cloudinary upload
  → status completed, output_paths = [url1, url2, url3]

Browser polls:
  → GET .../details returns completed + URLs
  → JS replaces placeholders with <img src=url>
```

---

## Error Handling

### API

- `get_image_generation_job_details`: raises `HTTPException(404)` if job missing.
- JSON decoding of `output_paths` falls back to single-element list on parse failure.

### Worker

- Try/except around message handling: on failure, `update_job_status(..., failed)`, `basic_nack(..., requeue=False)` to avoid poison-loop retries unless operations are idempotent.

### Frontend

- `fetch` errors and non-OK responses become user-visible messages; polling timer cleared on terminal states.

---

## Performance Considerations

- **Generator loaded once** at worker import — amortized cost across jobs.
- **Prefetch 1** prevents memory spikes from prefetching many large messages.
- **Polling interval 2s** trades UX smoothness vs server load; tune per deployment.
- **CPU inference** in default Docker image — GPU hosts should use CUDA PyTorch wheels and NVIDIA runtime separately.

---

## Future Enhancement Possibilities

- JWT/API-key middleware and per-user quotas.
- Dedicated **GIF worker** consuming `gif_generation_queue`.
- Webhook or SSE for job completion instead of polling.
- Health/readiness routes for orchestrators (`/health`, `/ready`).
- Structured logging (JSON) + metrics (Prometheus).
- Integration tests in CI.
- Harden `GET /job/{job_id}` for empty `data`.

---

## Key Dependencies Explained

| Package | Role |
|---------|------|
| **FastAPI** | Declarative routes, automatic OpenAPI (available at `/docs` in dev) |
| **pika** | Blocking AMQP client for simple worker loops |
| **supabase-py** | PostgREST wrapper for CRUD |
| **cloudinary** | Upload streaming buffers without public disk |
| **torch** | Tensor computation and checkpoint loading (`weights_only=True`) |

---

## Business Logic Summary

### Entities

1. **Job**: Identified by `job_id` (UUID string); tracks lifecycle and storage URLs.
2. **Image batch**: `number_of_images` between 1 and 5 inclusive (API enforced).
3. **Output**: Ordered list of Cloudinary HTTPS URLs parallel to generation indices.

### Rules

1. API accepts at most **5** images per job (`Field(le=5)`).
2. Status transitions: `pending` → `processing` → `completed` **or** `failed`.
3. `output_paths` written only on successful worker completion path (list may contain `None` if upload fails).
4. Frontend batch size must match API limits (UI caps at 5).

---

## API Response Shapes

### POST `/generate/image` — 202

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "pending"
}
```

### GET `/job/{job_id}/details` — 200

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "num_images": 3,
  "output_paths": [
    "https://res.cloudinary.com/demo/image/upload/v1/....png",
    "https://res.cloudinary.com/demo/image/upload/v1/....png",
    "https://res.cloudinary.com/demo/image/upload/v1/....png"
  ]
}
```

### Validation error — 422 (example)

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "num_images"],
      "msg": "Input should be less than or equal to 5",
      "input": 9,
      "ctx": { "le": 5 }
    }
  ]
}
```

---

## Context for Understanding

### What Defines This Project

1. **Async ML serving** pattern: HTTP only orchestrates; **RabbitMQ + worker** runs GPU/CPU-heavy generation.
2. **Cloud-first artifacts**: Primary deliverable to clients is **Cloudinary URLs**, not local files.
3. **Single-table Supabase metadata** model keyed by `job_id`.
4. **Monolithic container** option co-hosting API and one worker for small deployments.

### Technical Highlights

- FastAPI + Pydantic v2 models with enum status values serialized as lowercase strings.
- Custom **ConvTranspose2d** GAN with **Tanh** output and standard `[0,1]` remap for storage.
- Vanilla frontend with **polling** synchronization.

### Common Analysis Entry Points

| File | Why open it |
|------|-------------|
| `api_main.py` | Routes, models, static mounting |
| `image_worker.py` | Ack/nack behaviour, status transitions |
| `gan_model_inference_image.py` | Training-facing hyperparameters vs job path |
| `metadata_db.py` | Exact columns touched |
| `app.js` | Polling and UI state machine |

---

## Scope Notes (Honest Limitations in Shipped Tree)

- **GIF queue** is published via `publish_gif_job` but **no FastAPI route** calls it in `api_main.py`, and **no consumer** binds to `gif_generation_queue` in `image_worker.py`.
- **`GET /job/{job_id}`** does not guard empty Supabase results.
- **`generate_images`** in `gan_model_inference_image.py` is a **utility** path (random filenames) separate from **`job_generate_image`** used by the worker.
- **Config key** `output_gif_dir_256_256_3` points at a `.gif` filename in YAML whereas code uses it as a directory path root for `makedirs` / saves — verify folder layout when enabling GIF features.

---

## Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pika Documentation](https://pika.readthedocs.io/)
- [Supabase Python Client](https://supabase.com/docs/reference/python/introduction)
- [Cloudinary Upload API](https://cloudinary.com/documentation/image_upload_api_reference)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)

---

**Last Updated**: May, 2026  
**Documentation version**: 1.0.0  
**Author**: [Yogita Kumari](https://github.com/yogitaranwa)