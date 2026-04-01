# ClipSaver — Voice-Activated Video Clip Capture

## The Idea

A mobile camera app that continuously records video in rolling segments. The user speaks a command (e.g., *"Hey Clip, save the last 30 seconds"*), and the app extracts and saves only that portion to the camera roll — no manual trimming, no wasted storage.

Built for **sports and action moments**: coaches filming practice, parents at games, skateboarders landing tricks, or anyone who wants to capture highlights hands-free without hours of dead footage.

---

## How It Works (Three Possible Approaches)

### Approach A: Real-Time Wake Word + Live Command Parsing

1. Camera rolls continuously, writing to a rolling file (configurable max, e.g. 10 min).
2. A lightweight on-device wake word engine (e.g., Picovoice Porcupine) listens passively for a trigger phrase — the mic is *not* doing full speech recognition continuously.
3. On wake word detection, Apple's Speech Recognition activates briefly to parse the follow-up command (e.g., "save the last 60 seconds").
4. The app logs the timestamp and requested duration, then continues recording.
5. At end of segment (or on-demand), the app crops the master recording into clips, saves to camera roll, and deletes the original.
6. Repeat — next rolling segment begins automatically.

**Pros:** Instant feedback — the user knows their command was heard. Clips can be processed and available almost immediately. No post-processing wait.

**Cons:** Hardest to implement. Wake word engine + video audio + music playback all compete for the mic/audio session. Risk of audio track corruption. Porcupine adds a third-party dependency and licensing cost.

---

### Approach B: Post-Recording Transcription (Record Now, Parse Later)

1. Camera records normally using standard AVCaptureSession — no wake word engine, no speech recognition during capture.
2. User speaks commands naturally during recording (e.g., "save the last 30 seconds") — these are captured as part of the video's audio track.
3. User stops recording (or hits max segment length).
4. App extracts the audio track and runs it through a transcription engine (on-device or cloud).
5. App parses the transcript for command patterns + timestamps.
6. App shows the user what was found (e.g., "Found 3 clip requests") and lets them confirm.
7. Crops clips, saves to camera roll, deletes original.

**Pros:** Eliminates the #1 technical risk (mic contention) entirely. Standard video recording — no audio session juggling. Music playback is simpler. Can use the best-in-class transcription engine (not limited to what runs in real-time on-device).

**Cons:** No real-time feedback — user doesn't know if their command was heard until post-processing. Delay between stopping recording and getting clips (transcription takes 30–90 seconds for a 10-min video). Voice commands will be audible in saved clips (need to trim a few seconds off the end of each clip). Background music and crowd noise may reduce transcription accuracy.

---

### Approach C: Web App MVP (Upload & Process Server-Side)

1. User records video with *any* camera app (or a minimal companion app).
2. User uploads the video to a web app.
3. Server extracts audio, transcribes it (using a cloud transcription API), parses commands + timestamps.
4. Server crops clips using FFmpeg, returns the clips for download.
5. User downloads clips to camera roll.

**Pros:** Simplest to build — no iOS audio/video complexity at all for MVP. Can use the most powerful transcription APIs (Whisper, Deepgram, etc.) without mobile constraints. Works with any video from any device. Fastest path to validating the concept. No App Store review process for initial launch.

**Cons:** Requires uploading potentially large video files (1–2 GB for 10 min of 1080p). Upload time + server processing adds significant latency. Ongoing server/API costs (compute, storage, transcription). Privacy concern — user's video goes to a server. Doesn't solve the hands-free capture experience (user still needs to use a separate camera app). Less polished UX than a native app.

---

## Key Requirements

### Must-Have (MVP)

- Continuous video recording with configurable max segment length (e.g., 5 or 10 minutes)
- Voice command detection: extract duration from spoken commands (e.g., "last 30 seconds", "last 2 minutes")
- Automatic clip extraction from master recording based on timestamp + duration
- Save extracted clips to camera roll / Photos library (or download in web version)
- Delete master recording after clips are extracted (storage management)
- Background music playback while recording and listening (Spotify, Apple Music, etc.)

