# Technology Stack & API Reference

## 1. Complete Technology Map

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│                                                              │
│  Language:     Python 3.11+ (primary), Node.js 20+ (alt)    │
│  Framework:    FastAPI (API), Typer (CLI)                    │
│  Task Queue:   Celery 5.x + Redis (broker)                  │
│  Scheduler:    APScheduler or Celery Beat                    │
│  Workflow:     Custom state machine or Temporal (optional)   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    AI / ML LAYER                             │
│                                                              │
│  ┌─── Speech ──────────────────────────────────────────┐    │
│  │  Transcription:   faster-whisper (large-v3)         │    │
│  │  Diarization:     pyannote-audio 3.x                │    │
│  │  TTS:             XTTS v2, Fish Speech, Piper       │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─── Vision ──────────────────────────────────────────┐    │
│  │  Image Gen:       Stable Diffusion XL (ComfyUI)     │    │
│  │  Character:       IP-Adapter, InstantID              │    │
│  │  Lip Sync:        Wav2Lip, SadTalker, MuseTalk      │    │
│  │  Face Detection:  mediapipe, insightface             │    │
│  │  OCR:             PaddleOCR, EasyOCR                 │    │
│  │  Scene Detection: PySceneDetect                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─── Audio ──────────────────────────────────────────-┐    │
│  │  Source Separation: demucs (Meta)                    │    │
│  │  Analysis:          librosa                          │    │
│  │  Features:          essentia (optional)              │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─── LLM ────────────────────────────────────────────-┐    │
│  │  Cloud API:     Claude Sonnet 4.6 (Anthropic)       │    │
│  │  Self-hosted:   Llama 3.1 70B via vLLM              │    │
│  │  Lightweight:   Llama 3.1 8B or Phi-3 (on-device)   │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    MEDIA PROCESSING LAYER                    │
│                                                              │
│  Video:        FFmpeg 6.x, moviepy 2.x                      │
│  Compositing:  FFmpeg filter complex, Remotion (alt)        │
│  Captions:     whisper timestamps → ASS/SRT → burn-in       │
│  Thumbnails:   Pillow, FFmpeg                                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    DISTRIBUTION LAYER                        │
│                                                              │
│  TikTok:       Content Posting API, Playwright (fallback)   │
│  YouTube:      YouTube Data API v3 (OAuth2)                  │
│  Instagram:    instagrapi (unofficial), Graph API (business) │
│  Browser Auto: Playwright + stealth plugin                   │
│  Proxy:        Residential proxy rotation (BrightData,       │
│                Oxylabs, or IPRoyal)                           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    DATA LAYER                                │
│                                                              │
│  RDBMS:        PostgreSQL 16                                 │
│  Time-series:  TimescaleDB (PG extension) or InfluxDB       │
│  Cache/Queue:  Redis 7.x                                     │
│  Object Store: MinIO (self-hosted) or AWS S3                 │
│  Secrets:      HashiCorp Vault or AWS Secrets Manager        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE LAYER                      │
│                                                              │
│  Containers:   Docker, Docker Compose (dev)                  │
│  Orchestrator: Kubernetes (prod) or Docker Swarm (small)     │
│  GPU Hosting:  RunPod, Vast.ai, Lambda Labs, or on-prem     │
│  CI/CD:        GitHub Actions                                │
│  Monitoring:   Prometheus + Grafana                           │
│  Logging:      Loki + Promtail or ELK                        │
│  DNS/CDN:      Cloudflare                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Python Dependencies (requirements.txt overview)

### Core Application
```
fastapi>=0.110
uvicorn[standard]>=0.29
celery[redis]>=5.3
redis>=5.0
sqlalchemy>=2.0
alembic>=1.13
pydantic>=2.6
typer>=0.12
httpx>=0.27
```

### AI / ML
```
faster-whisper>=1.0
pyannote.audio>=3.1
TTS>=0.22              # Coqui TTS (includes XTTS v2)
torch>=2.2
torchaudio>=2.2
transformers>=4.40
diffusers>=0.28
accelerate>=0.29
insightface>=0.7
mediapipe>=0.10
paddleocr>=2.7
scenedetect[opencv]>=0.6
demucs>=4.0
librosa>=0.10
```

