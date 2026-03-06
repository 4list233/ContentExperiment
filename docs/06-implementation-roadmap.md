# Phased Implementation Roadmap

## Overview

Total estimated timeline: **14-18 weeks** to full production system.

```
Week  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18
      ├──Phase 1──┤
                  ├────Phase 2────┤
                                  ├────Phase 3────┤
                                                  ├──Phase 4──┤
```

---

## Phase 1: Foundation & Video Intake MVP (Weeks 1-4)

### Milestone: "Analyze a viral video and produce a structured blueprint via CLI"

#### Week 1: Project Setup & Infrastructure

| Task | Details | Deliverable |
|---|---|---|
| Repository structure | Monorepo with `src/`, `tests/`, `configs/`, `docker/` | Git repo with CI |
| Docker Compose setup | PostgreSQL, Redis, MinIO containers | `docker-compose.yml` |
| Database schema | Alembic migrations for core tables: `projects`, `jobs`, `sources`, `blueprints` | Working DB |
| CLI scaffold | Typer-based CLI with `intake`, `blueprints` command groups | `vidpipe` CLI binary |
| Config system | Pydantic settings, `.env` loading, config validation | Settings module |

#### Week 2: Download & Transcription

| Task | Details | Deliverable |
|---|---|---|
| Video downloader | `yt-dlp` wrapper: download, normalize (FFmpeg), extract audio | `src/intake/downloader.py` |
| S3 storage layer | MinIO upload/download, path conventions | `src/storage/` |
| Whisper integration | `faster-whisper` large-v3, word-level timestamps | `src/intake/transcriber.py` |
| Speaker diarization | `pyannote-audio` pipeline, merge with transcript | `src/intake/diarizer.py` |
| Unit tests | Tests for downloader, transcriber with sample videos | `tests/intake/` |

#### Week 3: Visual & Audio Analysis

| Task | Details | Deliverable |
|---|---|---|
| Scene detection | `PySceneDetect` integration, scene boundary extraction | `src/intake/scene_detector.py` |
| Face detection | `mediapipe` face detection on sampled frames | `src/intake/face_analyzer.py` |
| OCR pipeline | `PaddleOCR` for on-screen text extraction | `src/intake/ocr.py` |
| Audio analysis | `demucs` separation + `librosa` BPM/energy/mood | `src/intake/audio_analyzer.py` |
| Pipeline orchestrator | Celery task chain: download → parallel analysis | `src/intake/pipeline.py` |

#### Week 4: Blueprint Generation & Integration

| Task | Details | Deliverable |
|---|---|---|
| LLM structural analysis | Claude API integration, prompt engineering for blueprint | `src/intake/blueprint_generator.py` |
| Blueprint schema | Pydantic model, JSON schema validation | `src/models/blueprint.py` |
| CLI integration | `vidpipe intake --url <url>` end-to-end working | Working CLI command |
| Integration tests | Full pipeline test with 5 sample videos | `tests/integration/` |
| Documentation | Intake pipeline usage docs | Internal docs |

**Phase 1 Exit Criteria**:
- [ ] `vidpipe intake --url <tiktok_url>` downloads, analyzes, and produces a valid blueprint
- [ ] Blueprint JSON validates against schema
- [ ] Pipeline completes in < 3 minutes for a 60-second video
- [ ] All tests pass

**Dependencies**: None (foundational phase)

---

## Phase 2: Content Generation Pipeline (Weeks 5-8)

### Milestone: "Generate a complete video variant from a blueprint"

#### Week 5: Script Generation & Voice Synthesis

| Task | Details | Deliverable |
|---|---|---|
| Script generator | LLM-based script generation from blueprint | `src/generation/script_gen.py` |
| Script variation engine | Generate N script variants varying hook, CTA, phrasing | `src/generation/variation.py` |
| XTTS v2 integration | Voice cloning from reference audio, SSML support | `src/generation/tts.py` |
| Voice profile manager | Store and manage voice profiles (reference audio + params) | `src/models/voice_profile.py` |
| Audio post-processing | Volume normalization, noise gate, WPM adjustment | `src/generation/audio_post.py` |

#### Week 6: Avatar & Visual Generation

| Task | Details | Deliverable |
|---|---|---|
| ComfyUI integration | API client for SDXL image generation | `src/generation/image_gen.py` |
| Character consistency | IP-Adapter workflow for consistent characters | ComfyUI workflow JSON |
| Lip sync integration | Wav2Lip / SadTalker pipeline | `src/generation/lip_sync.py` |
| Background generation | Scene backgrounds from blueprint visual notes | `src/generation/backgrounds.py` |
| Asset manager | Track and reuse generated assets (characters, backgrounds) | `src/models/assets.py` |

#### Week 7: Video Compositing

