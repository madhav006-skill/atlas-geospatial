# Atlas - Geospatial Investigation Platform

> A local-first geospatial investigation workspace for lawful public-source research.

Atlas combines satellite imagery, document and evidence intake, provenance tracking, hypotheses, collection planning, cited assessments, replay bundles, ACH-style analysis, and a traceable analyst workflow.

Repository: [madhav006-skill/atlas-geospatial](https://github.com/madhav006-skill/atlas-geospatial)

Created by **Aarav Singh** - [@s2107aarav](https://github.com/s2107aarav)

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

> **Operational rule:** Retrieval scores are similarity scores, not confidence or truth. Synthetic material is quarantined. Analyst approval is required for evidence promotion, collection, and real assessments.

## Contents

- [Project overview](#project-overview)
- [Features](#features)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Environment configuration](#environment-configuration)
- [Service URLs](#service-urls)
- [Using the workspace](#using-the-workspace)
- [Models and weights](#models-and-weights)
- [EuroSAT data](#eurosat-data)
- [Optional Compose profiles](#optional-compose-profiles)
- [Public collectors](#public-collectors)
- [Database migrations](#database-migrations)
- [Local development](#local-development)
- [Testing](#testing)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Stopping and cleanup](#stopping-and-cleanup)
- [Known limitations](#known-limitations)
- [Documentation](#documentation)
- [License](#license)

## Project overview

Atlas is intended for lawful, source-based geospatial research. It preserves source provenance, model revisions, transformations, evidence tiers, journal events, and replay structure.

The system is designed around several important boundaries:

- Synthetic and real evidence remain separated.
- Evidence promotion requires a reviewer and reason.
- Collection actions require analyst approval.
- Retrieved candidates are starting points, not confirmed facts.
- Replay verification validates stored structure and hashes, not semantic truth.
- A shared API key is local authentication, not per-user authorization.

Atlas is not a public incident-intelligence engine, military targeting system, or replacement for independent source verification.

## Features

### Scene exploration

- GeoTIFF and ZIP upload.
- Up to three scene uploads in the default workflow.
- EuroSAT sample/class exploration.
- Prithvi embedding and HNSW candidate retrieval.
- Spectral telemetry: NDVI, NDWI and brightness where available.
- Hybrid retrieval using semantic and spectral candidates.
- GeoRSCLIP natural-language text search.
- Ranked match map pins and selected-match detail.
- Source imagery and map attribution display.

### Investigation workspace

- Investigation/session creation.
- Source evidence, entities, events and journal records.
- Hypothesis support and contradiction tracking.
- Requirements and collection gaps.
- ACH-style claims and assessment workflows.
- Next-best-observation planning.
- Replay/export and verification actions.

### Evidence provenance

Evidence tiers are:

- `UNVERIFIED`
- `REAL`
- `SYNTHETIC`

Only non-synthetic, verified evidence with required metadata can participate in real assessment or promotion workflows. Synthetic evidence is quarantined and explicitly labeled.

### Collection planning

The planner separates:

- proposed action
- analyst parameter completion
- approval/rejection
- execution
- success/failure recording

Interrupted `EXECUTING` actions require review instead of silent automatic reexecution.

### Integrity and replay

Evidence chains include immutable metadata and hash commitments. Replay exports use `replay/2` and verify:

- bundle structure
- evidence references
- investigation membership
- journal and predecessor ordering
- recomputed stored hash commitments

Replay verification does not establish external truth or independent source accuracy.

## Architecture

```mermaid
flowchart LR
    Browser[React and MapLibre] -->|HTTP/SSE + API key| API[Spring Boot API]
    API --> DB[(PostgreSQL 16 + pgvector)]
    API --> Redis[(Redis)]
    API --> MQ[(RabbitMQ)]
    MQ --> Worker[Python AI Worker]
    Worker --> MQ
    Worker --> DB
    API --> Collectors[Public Source Collectors]
    API --> Tiles[Optional TiTiler]
```

### Frontend

- React 19
- Vite 8
- MapLibre GL
- Deck.gl / react-map-gl
- Tailwind/PostCSS
- Vitest tests
- ESLint

Frontend source is in `frontend/src/`.

### Backend

- Java 17
- Spring Boot 4
- PostgreSQL JDBC
- JPA/Hibernate
- Redis
- RabbitMQ
- Spring Security
- Maven wrapper

Backend source is in `geospatial-orchestrator/src/`.

### AI worker

- Python 3.12
- PyTorch
- FastAPI
- Prithvi
- OpenCLIP/GeoRSCLIP
- Rasterio
- NumPy/Pandas
- Pika/RabbitMQ
- Psycopg2

Worker source is in `ai-worker/`.

### Database

PostgreSQL 16 includes:

- pgvector for 768-D Prithvi vectors
- independent GeoRSCLIP/HNSW structures where applicable
- RLS and application roles
- 38 numbered migration files
- evidence, journal, hypothesis, planner and replay tables

## Repository structure

| Path | Purpose |
|---|---|
| `frontend/` | Browser UI |
| `geospatial-orchestrator/` | Java API and services |
| `ai-worker/` | Model and inference worker |
| `db/init/` | Schema, pgvector and migrations |
| `docker-compose.yml` | Container stack |
| `scripts/` | Local startup, seeding and replay helpers |
| `e2e-tests/` | Tiered end-to-end tests |
| `docs/` | Demo, benchmarks and operations |
| `research_revision/` | Experiments and raw research results |
| `sample_images/` | Small sample TIFFs |
| `.env.example` | Public environment template |
| `Makefile` | Test, lint and demo commands |

## Requirements

### Recommended Docker setup

- Docker Engine or Docker Desktop
- Docker Compose v2
- Windows: WSL 2 plus Virtual Machine Platform
- macOS: Docker Desktop
- Linux: Docker Engine plus Compose
- 16 GB RAM recommended
- 30 GB or more free disk recommended for images, models and imagery

### Native development

- Java 17+
- Maven or `mvnw`/`mvnw.cmd`
- Python 3.12
- Node.js 22.13+
- npm
- PostgreSQL 16 + pgvector
- RabbitMQ
- Redis

Docker Compose is the supported reproducible setup.

## Quick start

### 1. Clone

```bash
git clone https://github.com/madhav006-skill/atlas-geospatial.git
cd atlas-geospatial
```

### 2. Create `.env`

macOS/Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

`.env` is ignored by Git.

### 3. Set required values

Generate an API key:

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Minimum `.env` configuration:

```dotenv
APP_API_KEY=<strong-random-local-key>
POSTGRES_PASSWORD=<strong-postgres-password>
RABBITMQ_USER=atlas
RABBITMQ_PASSWORD=<strong-rabbitmq-password>
```

Do not set `APP_API_KEY` to a placeholder or leave it blank.

### 4. Start

```bash
docker compose up --build -d
```

### 5. Verify containers

```bash
docker compose ps
```

Expected services:

- `postgres`
- `rabbitmq`
- `redis`
- `backend`
- `ai-worker`
- `frontend`

### 6. Open Atlas

- UI: [http://127.0.0.1:5173](http://127.0.0.1:5173)
- Backend status: [http://127.0.0.1:8080/api/v1/intelligence/system/status](http://127.0.0.1:8080/api/v1/intelligence/system/status)
- RabbitMQ: [http://127.0.0.1:15672](http://127.0.0.1:15672)

Enter the value of `APP_API_KEY` in the browser API-key field. Do not enter `APP_API_KEY=`.

### 7. Optional backend request

PowerShell:

```powershell
$key=(Get-Content .env | Where-Object { $_ -match '^APP_API_KEY=' } | Select-Object -First 1) -replace '^APP_API_KEY='
Invoke-WebRequest \
  -Uri 'http://127.0.0.1:8080/api/v1/intelligence/system/status' \
  -Headers @{ 'X-API-Key'=$key }
```

Linux/macOS:

```bash
KEY=$(sed -n 's/^APP_API_KEY=//p' .env)
curl -H "X-API-Key: $KEY" \
  http://127.0.0.1:8080/api/v1/intelligence/system/status
```

## Environment configuration

### Core variables

| Variable | Purpose |
|---|---|
| `APP_API_KEY` | API authentication key |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `RABBITMQ_USER` | RabbitMQ application username |
| `RABBITMQ_PASSWORD` | RabbitMQ application password |
| `DATABASE_URL` | Worker PostgreSQL URL |
| `SPRING_DATASOURCE_URL` | Backend JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | Backend PostgreSQL username |
| `SPRING_DATASOURCE_PASSWORD` | Backend PostgreSQL password |

### Frontend variables

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | API base URL |
| `CORS_ALLOWED_ORIGINS` | Allowed browser origins |
| `NLP_SERVICE_URL` | Backend-to-worker URL |

### Storage variables

| Variable | Purpose |
|---|---|
| `DATA_DIR` | Dataset/model data root |
| `UPLOAD_DIR` | Upload and task storage |
| `ZIP_PATH` | EuroSAT archive path |
| `BLOCKLIST_BBOXES` | Semicolon-separated blocked lat/lon boxes |
| `POOL` | Prithvi pooling mode; keep `mean` |

### Model variables

| Variable | Purpose |
|---|---|
| `PRITHVI_MODEL_ID` | Image model repository |
| `ALLOW_RANDOM_WEIGHTS` | Test-only random-weight behavior |
| `USE_HALF_PRECISION` | Half-precision inference |
| `GEORSCLIP_CHECKPOINT_PATH` | GeoRSCLIP checkpoint path |
| `GEORSCLIP_ALLOW_DOWNLOAD` | Permit pinned GeoRSCLIP download |
| `GEORSCLIP_DEVICE` | CPU or CUDA |
| `NLP_MODEL_LOCAL_ONLY` | Require local MiniLM weights |

### Optional source variables

| Variable | Purpose |
|---|---|
| `FIRMS_MAP_KEY` | NASA FIRMS key |
| `CDSE_STAC_BASE_URL` | Copernicus STAC endpoint |
| `LLM_API_URL` | Ollama-compatible endpoint |
| `LLM_MODEL_NAME` | Optional local model name |
| `LLM_ENDPOINT` | Optional grounded-draft provider |

## Service URLs

| Service | URL |
|---|---|
| Frontend | `http://127.0.0.1:5173` |
| Backend | `http://127.0.0.1:8080` |
| Backend status | `http://127.0.0.1:8080/api/v1/intelligence/system/status` |
| PostgreSQL | `127.0.0.1:5432` |
| RabbitMQ AMQP | `127.0.0.1:5672` |
| RabbitMQ UI | `http://127.0.0.1:15672` |
| Redis | `127.0.0.1:6379` |
| NLP/AI worker | Internal `ai-worker:5001` |
| TiTiler | `http://127.0.0.1:8000` with `live` profile |
| MinIO | `http://127.0.0.1:9000` with `live` profile |
| MinIO console | `http://127.0.0.1:9001` with `live` profile |
| Ollama | `http://127.0.0.1:11434` with `llm` profile |

## Using the workspace

1. Open the frontend.
2. Enter the API key.
3. Create or open an investigation.
4. Upload a GeoTIFF or ZIP scene.
5. Wait for Prithvi embedding and retrieval.
6. Review ranked matches and evidence.
7. Use terrain, threshold and class controls.
8. Create hypotheses and add support/contradiction.
9. Use the planner and analyst approval workflow.
10. Review replay exports and audit output.

EuroSAT and sample map pins are illustrative. Their coordinates should not be interpreted as independent real-world source geolocation.

## Models and weights

### Prithvi

- Repository: `ibm-nasa-geospatial/Prithvi-EO-1.0-100M`
- Revision: `f3a9ea7a1723621b0aeceb4de993093704d712c5`
- Bands: B02, B03, B04, B8A, B11, B12
- Pool: mean patch tokens
- Dimension: 768
- CLS: excluded from mean pooling

Single-date inputs can be repeated to satisfy temporal shape, but repetition does not establish change.

### GeoRSCLIP

- Repository: `Zilun/GeoRSCLIP`
- Checkpoint: `RS5M_ViT-B-32.pt`
- Revision: `4920188e6eba4e711ef9848cfd7cb77e874ee33f`
- Dimension: 512

Example mount:

```text
/app/data/models/georsclip/ckpt/RS5M_ViT-B-32.pt
```

The worker should refuse missing checkpoints and must not generate stub vectors.

### MiniLM

MiniLM supports parser/NLP text features. Pinned snapshot handling is important for reproducible tests and offline operation.

## EuroSAT data

EuroSAT data and weights are not committed to Git.

Required 10 classes:

- `AnnualCrop`
- `Forest`
- `HerbaceousVegetation`
- `Highway`
- `Industrial`
- `Pasture`
- `PermanentCrop`
- `Residential`
- `River`
- `SeaLake`

The ingester expects 13-band multispectral TIFF data in this layout:

```text
data/eurosat/EuroSAT_MS/<CLASS>/<filename>.tif
```

### Dry-run

```bash
DATA_DIR=./data ZIP_PATH=./data/EuroSATallBands.zip \
python ai-worker/ingest_eurosat.py --dry-run --limit 10 --batch-size 4
```

### Full ingestion

```bash
DATA_DIR=./data \
DATABASE_URL=postgresql://postgres:<password>@127.0.0.1:5432/postgres \
python ai-worker/ingest_eurosat.py --resume --batch-size 8 --checkpoint-every 256
```

Windows:

```powershell
$env:DATA_DIR='.'
$env:DATABASE_URL='postgresql://postgres:<password>@127.0.0.1:5432/postgres'
python ai-worker/ingest_eurosat.py --resume --batch-size 8 --checkpoint-every 256
```

The ingestion script:

- writes a `.prithvi_eurosat_ingestion_checkpoint.json` checkpoint
- skips previously completed entries with `--resume`
- writes 768-D vectors using Prithvi mean pooling
- refuses random weights in normal ingestion
- preserves failed-file and transaction checkpoints

### GeoRSCLIP backfill

After scenes are indexed:

```bash
DATA_DIR=./data GEORSCLIP_DEVICE=cpu \
python ai-worker/backfill_remoteclip.py --batch-size 32
```

## Optional Compose profiles

### Live object storage and TiTiler

```bash
docker compose --profile live up -d
```

Starts:

- MinIO
- TiTiler

### Ollama generative profile

```bash
docker compose --profile llm up -d ollama
docker compose exec ollama ollama pull qwen2.5:3b
```

Without Ollama, generative assessment drafts can remain unavailable or fall back according to backend configuration.

### Combined live/LLM profile

```bash
docker compose --profile live --profile llm up --build -d
```

## Public collectors

The backend contains collector support for:

- NASA FIRMS
- Copernicus/CDSE STAC
- GDELT
- Open-Meteo
- OpenStreetMap Overpass
- Public HTTP/document sources

NASA FIRMS requires:

```dotenv
FIRMS_MAP_KEY=<firms-key>
```

Live collection requires internet access and provider terms/rate-limit compliance.

## Database migrations

Fresh Docker volumes apply migration files in `db/init/` automatically.

For existing databases:

1. Create a full backup.
2. Apply only missing migration files in numeric order.
3. Do not recreate/reset the volume to upgrade data.
4. Recheck RLS roles and replay integrity.
5. Review migrations 037 and 038 for audit and planner corrections.

Do not expose setup credentials to frontend or untrusted users.

## Local development

### Frontend

```bash
cd frontend
npm ci
npm run dev
```

### Backend

```bash
cd geospatial-orchestrator
./mvnw test
./mvnw package
```

Windows:

```powershell
cd geospatial-orchestrator
.\mvnw.cmd test
.\mvnw.cmd package
```

### Python worker

macOS/Linux:

```bash
python3 -m venv ai-worker-env
source ai-worker-env/bin/activate
pip install -r ai-worker/requirements.txt
python ai-worker/worker.py
```

Windows:

```powershell
python -m venv ai-worker-env
.\ai-worker-env\Scripts\Activate.ps1
pip install -r ai-worker\requirements.txt
python ai-worker\worker.py
```

## Testing

### Frontend

```bash
cd frontend
npm test
npm run lint
npm run build
```

### Python

```bash
python ai-worker/prepare_test_assets.py
python -m pytest ai-worker/tests/ -v
```

### Java

```bash
cd geospatial-orchestrator
./mvnw test
```

Optional disposable PostgreSQL suite:

```bash
cd geospatial-orchestrator
ATLAS_TEST_DB_URL=jdbc:postgresql://127.0.0.1:5432/atlas_test \
ATLAS_TEST_DB_USER=postgres \
ATLAS_TEST_DB_PASSWORD=<password> \
./mvnw test
```

### Make helpers

```bash
make test
make lint
make eval-project
make trivy
```

## Security

- Bind local services to loopback.
- Set strong database, RabbitMQ and API credentials.
- Keep `.env` out of Git.
- Do not expose PostgreSQL, Redis or RabbitMQ management externally.
- Add TLS and user authentication before shared hosting.
- A shared API key does not provide per-user authorization.
- Limit CORS to known frontend origins.
- Block restricted geographic areas using `BLOCKLIST_BBOXES`.
- Do not commit PostgreSQL dumps or model data.
- Quarantine synthetic evidence.
- Require analyst approval for evidence promotion and real actions.
- Review replay and journal exports before external distribution.

See [SECURITY_RUNBOOK.md](docs/SECURITY_RUNBOOK.md).

## Troubleshooting

### Docker engine unavailable

Start Docker Desktop and wait for Engine Running.

Windows WSL requirements:

- WSL 2 enabled
- Virtual Machine Platform enabled
- Docker Desktop uses WSL 2 backend

### Docker data disk location

If C: is low:

- move Docker Desktop disk image to a larger drive using Docker Settings > Resources > Advanced
- do not use `Reset to factory defaults` unless Docker data is disposable

### Container name conflict

```bash
docker compose down --remove-orphans
docker compose up -d
```

Use `down --volumes` only if database deletion is explicitly acceptable.

### Port conflict

Stop applications using:

- 5173
- 8080
- 5432
- 5672
- 15672
- 6379
- 5001
- 8000/9000/9001 optional

### API key denied

Confirm:

- `.env` has `APP_API_KEY=<value>`
- browser field contains only the value
- backend container was recreated after `.env` changed

### Backend starting

```bash
docker compose ps
docker compose logs --tail 100 backend
```

Wait for PostgreSQL recovery and migration startup.

### GeoRSCLIP unavailable

Verify:

```bash
docker compose exec ai-worker ls -lh /app/data/models/georsclip/ckpt/RS5M_ViT-B-32.pt
```

Missing weights surface as unavailable. Do not substitute random vectors.

### No EuroSAT scenes

The database starts empty. Requires:

- 10-class GeoTIFF layout
- Prithvi model access
- successful ingestion
- `tactical_terrain` database records

### RabbitMQ cookie permission error

A stale RabbitMQ volume can contain unreadable Erlang cookie state. Back up PostgreSQL first; recreating only RabbitMQ volume removes broker queue state.

### Slow 27,000 scene ingestion

CPU ingest is expected to be slow. It writes 768-D embeddings, thumbnails and spectral telemetry transactionally. Use `--resume` and do not stop at every progress line.

## Stopping and cleanup

Stop containers and preserve volumes:

```bash
docker compose stop
```

Restart:

```bash
docker compose start
```

Remove containers and network, preserve volumes:

```bash
docker compose down
```

Delete containers and project volumes:

```bash
docker compose down --volumes
```

This deletes PostgreSQL evidence and RabbitMQ state. Dataset/model files on host `data/` must be deleted separately.

## Known limitations

- PostgreSQL, not MongoDB, is the primary database.
- MongoDB-free setup means no MongoDB Atlas credentials are required.
- EuroSAT coordinates are synthetic.
- A retrieval score is not a confidence or truth score.
- Text search requires GeoRSCLIP weights.
- Full EuroSAT ingestion can take many hours on CPU.
- Public collectors require internet access and provider credentials where required.
- Standing watches do not automatically provide delivery unless separately implemented.
- Replay verification does not prove semantic correctness.
- Shared deployment requires real per-user authentication before exposing the API.
- Browser API keys are local tab/session credentials, not per-user identity.

## Documentation

- [Architecture](ARCHITECTURE.md)
- [Security and operations](docs/SECURITY_RUNBOOK.md)
- [Demo scenario](docs/DEMO_SCENARIO.md)
- [Benchmarks](docs/BENCHMARKS.md)
- [Presentation](docs/ATLAS_PRESENTATION.md)
- [Research reproduction](research_revision/README.md)
- [Ethics](ETHICS.md)
- [Notice](NOTICE)
- [Citation](CITATION.cff)

## License

Licensed under [Apache License 2.0](LICENSE).

See [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff) for attribution and citation details.