### Media Processing
```
ffmpeg-python>=0.2
moviepy>=2.0
Pillow>=10.3
yt-dlp>=2024.3
```

### Distribution
```
playwright>=1.43
google-api-python-client>=2.120    # YouTube
google-auth-oauthlib>=1.2
instagrapi>=2.1
```

### Monitoring & Utils
```
prometheus-client>=0.20
python-json-logger>=2.0
sentry-sdk>=1.40
tenacity>=8.2          # retry logic
python-dotenv>=1.0
```

---

## 3. API Reference

### 3.1 External APIs Used

| API | Purpose | Auth Method | Rate Limits | Pricing Model |
|---|---|---|---|---|
| **Anthropic (Claude)** | Script gen, structural analysis | API key | 4000 RPM (Sonnet) | Per token ($3/$15 per M input/output for Sonnet 4.6) |
| **YouTube Data API v3** | Video upload, metadata, analytics | OAuth2 | 10,000 units/day/project | Free (within quota) |
| **TikTok Content Posting API** | Video upload | OAuth2 | Varies by approval | Free |
| **Instagram Graph API** | Reels upload (business accts) | OAuth2 + Page token | 200 calls/user/hour | Free |
| **BrightData / Oxylabs** | Residential proxy rotation | API key | Pay-per-GB | $8-15/GB |
| **RunPod / Vast.ai** | GPU compute for AI models | API key | On-demand | $0.20-1.50/hr per GPU |

### 3.2 Internal API Endpoints (Orchestrator)

```
POST   /api/v1/jobs                    # Create new job (intake or generate)
GET    /api/v1/jobs/{id}               # Get job status
GET    /api/v1/jobs                    # List jobs (filterable)
DELETE /api/v1/jobs/{id}               # Cancel job

POST   /api/v1/intake                  # Submit URL for analysis
GET    /api/v1/blueprints              # List blueprints
GET    /api/v1/blueprints/{id}         # Get blueprint detail

POST   /api/v1/generate                # Generate videos from blueprint
GET    /api/v1/videos                  # List generated videos
GET    /api/v1/videos/{id}             # Get video detail + download URL

POST   /api/v1/distribute              # Schedule video for posting
GET    /api/v1/posts                   # List posts
GET    /api/v1/posts/{id}/metrics      # Get post metrics

GET    /api/v1/accounts                # List managed accounts
POST   /api/v1/accounts                # Register new account
PATCH  /api/v1/accounts/{id}           # Update account config
GET    /api/v1/accounts/{id}/health    # Account health check

GET    /api/v1/analytics/dashboard     # Dashboard summary
GET    /api/v1/analytics/ab/{blueprint_id}  # A/B test results
GET    /api/v1/analytics/rankings      # Blueprint performance rankings
```

### 3.3 CLI Commands

```bash
# Intake
vidpipe intake --url <video_url> [--project <name>]
vidpipe intake --urls-file <file> [--project <name>]
vidpipe blueprints list [--project <name>]
vidpipe blueprints show <blueprint_id>

# Generation
vidpipe generate --blueprint <id> [--variants 3] [--avatar <id>] [--voice <id>]
vidpipe generate --blueprint <id> --variation-config config.yaml
vidpipe videos list [--status ready|pending|failed]
vidpipe videos preview <video_id>

# Distribution
vidpipe distribute --video <id> --accounts <id1,id2,id3>
vidpipe distribute --blueprint <id> --auto  # auto-assign to available accounts
vidpipe schedule list [--account <id>]
vidpipe schedule cancel <schedule_id>

# Accounts
vidpipe accounts list [--platform tiktok|youtube|instagram]
vidpipe accounts add --platform tiktok --username <user> --auth-method browser
vidpipe accounts health [--id <id>]
vidpipe accounts warm --id <id> --days 14

# Analytics
vidpipe analytics dashboard
vidpipe analytics post <post_id>
vidpipe analytics compare --blueprint <id>
vidpipe analytics top --metric views --period 7d
```