| Task | Details | Deliverable |
|---|---|---|
| FFmpeg compositing | Layer talking head + background + overlays | `src/generation/compositor.py` |
| Text overlay engine | Animated captions from transcript timestamps | `src/generation/captions.py` |
| Music mixing | Background music selection and volume ducking | `src/generation/music_mixer.py` |
| Platform formatting | Resolution/codec presets per platform | `src/generation/formatter.py` |
| Quality checks | Automated checks: duration, resolution, audio levels | `src/generation/quality.py` |

#### Week 8: Generation Pipeline Integration

| Task | Details | Deliverable |
|---|---|---|
| Generation pipeline | Celery chain: script → voice → avatar → composite | `src/generation/pipeline.py` |
| CLI commands | `vidpipe generate --blueprint <id>` working | CLI integration |
| Variation matrix | Latin square variant assignment | `src/generation/matrix.py` |
| Integration tests | Full generation test from blueprint to video | `tests/integration/` |
| GPU optimization | Batch scheduling, VRAM management | Performance tuning |

**Phase 2 Exit Criteria**:
- [ ] `vidpipe generate --blueprint <id> --variants 3` produces 3 distinct videos
- [ ] Videos have AI-generated voice, avatar, and composited visuals
- [ ] Each variant is visually distinct (different hook, voice, or avatar)
- [ ] Generation completes in < 10 minutes per video on a single A10G

**Dependencies**: Phase 1 complete (blueprints must exist)

---

## Phase 3: Distribution & Account Management (Weeks 9-12)

### Milestone: "Post generated videos to multiple accounts with scheduling"

#### Week 9: Account Management

| Task | Details | Deliverable |
|---|---|---|
| Account registry | CRUD for accounts, groups, proxies | `src/distribution/accounts.py` |
| Auth management | Secure credential storage (Vault/encrypted), token refresh | `src/distribution/auth.py` |
| Proxy manager | Proxy pool, assignment, health checking | `src/distribution/proxy.py` |
| Account warming | Automated warm-up sequences (browse, like, follow) | `src/distribution/warming.py` |
| CLI commands | `vidpipe accounts add/list/health` | CLI integration |

#### Week 10: Platform Posters

| Task | Details | Deliverable |
|---|---|---|
| TikTok poster | Content Posting API integration | `src/distribution/tiktok.py` |
| YouTube poster | Data API v3 upload with metadata | `src/distribution/youtube.py` |
| Instagram poster | instagrapi-based posting | `src/distribution/instagram.py` |
| Playwright fallback | Browser automation with stealth for API failures | `src/distribution/browser.py` |
| Upload retry logic | Exponential backoff, dead letter queue | Retry infrastructure |

#### Week 11: Scheduling & Anti-Detection

| Task | Details | Deliverable |
|---|---|---|
| Scheduling engine | Time-window posting with jitter | `src/distribution/scheduler.py` |
| Variant assignment | Auto-assign variants to accounts | `src/distribution/assigner.py` |
| Anti-detection suite | Fingerprint rotation, session simulation, timing variation | `src/distribution/stealth.py` |
| Rate limiter | Token-bucket per account, global quotas | `src/distribution/rate_limit.py` |
| CLI commands | `vidpipe distribute --auto`, `vidpipe schedule list` | CLI integration |

#### Week 12: Distribution Pipeline Integration

| Task | Details | Deliverable |
|---|---|---|
| Distribution pipeline | End-to-end: select accounts → assign variants → schedule → post | `src/distribution/pipeline.py` |
| Post tracking | Record post URLs, IDs, timestamps | `src/models/posts.py` |
| Notification system | Alerts on failures, bans, successful batches | `src/distribution/notifications.py` |
| Integration tests | Post to test accounts on each platform | `tests/integration/` |
| Runbook | Operational procedures for common issues | Internal docs |

**Phase 3 Exit Criteria**:
- [ ] `vidpipe distribute --blueprint <id> --auto` posts variants to 3+ accounts
- [ ] Scheduling respects time windows and daily quotas
- [ ] Each post goes through the correct proxy
- [ ] Failed posts are retried and eventually dead-lettered with alerts

**Dependencies**: Phase 2 complete (videos must be generated), test accounts set up on each platform

---

## Phase 4: Analytics & Optimization (Weeks 13-16)

### Milestone: "Track performance, compare variants, and surface insights"

#### Week 13: Metrics Collection

| Task | Details | Deliverable |
|---|---|---|
| Metrics collector | Platform-specific scrapers for post metrics | `src/analytics/collector.py` |
| Polling scheduler | T+1h, T+6h, T+24h, T+48h, T+7d polls | `src/analytics/poller.py` |
| TimescaleDB setup | Hypertables for time-series metrics | DB migrations |
| Data normalization | Cross-platform metric normalization | `src/analytics/normalizer.py` |

#### Week 14: A/B Testing Framework