### Nice-to-Have (V2+)

- Apple Watch companion to trigger saves via tap (fallback for noisy environments)
- Works with screen locked / app backgrounded
- Multiple camera support (front/back toggle via voice)
- Configurable video quality (1080p default, 4K option)
- Visual/haptic confirmation when a clip is queued
- Clip review screen before final save
- Cloud backup integration (iCloud, Google Drive)
- Custom wake word (branded or user-chosen)
- Slow-motion support for sports analysis
- Tagging / labeling clips by voice ("save the last 30 seconds as 'goal'")

---

## Key Challenges

### 1. Mic Contention — Approach A Only (High Risk)

iOS has a single shared audio session. Video recording (AVCaptureSession), wake word detection, and speech recognition all want the microphone. Starting speech recognition can break the video's audio track.

**Mitigation:** Use `AVAudioEngine` as the central audio hub. Install a tap on the input node to fork the audio stream — one fork feeds the video writer, the other feeds the wake word engine. Only activate full Speech Recognition briefly after the wake word fires, then tear it down. Approaches B and C eliminate this risk entirely.

### 2. Audio Session Configuration (Medium Risk — Approaches A & B)

To allow background music while recording video and/or listening for a wake word, the audio session must be `.playAndRecord` with `.mixWithOthers`. Music audio will bleed into the video's audio track, and ambient noise may reduce wake word or transcription accuracy.

**Mitigation:** Accept music bleed as a trade-off (users expect it). Porcupine is designed for noisy environments. For post-recording transcription (Approach B), modern engines like Whisper handle background noise well. Consider ducking music volume during voice command moments.

### 3. Transcription Accuracy with Noisy Audio (Medium Risk — Approaches B & C)

Sports environments are loud — crowd noise, whistles, music. The user's voice commands need to be picked up from the video's audio track and correctly transcribed. Published benchmarks use clean audio; real-world performance may be 2–3x worse.

**Mitigation:** Use a robust engine (Whisper or Deepgram perform well in noisy conditions). Keep command phrases simple and distinct ("clip it, 30 seconds" is easier to detect than a full sentence). Consider a two-pass approach: first find speech segments, then transcribe only those.

### 4. Background Execution (Medium Risk — Approaches A & B)

iOS aggressively suspends background apps. Continuous recording requires the `audio` background mode entitlement. Phone calls, Siri, and other interruptions can steal the mic.

**Mitigation:** Handle `AVAudioSession.interruptionNotification` to pause and resume gracefully. Use the background audio entitlement. Test with real interruption scenarios.

### 5. Thermal Throttling & Battery (Medium Risk — Approaches A & B)

Continuous video recording + on-device ML (wake word or transcription) + music playback pushes the hardware, especially outdoors in direct sunlight.

**Mitigation:** Default to 1080p/30fps (not 4K). Offer a "battery saver" mode. Advise users to avoid direct sunlight.

### 6. Large File Uploads (Medium Risk — Approach C Only)

10-minute 1080p video files are 1–2 GB. Uploading over cellular is slow and expensive. Even on WiFi, this adds significant latency before processing begins.

**Mitigation:** Use HEVC compression on-device before upload. Support resumable uploads (tus protocol). Consider chunked upload with progress indicator.

### 7. Speech Recognition Limits — Approach A Only (Low Risk)

Apple's on-device Speech Recognition (iOS 13+) has a ~60 second task duration limit. For this app, that's fine — we only need it for a few seconds after the wake word fires.

**Mitigation:** Start a new `SFSpeechRecognitionTask` on wake word detection, parse the command, immediately stop.

### 8. Video Cropping Accuracy (Low Risk)

`AVAssetExportSession` / FFmpeg with time ranges are well-documented for clip extraction. Main concern is timestamp alignment between transcription output and the video timeline.

