# ContentExperiment — AI Video Generation & Distribution Platform

An AI-powered system for analyzing viral video mechanics, generating replicated content with custom AI characters and voices, and distributing variations across multiple social media accounts for performance testing.

## Documentation

| Document | Description |
|---|---|
| [01 - System Architecture](docs/01-system-architecture.md) | High-level architecture, component diagrams, data flows, deployment models |
| [02 - Comparison Matrix](docs/02-comparison-matrix.md) | No-code vs hybrid vs custom stack analysis with tool recommendations |
| [03 - Video Intake Pipeline](docs/03-video-intake-pipeline.md) | Detailed flowchart and spec for video analysis and blueprint generation |
| [04 - Bot Automation Workflow](docs/04-bot-automation-workflow.md) | Distribution workflow, account management, scheduling, anti-detection |
| [05 - Technology Stack](docs/05-technology-stack.md) | Complete tech stack, dependencies, APIs, GPU requirements |
| [06 - Implementation Roadmap](docs/06-implementation-roadmap.md) | 4-phase roadmap with milestones, dependencies, budget, and risk register |

## Quick Start (Development)

```bash
# Clone and set up
git clone <repo-url> && cd ContentExperiment
cp .env.example .env  # configure API keys and settings

# Start infrastructure
docker compose up -d postgres redis minio

# Install Python dependencies
pip install -r requirements.txt

# Run the CLI
vidpipe intake --url "https://tiktok.com/@user/video/123"
```

## Architecture Summary

```
Viral Video URL → Intake Pipeline → Blueprint → Content Gen → Distribution → Metrics
                  (analyze)         (structure)  (AI video)    (multi-acct)   (track)
```

## Key Components

- **Video Intake**: Downloads, transcribes (Whisper), analyzes scenes/audio/hooks, generates structured blueprints
- **Content Generation**: AI script writing, voice synthesis (XTTS v2), avatar generation (SDXL + lip sync), FFmpeg compositing
- **Distribution**: Multi-account posting with scheduling, proxy rotation, anti-detection, and A/B variant assignment
- **Analytics**: Cross-platform metrics collection, statistical A/B testing, blueprint performance ranking

## License

Proprietary — All rights reserved.