---

## 4. GPU Requirements

### 4.1 Per-Model VRAM Usage

| Model | VRAM (Inference) | VRAM (Fine-tuning) | Notes |
|---|---|---|---|
| faster-whisper large-v3 | 3 GB | N/A | CTranslate2 optimized |
| XTTS v2 | 4 GB | 8 GB | Real-time voice cloning |
| Fish Speech | 4 GB | 6 GB | Alternative TTS |
| SDXL (ComfyUI) | 8 GB | 16 GB | Image generation |
| IP-Adapter | +2 GB | N/A | On top of SDXL |
| Wav2Lip | 4 GB | N/A | Lip sync |
| SadTalker | 6 GB | N/A | More expressive lip sync |
| MuseTalk | 4 GB | N/A | Newer lip sync option |
| demucs | 4 GB | N/A | Audio source separation |
| Llama 3.1 70B (4-bit) | 40 GB | N/A | Self-hosted LLM (optional) |
| Llama 3.1 8B (4-bit) | 6 GB | 12 GB | Lightweight tasks |

### 4.2 Recommended GPU Configurations

| Scale | GPU Setup | Monthly Cost (cloud) |
|---|---|---|
| **Dev / Testing** | 1x RTX 4090 (24GB) | $200-400 (RunPod) |
| **Small Prod** (10-30 videos/day) | 1x A10G (24GB) + 1x T4 (16GB) | $400-700 |
| **Medium Prod** (30-100 videos/day) | 2x A10G (24GB) | $600-1,200 |
| **Large Prod** (100+ videos/day) | 2x A100 (40GB) or 4x A10G | $1,200-3,000 |

### 4.3 GPU Task Scheduling

```
GPU 0 (24GB VRAM) - Shared time-sliced:
├── Whisper transcription (3GB, ~60s per video)
├── TTS generation (4GB, ~30s per minute of speech)
├── Lip sync (4GB, ~120s per minute of video)
└── demucs separation (4GB, ~30s per minute of audio)

GPU 1 (24GB VRAM) - Dedicated:
├── SDXL image generation (8-10GB, ~15s per image)
└── Idle time used for Whisper overflow
```

---

## 5. Data Storage Estimates

| Data Type | Size per Video | 100 videos | 1,000 videos |
|---|---|---|---|
| Source video (normalized) | 15 MB | 1.5 GB | 15 GB |
| Audio extracts | 5 MB | 500 MB | 5 GB |
| Blueprint + analysis JSON | 50 KB | 5 MB | 50 MB |
| Generated video (final) | 20 MB | 2 GB | 20 GB |
| Generated variants (×3) | 60 MB | 6 GB | 60 GB |
| Thumbnails + assets | 2 MB | 200 MB | 2 GB |
| **Total per cycle** | **~100 MB** | **~10 GB** | **~100 GB** |

**Storage recommendation**: Start with 500GB SSD, scale to S3/GCS for production. Auto-purge source videos after 30 days (blueprints are retained permanently).

---

## 6. Network & Proxy Requirements

| Component | Bandwidth | Latency Requirement | Notes |
|---|---|---|---|
| Video download | 10+ Mbps | Not critical | yt-dlp handles retries |
| Video upload (posting) | 5+ Mbps per account | < 5s connection time | Through residential proxy |
| API calls (Claude, etc.) | Minimal | < 2s | Direct connection OK |
| Proxy pool | N/A | < 200ms | Need 1 proxy per 1-3 accounts |
| Inter-service (internal) | 1 Gbps | < 10ms | Docker network / k8s pod network |

### Proxy Pool Sizing

| Accounts | Proxies Needed | Monthly Proxy Cost |
|---|---|---|
| 5-10 | 3-5 residential | $50-100 |
| 10-30 | 10-15 residential | $100-300 |
| 30-100 | 30-50 residential | $300-800 |
| 100+ | 50+ residential + rotation | $800-2,000 |
