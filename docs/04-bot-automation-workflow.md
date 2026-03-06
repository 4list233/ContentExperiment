# Bot Automation & Distribution Workflow

## 1. End-to-End Workflow Flowchart

```
┌──────────────────────────────────────────────────────────────────────┐
│                    TRIGGER (one of)                                   │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────────┐ │
│  │ Manual   │  │ Scheduled    │  │ Webhook     │  │ Queue has    │ │
│  │ CLI cmd  │  │ cron trigger │  │ (new viral  │  │ ready videos │ │
│  │          │  │              │  │  detected)  │  │              │ │
│  └────┬─────┘  └──────┬───────┘  └──────┬──────┘  └──────┬───────┘ │
│       └───────────────┬┼────────────────┘─────────────────┘         │
└───────────────────────┼──────────────────────────────────────────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  ORCHESTRATOR   │
               │  Job Dispatch   │
               │                 │
               │ • Validate req  │
               │ • Create job ID │
               │ • Check quotas  │
               └────────┬────────┘
                        │
          ┌─────────────┼─────────────┐
          │ (if source   │ (if blueprint│
          │  URL given)  │  exists)    │
          ▼              │             ▼
┌──────────────────┐     │    ┌──────────────────┐
│  INTAKE PIPELINE │     │    │  CONTENT GEN     │
│  (see doc 03)    │     │    │  PIPELINE         │
│                  │     │    │                   │
│  URL → Blueprint │     │    │  Blueprint →      │
└────────┬─────────┘     │    │  Rendered Videos  │
         │               │    └────────┬──────────┘
         └───────────────┘             │
                                       │
                        ┌──────────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  VARIATION      │
               │  ENGINE         │
               │                 │
               │ • Generate N    │
               │   variants per  │
               │   blueprint     │
               │ • Vary: hook,   │
               │   voice, avatar,│
               │   music, CTA    │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  CONTENT REVIEW │
               │  (optional)     │
               │                 │
               │ • Auto TOS chk  │
               │ • NSFW filter   │
               │ • Quality gate  │
               │ • Manual review │
               │   queue         │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  DISTRIBUTION   │
               │  SCHEDULER      │
               │                 │
               │ • Select accts  │
               │ • Assign videos │
               │   to accounts   │
               │ • Apply timing  │
               │   rules         │
               │ • Queue posts   │
               └────────┬────────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
         ▼              ▼              ▼
┌──────────────┐ ┌─────────────┐ ┌─────────────┐
│  TIKTOK      │ │  YOUTUBE    │ │  INSTAGRAM  │
│  POSTER      │ │  POSTER     │ │  POSTER     │
│              │ │             │ │             │
│ • Auth       │ │ • Auth      │ │ • Auth      │
│ • Upload     │ │ • Upload    │ │ • Upload    │
│ • Set meta   │ │ • Set meta  │ │ • Set meta  │
│ • Confirm    │ │ • Confirm   │ │ • Confirm   │
└──────┬───────┘ └──────┬──────┘ └──────┬──────┘
       │                │              │
       └────────────────┼──────────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  POST TRACKER   │
               │                 │
               │ • Record post   │
               │   URL + IDs     │
               │ • Schedule      │
               │   metric polls  │
               │ • Update job    │
               │   status        │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  METRICS        │
               │  COLLECTOR      │
               │                 │
               │ Poll at:        │
               │ • T+1h          │
               │ • T+6h          │
               │ • T+24h         │
               │ • T+48h         │
               │ • T+7d          │
               │                 │
               │ Capture:        │
               │ • Views         │
               │ • Likes/shares  │
               │ • Comments      │
               │ • Retention %   │
               │ • Click-through │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  ANALYTICS      │
               │  ENGINE         │
               │                 │
               │ • A/B compare   │
               │ • Best variant  │
               │   detection     │
               │ • Blueprint     │
               │   performance   │
               │   ranking       │
               │ • Account       │
               │   health score  │
               └─────────────────┘
```

---

## 2. Account Management System

### 2.1 Account Registry