**Mitigation:** Use the video's own `CMTime` timeline (native) or FFmpeg's precise seek (`-ss`) for server-side. Log timestamps carefully.

### 9. Storage Management (Low Risk — Approaches A & B)

10-minute segments at 1080p are 1–2 GB with H.264, ~40% smaller with HEVC. Storage can fill if cleanup doesn't run.

**Mitigation:** Use HEVC. Auto-delete master segments after clip extraction. Show storage usage in UI. Set a configurable cap.

---

## Tech Stack Options

### Transcription Engine

| Option | Accuracy | Speed | Cost | Notes |
|--------|----------|-------|------|-------|
| **OpenAI Whisper (self-hosted)** | Top-tier. Handles noise, accents, technical language well | 10–30 min/hr of audio (GPU dependent) | Infrastructure only (open source) | No real-time. 25 MB API file limit (need chunking). Full control if self-hosted |
| **OpenAI gpt-4o-mini-transcribe** | Highest accuracy overall per benchmarks | Fast (cloud-managed) | $0.003/min | OpenAI's recommended model as of late 2025. Easiest integration if already using OpenAI |
| **Deepgram Nova-3** | Strong, especially in noisy/technical audio | Extremely fast — 1 hr in ~20 seconds | ~$0.005/min | Best speed. Also strong in noisy conditions |
| **AssemblyAI Universal-2** | Competitive. Best alphanumeric/formatting accuracy | Fast | $0.006/min | Rich add-ons (sentiment, PII redaction). Overkill for this app but nice ecosystem |
| **Apple SFSpeechRecognizer** | Good for short commands. Weaker in noisy environments | Real-time, on-device (iOS 13+) | Free | No cost, no network needed. Best for Approach A (short post-wake-word parsing). Not ideal for full 10-min transcription |
| **Google Chirp 3** | Strong multilingual, 100+ languages | Fast | ~$0.016/min | Best if multilingual support matters |

**Recommendation:** For Approaches B & C (transcribing full recordings), **Whisper** (self-hosted or via OpenAI API) or **Deepgram** — top accuracy in noisy conditions, well-documented. For Approach A (real-time short command parsing), **Apple SFSpeechRecognizer** is sufficient and free.

### Frontend — Native Mobile App (Approaches A & B)

| Option | Pros | Cons |
|--------|------|------|
| **Swift / SwiftUI (Native iOS)** | Best AVFoundation/AVAudioEngine access; tightest control over audio session, camera, background behavior; best performance | iOS only; steeper learning curve if new to Apple ecosystem |
| **React Native** | Cross-platform; large ecosystem; Porcupine has an RN SDK | Native bridge overhead for real-time audio/video; AVFoundation access requires custom native modules; harder audio session edge cases |
| **Flutter** | Cross-platform; good performance; Porcupine has a Flutter SDK | Similar native bridge challenges; less mature iOS media libraries |

**Recommendation:** Native Swift for Approaches A & B. The core value depends on tight control over AVCaptureSession, AVAudioEngine, and AVAudioSession — native gives the fewest surprises.

### Frontend — Web App (Approach C)

| Option | Pros | Cons |
|--------|------|------|
| **Next.js + React** | Full-stack in one framework; server actions for upload handling; Vercel deployment | Large file uploads need care; no native camera access |
| **Plain HTML/JS + S3 presigned upload** | Simplest possible MVP; direct-to-S3 avoids server bottleneck | Minimal UI; need separate backend for processing |
| **SvelteKit** | Lightweight, fast, great DX | Smaller ecosystem |

**Recommendation:** For a quick MVP, even a **single HTML page with presigned S3 upload + Lambda trigger** could work. For something more polished, **Next.js**.

### Backend — Server-Side Processing (Approach C)