| Task | Details | Deliverable |
|---|---|---|
| Statistical engine | T-tests, significance calculations for variant comparison | `src/analytics/statistics.py` |
| A/B result generator | Automatic winner detection at T+48h | `src/analytics/ab_testing.py` |
| Blueprint ranking | Aggregate performance scoring per source video | `src/analytics/ranking.py` |
| Account health scoring | Composite score: growth + engagement + no flags | `src/analytics/health.py` |

#### Week 15: Dashboard & Reporting

| Task | Details | Deliverable |
|---|---|---|
| Grafana dashboards | Pre-built dashboards for key metrics | Dashboard JSON configs |
| CLI analytics | `vidpipe analytics dashboard`, `vidpipe analytics top` | CLI commands |
| Automated reports | Weekly email/Slack digest of top performers | `src/analytics/reports.py` |
| Alert rules | Prometheus alerting for account issues, pipeline failures | Alert configs |

#### Week 16: Optimization Loop & Hardening

| Task | Details | Deliverable |
|---|---|---|
| Feedback loop | Feed winning variant traits back into blueprint generation | `src/analytics/feedback.py` |
| Auto-optimization | Adjust posting times based on historical data | `src/analytics/optimizer.py` |
| Load testing | Simulate 100 videos/day throughput | Performance benchmarks |
| Security audit | Credential handling, API key rotation, access controls | Security report |
| Production deployment | Kubernetes manifests, Helm chart or Docker Compose prod | `deploy/` directory |

**Phase 4 Exit Criteria**:
- [ ] Metrics collected automatically at all poll intervals
- [ ] A/B comparisons with statistical significance calculated
- [ ] Dashboard shows real-time performance across all accounts
- [ ] System handles 50+ videos/day sustained throughput

**Dependencies**: Phase 3 complete (posts must exist with recorded IDs)

---

## Phase 5 (Optional): Scale & Advanced Features (Weeks 17-18+)

| Feature | Description | Priority |
|---|---|---|
| Auto-discovery | Scrape trending videos automatically for intake | Medium |
| Fine-tuned voices | Train custom XTTS voices on collected data | High |
| LoRA characters | Train character LoRAs for unique AI personas | Medium |
| Multi-language | Generate content in multiple languages | Medium |
| Revenue tracking | Connect to affiliate/link tracking for conversion metrics | High |
| API marketplace | Accept blueprint/video requests via API from third parties | Low |
| Mobile app | React Native dashboard for monitoring on the go | Low |

---

## Dependency Graph

```
Phase 1 ──────────▶ Phase 2 ──────────▶ Phase 3 ──────────▶ Phase 4
Foundation          Content Gen          Distribution         Analytics
                         │                                       │
                         │                                       │
                         └──── Can start Week 9 ─────────────────┘
                               (account setup in
                                parallel with Phase 2)

Independent setup tasks (can start Week 1):
├── Provision GPU instances
├── Set up social media test accounts
├── Acquire proxy pool
├── Set up monitoring stack (Prometheus/Grafana)
└── Design Grafana dashboards
```

---

## Team Allocation (Recommended)

| Role | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|---|---|---|---|---|
| **Backend Engineer** | Pipeline infra, CLI, DB | Compositing, pipeline | Distribution, scheduling | Feedback loop, hardening |
| **ML Engineer** | Whisper, analysis models | TTS, avatar, lip sync | — | Model optimization |
| **Platform Engineer** | Docker, CI/CD, storage | GPU orchestration | Proxy infra, stealth | K8s, monitoring, load test |
| **Solo Developer** | All (extend timeline to 20-24 weeks) | — | — | — |

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Platform API changes break posters | High | Medium | Abstract posting behind interface; maintain Playwright fallback |
| Account bans during testing | High | Low | Use dedicated test accounts; conservative warm-up |
| GPU costs exceed budget | Medium | Medium | Start with spot/preemptible instances; batch processing during off-peak |
| Voice/avatar quality insufficient | Medium | High | Budget for ElevenLabs/HeyGen API as fallback until custom models improve |
| LLM blueprint quality inconsistent | Medium | Medium | Validate outputs against schema; human review queue for edge cases |
| Content flags or takedowns | Medium | Medium | Pre-publish content filter; avoid copyrighted music; unique visuals only |
| Scope creep | High | High | Strict phase gating; no Phase N+1 work until Phase N exit criteria met |

---

## Budget Estimate (Monthly, at Scale)

| Category | Small (10 vids/day) | Medium (50 vids/day) | Large (100+ vids/day) |
|---|---|---|---|
| GPU compute | $200-400 | $600-1,200 | $1,200-3,000 |
| Cloud infra (DB, storage, etc.) | $50-100 | $100-300 | $300-800 |
| API costs (Claude, etc.) | $50-100 | $150-400 | $300-800 |
| Proxy pool | $50-100 | $100-300 | $300-800 |
| SaaS fallbacks (ElevenLabs, etc.) | $0-200 | $0-500 | $0-1,000 |
| **Total** | **$350-900** | **$950-2,700** | **$2,100-6,400** |