```
┌─────────────────────────────────────────────────────────────┐
│                    ACCOUNT REGISTRY (PostgreSQL)             │
│                                                              │
│  accounts table                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ id | platform | username | status | proxy_id |         │  │
│  │    | auth_ref | daily_quota | posts_today |            │  │
│  │    | created_at | last_post_at | health_score |        │  │
│  │    | cooldown_until | fingerprint_id | group_id        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  account_groups table                                        │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ id | name | niche | max_daily_posts | posting_window   │  │
│  │    | content_style | target_audience                    │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  proxies table                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ id | type (residential/datacenter) | host | port       │  │
│  │    | country | assigned_accounts | health | last_check │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Account Status State Machine

```
   ┌──────────┐    setup      ┌──────────┐
   │  SETUP   │──────────────▶│  WARMING │
   └──────────┘               └─────┬────┘
                                    │ warm-up
                                    │ period done
                                    ▼
   ┌──────────┐   violation   ┌──────────┐
   │ BANNED   │◀──────────────│  ACTIVE  │
   └──────────┘               └─────┬────┘
                                    │ rate limit
                                    │ or flag
                                    ▼
   ┌──────────┐   cooldown    ┌──────────┐
   │  ACTIVE  │◀──expires─────│ COOLDOWN │
   └──────────┘               └──────────┘
```

### 2.3 Account Warming Strategy

New accounts need a warm-up period to avoid detection:

| Day Range | Daily Posts | Actions |
|---|---|---|
| Day 1-3 | 0 posts | Browse, like, follow (organic behavior simulation) |
| Day 4-7 | 1 post/day | Low-risk content, engage with comments |
| Day 8-14 | 2 posts/day | Start A/B testing content |
| Day 15-30 | 3 posts/day | Full content pipeline |
| Day 30+ | 3-5 posts/day | Optimized posting schedule |

---

## 3. Content Variation Engine

### 3.1 Variation Axes

Given a single blueprint, the system generates multiple distinct videos by varying:

| Axis | Options | Example |
|---|---|---|
| Hook Text | 3-5 rewrites | "Did you know..." → "Nobody talks about..." → "The truth about..." |
| Avatar/Character | 2-3 different AI personas | Male/female, different ethnicities, different styles |
| Voice | 2-3 voice profiles | Energetic female, calm male, authoritative narrator |
| Background Music | 2-3 tracks | Upbeat electronic, lo-fi chill, dramatic orchestral |
| Visual Style | 2-3 templates | Minimal text, heavy overlay, split screen |
| CTA | 2-3 variants | "Follow for more" → "Comment below" → "Link in bio" |
| Pacing | 2 variants | Original tempo, 10% faster |

### 3.2 Variation Selection Logic

```python
def generate_variation_matrix(blueprint, config):
    """
    Generates a test matrix from a blueprint.

    For N accounts, generates distinct combinations ensuring:
    1. No two accounts post the same exact variant
    2. Each axis is tested with sufficient sample size
    3. High-signal axes (hook, avatar) get more variations
    """
    axes = {
        "hook": blueprint.generation_params.hook_variants,     # 3-5
        "avatar": config.available_avatars,                     # 2-3
        "voice": config.available_voices,                       # 2-3
        "music": blueprint.audio.suggested_tracks,              # 2-3
    }

    # Full factorial would be too many; use fractional factorial design
    # or Latin square for efficient coverage
    matrix = latin_square_sample(axes, n=config.num_accounts)

    return matrix
```

### 3.3 Variation Assignment to Accounts

```
Blueprint B1 → Variation Engine → 6 variants
                                      │
            ┌─────────┬───────┬───────┼───────┬───────┬─────────┐
            ▼         ▼       ▼       ▼       ▼       ▼         │
        Acct A1   Acct A2  Acct A3  Acct A4  Acct A5  Acct A6  │
        (TikTok)  (TikTok) (YT)    (YT)     (IG)    (IG)      │
        Hook v1   Hook v2  Hook v1  Hook v3  Hook v1  Hook v2  │
        Voice v1  Voice v1 Voice v2 Voice v2 Voice v1 Voice v1 │
        Avatar v1 Avatar v2 Avatar v1 Avatar v2 Avatar v1 Avatar v2