| Option | Pros | Cons |
|--------|------|------|
| **Python + FastAPI + FFmpeg** | Python has the best transcription SDKs (Whisper, Deepgram, AssemblyAI); FastAPI is clean; FFmpeg is the gold standard for video | Need to manage FFmpeg installation; video processing is CPU-intensive |
| **Node.js + ffmpeg.wasm** | JS full-stack; ffmpeg.wasm avoids native FFmpeg install; simpler Docker setup | 2 GB file size limit in wasm; slower than native FFmpeg |
| **FFmpeg API (managed)** | No server to manage; HTTP requests for trimming | Another dependency/cost; less control; file size limits |
| **AWS Lambda + S3 + MediaConvert** | Fully serverless; scales to zero | Complex to wire up; cold start latency; MediaConvert pricing can surprise |

**Recommendation:** **Python + FastAPI + FFmpeg** — best transcription SDK access, FFmpeg handles cropping, deploy in Docker on Railway/Fly.io/EC2.

### Wake Word Engine (Approach A Only)

| Option | Pros | Cons |
|--------|------|------|
| **Picovoice Porcupine** | On-device, custom wake words in seconds, lightweight, iOS SDK, works offline | Free tier has limits; commercial license required for production |
| **Apple Vocal Shortcuts (iOS 18+)** | Built-in, free, no third-party dependency | iOS 18+ only; can cause audio buffer issues; not designed for continuous in-app use |
| **Custom Core ML model** | Full control, no licensing | Significant ML expertise and training data needed |

**Recommendation:** Porcupine for Approach A — purpose-built for exactly this use case.

### Video Processing — On-Device (Approaches A & B)

| Option | Pros | Cons |
|--------|------|------|
| **AVAssetExportSession** | Native Apple API; simple time-range clip extraction | Less control over encoding params |
| **AVAssetWriter + AVAssetReader** | Full control; can do pass-through (no re-encoding) | More complex; manual timing management |

**Recommendation:** `AVAssetExportSession` for MVP — simpler API, perfectly adequate for clip extraction.

---

## Approach Comparison Summary

| Factor | A: Real-Time Wake Word | B: Post-Recording Transcription | C: Web App MVP |
|--------|----------------------|-------------------------------|----------------|
| **Implementation difficulty** | Hard | Medium | Easy |
| **Mic contention risk** | High | None | None |
| **User feedback** | Instant | Delayed (post-recording) | Delayed (post-upload) |
| **Transcription quality** | Limited (on-device, short) | Best (any engine, full audio) | Best (any engine, full audio) |
| **Music while recording** | Complex (session juggling) | Simple (.playAndRecord) | N/A (use any camera app) |
| **Time to MVP** | Weeks–months | 1–2 weeks | Days |
| **Ongoing cost** | Porcupine license | Transcription API (if cloud) | Server + transcription API |
| **Works offline** | Yes | Yes (if on-device transcription) | No |
| **UX polish** | Highest | Good | Basic |
| **Validates the concept** | Yes | Yes | Yes |

---

## Suggested Path

1. **Start with Approach C (Web App)** to validate the concept in days. Does the transcription reliably find voice commands in noisy sports audio? Do users actually want this workflow? Build the cheapest thing that answers those questions.
2. **Graduate to Approach B (Post-Recording Native App)** once the concept is validated. This gives the polished native experience without the hardest technical risk.
3. **Evolve to Approach A (Real-Time)** only if user feedback strongly demands instant confirmation. This is the premium experience but the hardest to build.

---

## Open Questions

- What should the trigger phrase / command format be? (e.g., "clip it 30 seconds", "save last 1 minute", something shorter?)
- Should the app support Android from day one, or iOS-first?
- What's the maximum clip duration users would realistically want? (30s? 2 min? 5 min?)
- Should extracted clips include or exclude the voice command audio at the end?
- Is there appetite for a subscription model (for cloud features), or one-time purchase?
- For the web MVP: is upload friction acceptable, or does it kill the value proposition?
- How important is offline support? (Determines whether cloud transcription is acceptable)
