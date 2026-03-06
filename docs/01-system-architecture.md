# AI Video Content Generation & Distribution System — Architecture

## 1. System Overview

This document describes the architecture for an AI-powered platform that:

1. Ingests viral videos and analyzes their structural mechanics
2. Generates replication blueprints preserving hook, pacing, and emotional structure
3. Produces new video content using AI character generation and voice synthesis
4. Distributes variations across multiple social media accounts
5. Tracks performance metrics (views, retention, conversion) per account and variant

---

## 2. High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE (Orchestrator)                     │
│                                                                         │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │  CLI / Web   │  │  Job Queue   │  │  Scheduler   │  │  Config &   │ │
│  │  Dashboard   │  │  (Celery /   │  │  (APScheduler │  │  Secrets    │ │
│  │              │  │   BullMQ)    │  │   / cron)    │  │  (Vault)    │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └─────────────┘ │
│         │                 │                 │                            │
└─────────┼─────────────────┼─────────────────┼────────────────────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         DATA PLANE (Processing)                         │
│                                                                         │
│  ┌──────────────────┐   ┌──────────────────┐   ┌────────────────────┐  │
│  │  VIDEO INTAKE    │   │  CONTENT GEN     │   │  DISTRIBUTION      │  │
│  │  PIPELINE        │   │  PIPELINE        │   │  PIPELINE          │  │
│  │                  │   │                  │   │                    │  │
│  │  • Download      │   │  • Script Gen    │   │  • Account Mgmt   │  │
│  │  • Transcribe    │──▶│  • Voice Synth   │──▶│  • Upload/Post    │  │
│  │  • Scene Detect  │   │  • Avatar Gen    │   │  • Schedule        │  │
│  │  • Hook Analyze  │   │  • Video Render  │   │  • A/B Variation  │  │
│  │  • Blueprint Gen │   │  • Caption/Sub   │   │  • Metrics Pull   │  │
│  └──────────────────┘   └──────────────────┘   └────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         STORAGE PLANE                                   │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Object Store │  │  PostgreSQL  │  │  Redis       │  │  Time-     │ │
│  │  (S3/MinIO)  │  │  (metadata,  │  │  (cache,     │  │  Series DB │ │
│  │  videos,     │  │  blueprints, │  │  job state,  │  │  (metrics) │ │
│  │  assets      │  │  accounts)   │  │  rate limits)│  │            │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Component Interconnections

### 3.1 Video Intake Pipeline → Content Generation Pipeline

| Data Passed | Format | Description |
|---|---|---|
| Replication Blueprint | JSON | Hook type, pacing map, emotional arc, CTA structure |
| Transcript | SRT / JSON | Timestamped text from source video |
| Scene Breakdown | JSON | Scene durations, visual style tags, transition types |
| Audio Analysis | JSON | BPM, energy curve, music mood classification |

### 3.2 Content Generation Pipeline → Distribution Pipeline

| Data Passed | Format | Description |
|---|---|---|
| Rendered Video | MP4 (H.264) | Final composited video file |
| Metadata Pack | JSON | Title, description, tags, hashtags, thumbnail |
| Variant ID | UUID | Links back to blueprint and generation parameters |
| Platform Specs | JSON | Per-platform resolution, aspect ratio, duration caps |

### 3.3 Distribution Pipeline → Metrics Store

| Data Passed | Format | Description |
|---|---|---|
| Post Record | DB row | Account ID, platform, post URL, timestamp, variant ID |
| Performance Snapshot | Time-series | Views, likes, shares, comments, retention curve (polled) |
| A/B Result | DB row | Variant comparison with statistical significance flags |

---

## 4. Core Services

### 4.1 Orchestrator Service

- **Technology**: Python (FastAPI) or Node.js (Fastify)
- **Responsibilities**: Accepts jobs via CLI/API, manages pipeline state machine, dispatches tasks to workers
- **State Machine**: `INTAKE → ANALYZING → BLUEPRINTED → GENERATING → RENDERING → QUEUED → POSTED → TRACKING`

### 4.2 Video Intake Worker

- **Technology**: Python (preferred for ML library ecosystem)
- **Key Libraries**: `yt-dlp`, `whisper.cpp` / `faster-whisper`, `scenedetect`, custom hook analyzer
- **Output**: Replication Blueprint (see Section 5)

### 4.3 Content Generation Worker

- **Technology**: Python
- **Key Libraries**: `TTS` (Coqui/XTTS or Fish Speech), `ComfyUI` (Stable Diffusion for avatars), `FFmpeg` for compositing
- **GPU Requirement**: Minimum 1x NVIDIA A10G (24GB VRAM) for concurrent voice + image generation