```

---

## 4. Scheduling Logic

### 4.1 Posting Windows

Platform-specific optimal posting windows (configurable, updated by analytics):

| Platform | Default Windows (UTC) | Posts/Window |
|---|---|---|
| TikTok | 11:00-13:00, 19:00-21:00 | 1-2 |
| YouTube Shorts | 14:00-16:00, 20:00-22:00 | 1 |
| Instagram Reels | 11:00-13:00, 17:00-19:00 | 1-2 |

### 4.2 Scheduling Algorithm

```python
def schedule_post(account, video, config):
    """
    Determines the next available posting slot for an account.
    """
    now = datetime.utcnow()

    # Check constraints
    if account.posts_today >= account.daily_quota:
        return next_day_first_window(account)

    if account.cooldown_until and now < account.cooldown_until:
        return account.cooldown_until

    # Find next open window
    windows = get_platform_windows(account.platform)
    for window in windows:
        slot = find_open_slot(window, account, min_gap_minutes=120)
        if slot:
            # Add human-like jitter (±15 minutes)
            jitter = random.randint(-15, 15) * 60
            return slot + timedelta(seconds=jitter)

    return next_day_first_window(account)
```

### 4.3 Anti-Detection Measures

| Measure | Implementation |
|---|---|
| Post timing jitter | ±15 min random offset from scheduled time |
| Session simulation | Scroll/browse for 30-120s before posting |
| Unique fingerprints | Each account uses a distinct browser fingerprint (via Playwright stealth) |
| IP isolation | One residential proxy per account (or per 2-3 accounts in same geo) |
| Metadata uniqueness | Slightly different descriptions, hashtag order, and music timestamps per post |
| Upload behavior | Vary upload times, sometimes save as draft first |
| Engagement simulation | Like/comment on 3-5 posts before and after own post |

---

## 5. Content Generation Workflow (Detail)

### 5.1 Script Generation

```
Blueprint ──▶ LLM (Claude/Llama) ──▶ Script variants
                    │
                    │  Prompt includes:
                    │  • Blueprint structure map
                    │  • Hook type and examples
                    │  • Word count target (from WPM × duration)
                    │  • Emotional arc to follow
                    │  • CTA type and placement
                    │
                    ▼
            ┌─────────────────┐
            │  SCRIPT OUTPUT  │
            │                 │
            │  {              │
            │   "hook": "..." │
            │   "segments": [ │
            │     { "text",   │
            │       "emotion",│
            │       "pacing"} │
            │   ],            │
            │   "cta": "..."  │
            │  }              │
            └─────────────────┘
```

### 5.2 Voice Synthesis

```
Script ──▶ Text preprocessing ──▶ TTS Engine ──▶ Audio post-processing
               │                       │                │
               │ • Add SSML tags       │ XTTS v2 or     │ • Normalize volume
               │ • Mark pauses         │ Fish Speech     │ • Add room tone
               │ • Emotion markers     │                 │ • Match target WPM
               │                       │ Voice profile:  │
               │                       │ • Reference     │
               │                       │   audio (5-15s) │
               │                       │ • Style params  │
               └───────────────────────┘─────────────────┘
```

### 5.3 Avatar / Visual Generation

```
Script + Voice Audio
    │
    ├──▶ ComfyUI / Stable Diffusion XL
    │         │
    │         └──▶ Character image(s) ──▶ Consistent character via IP-Adapter
    │
    ├──▶ Lip Sync (Wav2Lip / SadTalker / MuseTalk)
    │         │
    │         └──▶ Talking head video
    │
    └──▶ Background Generation
              │
              └──▶ Scene backgrounds per segment
