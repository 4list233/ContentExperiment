# Video Intake & Analysis Pipeline

## 1. Pipeline Flowchart

```
                    ┌─────────────────┐
                    │   INPUT VIDEO   │
                    │  (URL or file)  │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   DOWNLOAD &    │
                    │   NORMALIZE     │
                    │                 │
                    │  • yt-dlp fetch │
                    │  • Re-encode    │
                    │    to H.264     │
                    │  • Extract audio│
                    │    (WAV 16kHz)  │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
     ┌────────────┐  ┌─────────────┐ ┌────────────┐
     │  SPEECH    │  │   VISUAL    │ │   AUDIO    │
     │  ANALYSIS  │  │   ANALYSIS  │ │  ANALYSIS  │
     │            │  │             │ │            │
     │ • Whisper  │  │ • Scene     │ │ • Music    │
     │   transcr. │  │   detection │ │   detect   │
     │ • Speaker  │  │ • Face      │ │ • BPM      │
     │   diariz.  │  │   detection │ │ • Energy   │
     │ • Sentiment│  │ • Text/     │ │   curve    │
     │   per seg. │  │   overlay   │ │ • Mood     │
     │            │  │   OCR       │ │   classif. │
     │            │  │ • Motion    │ │            │
     │            │  │   intensity │ │            │
     └─────┬──────┘  └──────┬──────┘ └─────┬──────┘
           │                │              │
           └────────────────┼──────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │   STRUCTURAL    │
                   │   ANALYSIS      │
                   │   (LLM-based)   │
                   │                 │
                   │ • Hook identify │
                   │ • Segment map   │
                   │ • Emotional arc │
                   │ • Pacing calc   │
                   │ • CTA detect    │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │   BLUEPRINT     │
                   │   GENERATION    │
                   │                 │
                   │ • Merge all     │
                   │   analyses      │
                   │ • Generate      │
                   │   replication   │
                   │   blueprint     │
                   │ • Define        │
                   │   variation     │
                   │   axes          │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │  STORE BLUEPRINT│
                   │  (PostgreSQL +  │
                   │   S3 assets)    │
                   └─────────────────┘
```

---

## 2. Stage Details

### 2.1 Download & Normalize

**Purpose**: Acquire the source video and prepare it for analysis.

```python
# CLI interface
$ vidpipe intake --url "https://tiktok.com/@user/video/123" --project my_project

# Or batch mode
$ vidpipe intake --urls-file batch_urls.txt --project my_project
```

**Processing Steps**:

1. **Download** via `yt-dlp` with metadata extraction
   - Captures: title, description, view count, like count, comment count, upload date
   - Stores original in S3: `s3://bucket/projects/{project_id}/sources/{video_id}/original.mp4`

2. **Normalize** via FFmpeg
   - Re-encode to H.264, 1080x1920 (9:16) or 1920x1080 (16:9)
   - Extract audio track: WAV, 16kHz, mono (for Whisper)
   - Extract audio track: WAV, 44.1kHz, stereo (for music analysis)
   - Generate thumbnail at 25% mark

**Output Artifacts**:
| Artifact | Path | Format |
|---|---|---|
| Normalized video | `sources/{id}/normalized.mp4` | H.264/AAC |
| Audio (speech) | `sources/{id}/audio_16k.wav` | WAV 16kHz mono |
| Audio (music) | `sources/{id}/audio_44k.wav` | WAV 44.1kHz stereo |
| Metadata | `sources/{id}/metadata.json` | JSON |
| Thumbnail | `sources/{id}/thumb.jpg` | JPEG |

---

### 2.2 Speech Analysis

**Purpose**: Extract and analyze spoken content.

**Tools**:
- **Transcription**: `faster-whisper` (CTranslate2-optimized Whisper) — large-v3 model
- **Speaker Diarization**: `pyannote-audio` 3.x
- **Sentiment**: LLM-based (Claude Haiku or Llama 3.1 8B) per-segment sentiment scoring

**Processing**:

```
Input: audio_16k.wav
    │
    ├──▶ faster-whisper ──▶ Word-level timestamps + segments
    │
    ├──▶ pyannote.audio ──▶ Speaker turns with timestamps
    │
    └──▶ Merge ──▶ Speaker-attributed transcript with timestamps
              │
              └──▶ LLM sentiment pass ──▶ Per-segment emotion labels
```

**Output Schema**:
```json
{
  "transcript": {
    "full_text": "string",
    "segments": [
      {
        "start": 0.0,
        "end": 3.2,
        "text": "Did you know that...",
        "speaker": "SPEAKER_0",
        "confidence": 0.95,
        "sentiment": "curiosity",
        "energy": 0.8,
        "words": [
          {"word": "Did", "start": 0.0, "end": 0.2, "confidence": 0.98}
        ]
      }
    ],
    "language": "en",
    "word_count": 245,
    "words_per_minute": 178
  }
}
```

---

### 2.3 Visual Analysis

**Purpose**: Understand visual structure, pacing, and on-screen elements.

**Tools**:
- **Scene Detection**: `PySceneDetect` (ContentDetector + AdaptiveDetector)
- **Face Detection**: `mediapipe` or `insightface`
- **OCR**: `PaddleOCR` or `EasyOCR` (for on-screen text overlays)
- **Motion Analysis**: OpenCV optical flow

**Processing**:

