<div align="center">

### GAN Chibi
<p align="center">
  <b>Generate synthetic chibi-style images on demand; FastAPI, RabbitMQ workers, Supabase metadata, Cloudinary media and a polished browser UI.</b>
</p>
</div>

**GAN Chibi** is a **full-stack ML serving demo**: a **PyTorch** generator (`Generator256`, 256×256 RGB) produces **anime-style faces** behind a **FastAPI** API, while a **vanilla HTML/CSS/JS** studio polls for results. Heavy work never blocks HTTP; jobs land in **RabbitMQ**, a **worker** runs inference, **Cloudinary** stores public image URLs and **Supabase** tracks each job’s lifecycle.

**Clone** the repo, add a **`.env`** with your service credentials and run **locally** or with **Docker** (see below). Routes, Supabase schema, env vars, worker behaviour and ML contracts are covered in the **[technical documentation](docs/TECHNICAL%20DOCUMENTATION.md)**.

<p align="center">
  <a href="https://github.com/yogitaranwa/GANChibi">⭐ Star this repo</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/yogitaranwa/GANChibi/issues">Report an issue</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RabbitMQ-Queue-FF6600?logo=rabbitmq&logoColor=white" alt="RabbitMQ"/>
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/Cloudinary-Media-3448C5?logo=cloudinary&logoColor=white" alt="Cloudinary"/>
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white" alt="Docker"/>
</p>

---

## Problem

Serving **GAN inference** directly inside a web request ties up workers, times out on cold GPUs, and makes it hard to **scale** when many users hit “generate.” You still need **durable job state** and **stable URLs** for the browser — not only files on disk.

## Solution

**GAN Chibi** splits **orchestration** (FastAPI + Supabase + static UI) from **compute** (RabbitMQ consumer). The API **accepts** a batch (1–5 images), returns **202** with a `job_id`, and the frontend **polls** `GET /job/{id}/details` every **2s** until **Cloudinary** URLs are ready. One `Dockerfile` can run **Uvicorn + worker** together for small deployments.

| Layer | Stack |
|-------|--------|
| **API & UI** | FastAPI, Uvicorn, `static/` (HTML, CSS, JS) |
| **Queue** | RabbitMQ (`pika`), durable queues, persistent messages |
| **ML** | PyTorch `Generator256`, weights `model/generator_256_256_3.pth` |
| **Data** | Supabase table for job metadata |
| **Media** | Cloudinary upload from in-memory PNG |

---

## Overview