### 4.4 Distribution Worker

- **Technology**: Python or Node.js
- **Key Libraries**: Platform APIs (see Technology Stack doc), `playwright` for platforms without APIs
- **Rate Limiting**: Token-bucket per account, configurable per platform

### 4.5 Metrics Collector

- **Technology**: Python
- **Schedule**: Polling at 1h, 6h, 24h, 48h, 7d post-publish
- **Storage**: TimescaleDB (PostgreSQL extension) or InfluxDB

---

## 5. Replication Blueprint Schema

```json
{
  "blueprint_id": "uuid",
  "source_video": {
    "url": "string",
    "platform": "tiktok | youtube_shorts | instagram_reels",
    "duration_seconds": 45,
    "view_count_at_capture": 2500000
  },
  "hook": {
    "type": "question | shock | curiosity_gap | pattern_interrupt | direct_address",
    "text": "string",
    "duration_seconds": 3.2,
    "visual_style": "text_overlay | face_to_camera | b_roll"
  },
  "structure": {
    "segments": [
      {
        "type": "hook | setup | escalation | payoff | cta",
        "start_seconds": 0,
        "end_seconds": 3.2,
        "pacing": "fast | medium | slow",
        "energy_level": 0.85,
        "visual_notes": "close-up face, animated text"
      }
    ],
    "transitions": ["cut", "zoom", "swipe"],
    "total_segments": 5
  },
  "emotional_arc": {
    "opening_emotion": "curiosity",
    "peak_emotion": "surprise",
    "closing_emotion": "satisfaction",
    "tension_curve": [0.3, 0.5, 0.8, 0.95, 0.6]
  },
  "audio": {
    "has_music": true,
    "music_mood": "upbeat",
    "voice_style": "energetic | calm | authoritative",
    "words_per_minute": 180
  },
  "cta": {
    "type": "follow | comment | link | none",
    "placement": "end | mid_roll",
    "text": "string"
  },
  "generation_params": {
    "target_platforms": ["tiktok", "youtube_shorts"],
    "variation_axes": ["hook_text", "avatar", "background_music"],
    "num_variations": 3
  }
}
```

---

## 6. Deployment Architecture

### Development / Small Scale

```
Single Server (GPU):
├── Docker Compose
│   ├── orchestrator (FastAPI)
│   ├── worker-intake (Python + ffmpeg)
│   ├── worker-generate (Python + GPU access)
│   ├── worker-distribute (Python)
│   ├── postgres
│   ├── redis
│   └── minio
└── GPU: 1x RTX 4090 or A10G
```

### Production / Scale

```
Kubernetes Cluster:
├── Control Plane Namespace
│   ├── orchestrator (2 replicas, HPA)
│   ├── scheduler (1 replica, leader election)
│   └── dashboard (2 replicas)
├── Worker Namespace
│   ├── intake-workers (CPU pool, auto-scale 1-10)
│   ├── generation-workers (GPU pool, auto-scale 1-5)
│   └── distribution-workers (CPU pool, auto-scale 2-20)
├── Data Namespace
│   ├── PostgreSQL (managed: RDS/CloudSQL)
│   ├── Redis (managed: ElastiCache/Memorystore)
│   └── Object Storage (S3/GCS)
└── Monitoring
    ├── Prometheus + Grafana
    └── Loki (logs)
```

---

## 7. Security Considerations

| Concern | Mitigation |
|---|---|
| API credentials for social accounts | HashiCorp Vault or AWS Secrets Manager; rotate tokens automatically |
| GPU cost explosion | Hard budget caps per project; preemptible/spot instances for non-urgent jobs |
| Account bans from platform detection | IP rotation per account (residential proxies); human-like posting cadence; device fingerprint rotation |
| Content policy violations | Pre-publish content filter (NSFW classifier, platform TOS keyword check) |
| Data retention | Auto-purge source videos after blueprint extraction (configurable) |

---

## 8. Communication Protocols

| Interface | Protocol | Notes |
|---|---|---|
| CLI → Orchestrator | gRPC or REST (HTTP/2) | CLI is a thin client; all logic server-side |
| Orchestrator → Workers | Message queue (AMQP / Redis Streams) | Async, retry-capable |
| Workers → Storage | S3-compatible API / SQL | Direct access |
| Metrics Collector → Platforms | HTTPS (platform APIs) | Rate-limited, polled |
| Dashboard → Orchestrator | REST + WebSocket | WebSocket for live job status |