```
Input: normalized.mp4
    │
    ├──▶ PySceneDetect ──▶ Scene boundaries + scene list
    │
    ├──▶ Frame Sampling (2fps) ──▶ Key frames
    │         │
    │         ├──▶ Face Detection ──▶ Face presence + position per frame
    │         │
    │         └──▶ OCR ──▶ On-screen text per frame (with bounding boxes)
    │
    └──▶ Optical Flow (1fps) ──▶ Motion intensity per second
```

**Output Schema**:
```json
{
  "scenes": [
    {
      "scene_number": 1,
      "start_seconds": 0.0,
      "end_seconds": 3.2,
      "duration_seconds": 3.2,
      "dominant_colors": ["#1a1a2e", "#e94560"],
      "has_face": true,
      "face_position": "center",
      "face_size_ratio": 0.35,
      "on_screen_text": ["Did you know?"],
      "motion_intensity": 0.6,
      "transition_type": "cut"
    }
  ],
  "summary": {
    "total_scenes": 8,
    "avg_scene_duration": 4.5,
    "face_screen_time_ratio": 0.72,
    "text_overlay_count": 5
  }
}
```

---

### 2.4 Audio Analysis

**Purpose**: Analyze background music, energy levels, and audio mood.

**Tools**:
- **Music Detection**: `demucs` (source separation to isolate music from voice)
- **BPM / Beat Detection**: `librosa`
- **Energy Curve**: `librosa` RMS energy
- **Mood Classification**: `essentia` or custom classifier on `librosa` features

**Processing**:

```
Input: audio_44k.wav
    │
    ├──▶ demucs ──▶ Separated stems (vocals, drums, bass, other)
    │         │
    │         └──▶ Music stem ──▶ librosa analysis
    │                   │
    │                   ├──▶ BPM detection
    │                   ├──▶ Beat positions
    │                   ├──▶ Spectral features
    │                   └──▶ Mood classification
    │
    └──▶ Full audio ──▶ RMS energy curve (per-second)
```

**Output Schema**:
```json
{
  "has_background_music": true,
  "music": {
    "bpm": 128,
    "key": "C minor",
    "mood": "energetic",
    "genre_tags": ["electronic", "upbeat"],
    "energy_curve": [0.3, 0.5, 0.7, 0.9, 0.8, 0.6],
    "beat_positions": [0.47, 0.94, 1.41]
  },
  "overall_energy": {
    "per_second": [0.4, 0.5, 0.6, 0.8, 0.9, 0.7],
    "average": 0.65,
    "peak_timestamp": 12.5
  }
}
```

---

### 2.5 Structural Analysis (LLM-Based)

**Purpose**: Synthesize all analysis outputs into a high-level structural understanding.

**Model**: Claude Sonnet 4.6 (API) or Llama 3.1 70B (self-hosted)

**Input to LLM**: Combined outputs from speech, visual, and audio analysis, plus the source video metadata.

**Prompt Template** (simplified):

```
You are a viral video analyst. Given the following analysis data from a video
that received {view_count} views on {platform}, identify:

1. HOOK TYPE: Classify the opening hook (first 3 seconds) into one of:
   question, shock, curiosity_gap, pattern_interrupt, direct_address, visual_hook

2. CONTENT STRUCTURE: Map each segment by function:
   hook, setup, escalation, payoff, cta, filler

3. EMOTIONAL ARC: Describe the emotional journey using the tension curve

4. PACING ANALYSIS: Rate overall pacing and identify speed changes

5. CTA ANALYSIS: Identify any calls to action and their placement

6. REPLICATION NOTES: What specific elements make this video work? What must
   be preserved in a replication? What can be varied?

Analysis Data:
- Transcript: {transcript_json}
- Visual: {visual_json}
- Audio: {audio_json}
- Metadata: {metadata_json}

Respond in the following JSON schema: {blueprint_schema}
```

**Output**: The Replication Blueprint (schema defined in Architecture doc, Section 5)

---

### 2.6 Blueprint Generation & Storage

**Purpose**: Finalize and persist the blueprint.

**Steps**:

1. Validate LLM output against blueprint JSON schema
2. Enrich with computed fields:
   - `content_density_score` = words_per_minute / avg_scene_duration
   - `visual_complexity_score` = total_scenes / duration * motion_avg
   - `engagement_prediction` = weighted score from hook_type + pacing + emotional_arc
3. Store in PostgreSQL (`blueprints` table)
4. Store all intermediate analysis artifacts in S3
5. Mark job status as `BLUEPRINTED`

---

## 3. Performance Targets

| Metric | Target | Notes |
|---|---|---|
| Download + normalize | < 30s per video | Depends on source platform CDN speed |
| Speech analysis | < 60s per minute of audio | faster-whisper large-v3 on A10G |
| Visual analysis | < 45s per minute of video | 2fps sampling |
| Audio analysis | < 30s per minute of audio | demucs is the bottleneck |
| Structural analysis (LLM) | < 15s | API latency dependent |
| **Total pipeline** | **< 3 minutes** for a 60s video | Parallel execution of 2.2-2.4 |

---

## 4. Error Handling

| Failure | Recovery |
|---|---|
| Download fails (video removed) | Mark as `FAILED_DOWNLOAD`, alert, skip |
| Whisper produces low confidence (<0.5 avg) | Flag for manual review, still generate blueprint with warning |
| Scene detection finds 0 scenes | Fallback to fixed 3-second segments |
| LLM output fails schema validation | Retry with stricter prompt (up to 3 attempts), then flag for review |
| GPU OOM during demucs | Queue for retry with smaller batch / lower quality setting |