- **Async jobs**: `POST /generate/image` enqueues work; inference runs in `src/worker/image_worker.py`.
- **Batch cap**: API and UI enforce **1–5** images per job (`ImageGenerationRequest` + `app.js`).
- **Studio UX**: Dark **GAN Chibi Studio** shell with batch controls, status card, and lazy-loaded image grid.
- **Optional GIF path**: Latent interpolation helpers exist in `src/inference/gan_model_inference_gif.py`; the **default worker only consumes the image queue** — see [scope notes](docs/TECHNICAL%20DOCUMENTATION.md#scope-notes-honest-limitations-in-shipped-tree) in the technical doc.

---

## Key features

### Product

- **Custom GAN** — 256×256 outputs, `ConvTranspose2d` stack + `Tanh`, normalized to displayable RGB.
- **Job dashboard** — Pending / processing / completed / failed with indeterminate progress while waiting.
- **Cloud URLs** — Responses expose **HTTPS** `output_paths` suitable for `<img src>` without same-origin file serving.

### Technical

- **Durable messaging** — `delivery_mode=2`, `durable` queues, `basic_qos(prefetch_count=1)` on the worker.
- **Dual persistence** — Supabase for truth; worker also writes PNGs under `config`’s `output_dir_256_256_3`.
- **CPU-first Docker** — `Dockerfile` pulls **CPU** PyTorch wheels; swap indexes for CUDA hosts if you manage drivers yourself.
- **Interactive API** — Run with `--reload` locally and open FastAPI **OpenAPI** at `/docs`.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        CLIENT  (Browser)                             │
│           static/index.html  ·  styles.css  ·  app.js                │
└──────────────────┬───────────────────────────────┬─────────────────┘
                   │  POST /generate/image         │  GET /job/{id}/details
                   ▼                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     FastAPI  (api_main.py)                           │
│  • Accepts generation requests                                       │
│  • Creates job record in Supabase                                    │
│  • Publishes job to RabbitMQ                                         │
└──────────┬──────────────────────────────┬────────────────────────────┘
           │                              │
           ▼                              ▼
  ┌─────────────────┐            ┌─────────────────┐
  │   Supabase DB   │            │    RabbitMQ      │
  │  (Metadata)     │            │  (Job Queue)     │
  └──────────────────────────────┘────────┬─────────┘
                                          │
                                          ▼
              ┌───────────────────────────────────────────┐
              │    Worker  (image_worker.py)              │
              │  • Consumes jobs                           │
              │  • Runs GAN inference (PyTorch)           │
              │  • Uploads images to Cloudinary          │
              │  • Updates job status in Supabase       │
              └───────────────────────────────────────────┘
```

---

## API (quick reference)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Serves the studio (`index.html`) |
| `POST` | `/generate/image` | Create job `202` + `{ job_id, status }` |
| `GET` | `/job/{job_id}` | Lightweight status |
| `GET` | `/job/{job_id}/details` | Status, `num_images`, `output_paths` |

Full schemas, env vars, and edge cases: **[docs/TECHNICAL DOCUMENTATION.md](docs/TECHNICAL%20DOCUMENTATION.md)**.

---

## Project structure

```
GANChibi/
├── docs/
│   └── TECHNICAL DOCUMENTATION.md    # Full spec: API, Supabase schema, env, GAN, Docker, caveats
├── config/
│   ├── config.yaml                   # Model path, latent dim, queues, table name, Cloudinary folder
│   └── yaml_utils.py                 # Safe read/write/update for YAML config
├── model/
│   └── generator_256_256_3.pth       # Trained Generator256 weights (256×256 RGB)
├── src/
│   ├── core/
│   │   └── job_enum.py               # Job lifecycle strings: pending → processing → completed | failed
│   ├── database_operation/
│   │   ├── media_storage.py          # Tensor → PNG buffer → Cloudinary upload
│   │   └── metadata_db.py            # Supabase insert/select/update for job rows
│   ├── fastapi/
│   │   └── api_main.py               # FastAPI app: routes, static mount, Pydantic models
│   ├── inference/
│   │   ├── gan_model_inference_image.py   # job_generate_image: batch infer + uploads (worker path)
│   │   ├── gan_model_inference_gif.py     # Latent interpolation → GIF (optional; not default queue)
│   │   └── utils/
│   │       └── gan_model_inference_utils.py  # Generator256 architecture + device selection
│   ├── queue/
│   │   └── publisher.py              # RabbitMQ publish for image (and GIF) queues
│   └── worker/
│       └── image_worker.py           # Queue consumer: PROCESSING → infer → COMPLETED/FAILED
├── static/
│   ├── index.html                    # GAN Chibi Studio shell
│   ├── styles.css                    # Layout, theme, motion
│   └── app.js                        # Form submit, POST /generate/image, poll /job/{id}/details
├── Dockerfile                        # CPU PyTorch image; starts worker + Uvicorn
├── requirements.txt                  # Pinned Python deps
└── README.md                         
```

---

## Getting started

### Prerequisites

| Goal | Requirements |
|------|----------------|
| **Run API + worker** | Python **3.10+**, `pip`, access to **RabbitMQ**, **Supabase** project + table, **Cloudinary** account |
| **Weights** | `model/generator_256_256_3.pth` present (not always bundled in forks) |
| **Docker** | Docker Engine for the bundled **CPU** image |

### 1. Clone

```bash
git clone https://github.com/yogitaranwa/GANChibi.git
cd GANChibi
```

### 2. Environment

Create a `.env` at the repo root (names align with [technical doc](docs/TECHNICAL%20DOCUMENTATION.md#environment-variables)):

```bash
DEMO_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
DEMO_SUPABASE_KEY=your_key
RABBITMQ_HOST=amqps://user:pass@host:5671/vhost
CLOUDINARY_CLOUD_NAME=your_cloud
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
```

### 3. Local Python (two terminals)

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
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

Open **http://localhost:8080** — the browser loads `/static/*` from the same origin.

### 4. Docker

```bash
docker build -t ganchibi .
docker run --env-file .env -p 8080:8080 ganchibi
```

---

## Configuration snapshot

| Area | Notes |
|------|--------|
| **Paths & queues** | `config/config.yaml` — model path, latent dim, queue names, Supabase **table** name, Cloudinary **folder** |
| **Secrets** | `.env` only for keys and AMQP URL — never commit real credentials |
| **Batch size** | Hard cap **5** in API; UI syncs slider + number input to the same range |

---

## Job lifecycle

```
PENDING  ──▶  PROCESSING  ──▶  COMPLETED
                  │
                  └──▶  FAILED
```

1. **PENDING** — Row inserted in Supabase; message published to RabbitMQ.  
2. **PROCESSING** — Worker acknowledged the message and runs inference.  
3. **COMPLETED** — `output_paths` lists Cloudinary URLs.  
4. **FAILED** — Exception path; message **nack** without requeue (see worker).

---

## Troubleshooting

| Symptom | Things to check |
|---------|------------------|
| **422 on generate** | `num_images` must be 1–5. |
| **Job stuck pending** | Worker running? `RABBITMQ_HOST` correct? Queue name matches `config.yaml`. |
| **Empty or null URLs** | Cloudinary env vars; upload errors logged in worker. |
| **Import errors** | Run from repo root with `PYTHONPATH=.` (or `PYTHONPATH` on Unix exports). |
| **ModuleNotFoundError: pika** | Install `requirements.txt` in the **same** venv as Uvicorn/worker. |

---

## Security

- **No user auth** on the public API as shipped — protect with network policy, reverse proxy, or API keys before exposing to the internet.
- **Service credentials** stay server-side via `.env`.

Details: [Security Measures](docs/TECHNICAL%20DOCUMENTATION.md#security-measures) in the technical doc.

---

## Documentation & version

- **[Technical documentation](docs/TECHNICAL%20DOCUMENTATION.md)** — routes, Supabase schema, env vars, GAN architecture, worker semantics, Docker, limitations (GIF queue, `GET /job/{id}` edge cases).
- **Project / doc version:** **1.0.0**
- **Doc snapshot:** May 2026.

---

## Contributing

Issues, ideas and pull requests are welcome. Please open a [GitHub Issue](https://github.com/yogitaranwa/GANChibi/issues) for bugs or feature requests.

---

## Author

<div align="center">

**[Yogita Kumari](https://github.com/yogitaranwa)** · B.Tech. CSE, IIIT Manipur (2023-2027)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/yogita-kumari7)
[![Portfolio](https://img.shields.io/badge/Portfolio-yogitakumari.vercel.app-4285F4?style=flat-square&logo=google-chrome&logoColor=white)](https://yogitakumari.vercel.app)
[![Instagram](https://img.shields.io/badge/Instagram-Art_Gallery-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/my_graphites_grit)

</div>

---

## License

<div align="center">

This project is **open source** and released under the **MIT License**. You are free to use, modify and distribute it with attribution.

</div>

---

<p align="center">
  <i>Made with huge optimization🤍 built for anyone who wants chibi-style faces without blocking the API.</i><br />
  <sub><a href="https://github.com/yogitaranwa">Yogita Kumari</a></sub>
</p>