```

### 5.4 Final Compositing

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Talking Head │  │ Backgrounds  │  │ Text Overlays│
│ Video        │  │              │  │              │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         │
                         ▼
                ┌─────────────────┐
                │  FFmpeg         │
                │  Compositing    │
                │                 │
                │  • Layer videos │
                │  • Add text     │
                │  • Mix audio    │
                │  • Add music    │
                │  • Add captions │
                │  • Add effects  │
                │    (zoom, pan)  │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │  Platform       │
                │  Formatting     │
                │                 │
                │  TikTok: 9:16   │
                │  YT: 9:16      │
                │  IG: 9:16      │
                │  Each with      │
                │  platform-      │
                │  specific codec │
                │  settings       │
                └─────────────────┘
```

---

## 6. Platform Posting Implementations

### 6.1 TikTok

| Method | Pros | Cons |
|---|---|---|
| TikTok Content Posting API | Official, stable | Requires app review, limited features |
| Playwright automation | Full control, no approval needed | Fragile, needs anti-detection |
| Mobile emulation (Appium) | Most authentic | Complex setup, slow |

**Recommended**: TikTok Content Posting API for primary, Playwright as fallback.

### 6.2 YouTube Shorts

| Method | Pros | Cons |
|---|---|---|
| YouTube Data API v3 | Official, well-documented | OAuth quota limits (10k units/day) |
| Playwright automation | No quota limits | Fragile |

**Recommended**: YouTube Data API v3 (sufficient for moderate volume).

### 6.3 Instagram Reels

| Method | Pros | Cons |
|---|---|---|
| Instagram Graph API | Official | Business accounts only, limited Reels support |
| Playwright automation | Works for personal accounts | Anti-detection required |
| instagrapi (unofficial) | Python-native, feature-rich | Can break with IG updates |

**Recommended**: `instagrapi` library for fastest integration, Graph API for business accounts.

---

## 7. Performance Tracking

### 7.1 Metrics Schema

```sql
CREATE TABLE post_metrics (
    id SERIAL PRIMARY KEY,
    post_id UUID REFERENCES posts(id),
    captured_at TIMESTAMPTZ NOT NULL,
    poll_interval TEXT, -- '1h', '6h', '24h', '48h', '7d'
    views BIGINT,
    likes BIGINT,
    comments BIGINT,
    shares BIGINT,
    saves BIGINT,
    retention_rate FLOAT, -- avg % watched (if available)
    click_through_rate FLOAT, -- for link-in-bio tracking
    follower_delta INT -- followers gained since post
);

CREATE TABLE ab_results (
    id SERIAL PRIMARY KEY,
    blueprint_id UUID REFERENCES blueprints(id),
    variant_a_id UUID REFERENCES posts(id),
    variant_b_id UUID REFERENCES posts(id),
    metric_name TEXT, -- 'views', 'retention_rate', etc.
    variant_a_value FLOAT,
    variant_b_value FLOAT,
    p_value FLOAT,
    significant BOOLEAN,
    winner TEXT, -- 'a', 'b', 'none'
    evaluated_at TIMESTAMPTZ
);
```

### 7.2 Analytics Dashboard Metrics

| Metric | Granularity | Purpose |
|---|---|---|
| Views per post | Per post, per account, per blueprint | Core performance indicator |
| Retention rate | Per post | Content quality signal |
| Views/follower ratio | Per account | Account health / reach signal |
| Hook effectiveness | Per hook variant | A/B testing hooks |
| Best posting time | Per account, per platform | Schedule optimization |
| Account health score | Per account | Composite: growth rate + engagement + no flags |
| Blueprint ranking | Per blueprint | Which source videos produce best replications |
| Cost per 1K views | Per variant | ROI tracking (GPU + API costs / views) |

### 7.3 Automated Insights

The system automatically surfaces:

1. **Winning variants**: After 48h, flag statistically significant winners (p < 0.05)
2. **Blueprint quality**: Rank source videos by avg replication performance
3. **Account alerts**: Flag accounts with declining reach or unusual patterns
4. **Optimal schedules**: Per-account posting time recommendations based on historical data
5. **Content fatigue**: Detect declining performance within a niche/format
