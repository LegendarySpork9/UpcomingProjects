# VirtualAssistant — Complete Design Document

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Client Access](#3-client-access)
4. [Desktop App Framework](#4-desktop-app-framework)
5. [Mobile Offline App](#5-mobile-offline-app)
6. [SIP Telephony](#6-sip-telephony)
7. [LLM and Model Strategy](#7-llm-and-model-strategy)
8. [Skill System](#8-skill-system)
9. [Voice System](#9-voice-system)
10. [Identity and Personality System](#10-identity-and-personality-system)
11. [Memory and Data System](#11-memory-and-data-system)
12. [Proactive Behaviour and Notifications](#12-proactive-behaviour-and-notifications)
13. [Distribution and Licensing](#13-distribution-and-licensing)
14. [Hunter Industries API and Family Server](#14-hunter-industries-api-and-family-server)
15. [External API Dependencies](#15-external-api-dependencies)
16. [Edition Packaging](#16-edition-packaging)
17. [USB Hardware Design](#17-usb-hardware-design)
18. [Install and Update Wizards](#18-install-and-update-wizards)
19. [Creator's Workbench](#19-creators-workbench)
20. [Home Server Minimum Specs](#20-home-server-minimum-specs)
21. [UI Design](#21-ui-design)
22. [Error Handling and Resilience](#22-error-handling-and-resilience)
23. [Logging and Diagnostics](#23-logging-and-diagnostics)
24. [Rate Limiting and Resource Management](#24-rate-limiting-and-resource-management)
25. [Privacy and Data Transparency](#25-privacy-and-data-transparency)
26. [Security](#26-security)
27. [Data Export and Backup](#27-data-export-and-backup)
28. [Versioning Strategy](#28-versioning-strategy)
29. [Dev/QA Environments](#29-devqa-environments)
30. [Code Standards and Project Structure](#30-code-standards-and-project-structure)
31. [Build Order / Roadmap](#31-build-order--roadmap)
32. [Future: Car Assistant Edition](#32-future-car-assistant-edition)
33. [Future: Droid Assistant Edition](#33-future-droid-assistant-edition)
34. [Addon: Hologram Display](#34-addon-hologram-display)
35. [Addon: Smart Glasses](#35-addon-smart-glasses)
36. [Connected Client: Stark Table](#36-connected-client-stark-table)
37. [Later Skills Detail](#37-later-skills-detail)
38. [Required Documentation](#38-required-documentation)

---

## 1. Project Overview

A personal virtual assistant that runs locally, works offline, and can be distributed to others. Inspired by the old Cortana project — capable of performing real actions (ordering food, setting directions, answering questions, controlling applications) through a small LLM combined with a .NET skill execution engine.

**Core principles:**

- Works without internet where possible
- Self-hosted, minimal ongoing cost
- Distributable to friends and eventually publicly
- Each assistant instance has its own name, personality, and identity
- Source-available, non-redistributable licence

---

## 2. Architecture

### Core Pattern: Tool-Calling Agent

The LLM classifies intent and selects a structured tool call. The .NET code executes the action. The LLM never calls APIs or writes code directly.

```
User: "Order me a pepperoni pizza from Dominos"
  -> LLM returns: { "tool": "food_order", "params": { ... } }
  -> .NET skill handler executes the API call
```

### Two Editions

**Edition A — Desktop Only (self-contained):**

- Everything runs on one machine
- All services bundled as standalone executables
- Can run from USB (portable mode)
- Optional: connect to a home server for LLM processing offload (toggle in settings, default off). When enabled, LLM inference is routed to the server if reachable, with automatic fallback to local processing if unavailable
- **Server drop mid-conversation:** If the server becomes unreachable during a conversation, the assistant attempts a seamless fallback to the local model. The conversation context is compressed if needed to fit the local model's smaller context window. If the context still doesn't fit, the assistant falls back to a graceful restart — informing the user it has switched to local processing and asking them to repeat the last part. The assistant transparently tells the user: "I've switched to local processing — I might be a bit less sharp until the server comes back." It auto-switches back to the server when it becomes available again.
- Optional: participate in the sibling network (family server) when internet is available
- Does not gain Multi-Device services (Telegram bot, SIP, mobile sync, multi-device clients)

**Edition B — Multi-Device:**

- Home server as the hub
- Desktop client(s) connect to it
- Telegram bot for connected mobile access
- Offline mobile app for disconnected use
- SIP call-in for voice-only fallback
- Sync between devices (last-write-wins, single user)

### Multi-Device Architecture

```
+---------------------------------------------------+
|              Home Server (always on)               |
|  +---------+ +----------+ +-------------------+   |
|  | Ollama  | | .NET API | | Telegram Bot      |   |
|  | (auto-  | | Skill    | |                   |   |
|  | detects | | Router   | |                   |   |
|  | hw)     | |          | |                   |   |
|  +---------+ +----+-----+ +-------------------+   |
|                   |                                |
|  +----------------+----------------------------+   |
|  | Skills (+ dynamic skills from clients)      |   |
|  +---------------------------------------------+   |
|  +----------+ +----------+ +-----------------+     |
|  | Whisper  | | Piper    | | Asterisk (SIP)  |     |
|  | (STT)   | | (TTS)    | |                  |     |
|  +----------+ +----------+ +-----------------+     |
|  +------------------------------------------+      |
|  | Sync API + File Store                     |      |
|  +------------------------------------------+      |
+--------+-------+--------------------------------+
         |       | Cloudflare Tunnel
    LAN  |       +---------+----------+
         v       v         v          v
  +--------+ +--------+ +--------+ +------+
  |Stark   | |Desktop | |Telegram| |SIP   |
  |Table   | |Client  | |(any    | |Call  |
  |(remote | |        | |device) | |      |
  |client) | |        | |        | |      |
  +--------+ +--------+ +--------+ +------+
```

---

## 3. Client Access

| Path | Connectivity | Use case |
|---|---|---|
| Desktop app (local LLM) | None needed | At home, full power |
| Telegram bot to home server | Needs internet | Out, have data |
| Offline mobile app (tiny model) | None needed | Out, no data |
| SIP call-in | Phone signal only | Out, no data, voice only |
| Stark Table (remote client) | LAN to home server | At home, design workspace with voice control (Section 36) |

---

## 4. Desktop App Framework

- **Windows/Mac** — Blazor Hybrid via MAUI
- **Linux** — Blazor Hybrid via Photino
- **UI tech** — HTML/CSS/Canvas (written once, shared across all platforms)
- **Centrepiece UI** — KITT-style waveform: a coloured central circle with audio waveform arcs radiating outward, colours driven by the assistant's chosen primary/secondary colours

---

## 5. Mobile Offline App

Included in MVP.

- Blazor Hybrid via MAUI (Android/iOS)
- Tiny on-device LLM (Qwen 2.5 0.5B Q4, ~350 MB) as default
- User can download larger models from settings
- Model is a separate download after app install to keep store listing small (~100 MB app + 350 MB model download)
- Offline subset of skills (maths, timers, notes, cached data)
- Syncs memory/preferences to server when connected
- Offline maps with downloaded regions (vector tiles + routing graph)
- Connected mode routes to home server for full skill set

---

## 6. SIP Telephony

Included in MVP (multi-device edition only).

- Asterisk (free, self-hosted) on home server
- SIP trunk/VoIP number (~1-2 GBP/mo)
- Whisper for STT on incoming audio
- Piper TTS for response audio
- Skill router processes in between
- Voice-only interaction over basic phone signal

---

## 7. LLM and Model Strategy

**Device-agnostic:** Ollama auto-detects hardware (CPU, CUDA, ROCm, Metal). Model selection is configurable, not hardcoded.

**Model recommendations by context:**

| Context | Model | Notes |
|---|---|---|
| Server (recommended) | Qwen 2.5 7B Q4/Q5 | Best function-calling in its class |
| Server (comfortable hardware) | Qwen 2.5 14B Q4 | More reliable tool selection |
| Desktop (with GPU) | Qwen 2.5 7B Q4 | Same as server |
| Desktop (CPU only) | Qwen 2.5 3B Q4 | Usable, slower |
| Mobile (offline) | Qwen 2.5 0.5B Q4 | Smallest usable, basic tasks |
| Mobile (optional upgrade) | Qwen 2.5 1.5B Q4 | Better but ~1 GB |

Users choose their model. A default ships with desktop/mobile, alternatives available on GitHub.

### Cloud LLM Option (discouraged)

For users who cannot run a local LLM due to technical or financial constraints — insufficient hardware and no access to a home server — the assistant supports routing LLM inference to a cloud-based model API as an alternative to local processing.

**⚠ This option is strongly discouraged.** One of the core principles of this project is that it works without internet and keeps all data local. Using a cloud LLM **violates this principle.** The system prompt — including the assistant's personality, the user's relevant memories, conversation history, and preferences — is sent to a third-party API on every request. The user loses the privacy guarantees that the local-first design exists to provide. This option exists solely as a concession for users who want the assistant but genuinely cannot meet the hardware requirements by any other means.

During setup, if the user selects cloud LLM, the installer presents a clear disclaimer:

> **You are choosing to route your assistant's intelligence through a third-party cloud service. This means:**
>
> - Your conversations, including your assistant's personality and your personal memories, will be sent to an external server on every interaction
> - You lose the privacy and data ownership guarantees that are a core principle of this project
> - You will incur ongoing API costs billed by the cloud provider
> - The assistant will not function without an internet connection — there is no offline fallback for LLM processing
>
> **This project is designed to run locally. Cloud LLM is a last resort, not a recommendation.**

The user must explicitly acknowledge this before proceeding.

**How it works:**

The LLM interface in the .NET skill router is endpoint-agnostic. It sends messages and receives completions with tool calls. The change is the endpoint URL and authentication — nothing else in the stack (skills, memory, personality, voice, wake word) is affected.

| Provider | Endpoint | Authentication | Notes |
|---|---|---|---|
| Local (Ollama) | `http://localhost:11434` | None | Default, recommended |
| Home server (Ollama remote) | Server address via Cloudflare Tunnel | API key or mTLS | Requires Processing Server or Multi-Device Server |
| Anthropic | `https://api.anthropic.com` | User's API key | Claude models. Function calling supported. |
| OpenAI | `https://api.openai.com` | User's API key | GPT models. Function calling supported. |
| OpenAI-compatible | Custom URL | User's API key | Covers any compatible endpoint (e.g. rented GPU running Ollama remotely) |

The user provides their own API key. The project does not ship with, subsidise, or manage cloud API access. Configuration is in the Connections section of settings.

**When cloud LLM is active**, a persistent indicator is shown in the settings panel and optionally on the desktop UI — a clear reminder that conversations are leaving the device.

---

## 8. Skill System

Each skill is a C# plugin:

```csharp
public interface ISkill
{
    string Name { get; }
    string Description { get; }
    JsonSchema Parameters { get; }
    Task<SkillResult> ExecuteAsync(JsonElement parameters, UserContext context);
}
```

Skills declare their **connectivity requirement** (offline/online) and **default urgency level** for proactive notifications.

**Parameter validation:** When the LLM returns a skill call with invalid or missing parameters, the assistant re-prompts the user for the missing information rather than failing silently. For example, "set a timer" with no duration triggers "How long should the timer be?"

### MVP Skills (38)

| # | Skill | Online |
|---|---|---|
| 1 | Open/close applications | No |
| 2 | Maths/conversions | No |
| 3 | Timers/alarms/reminders | No |
| 4 | Weather | Yes |
| 5 | Web search | Yes |
| 6 | System controls (volume, brightness) | No |
| 7 | General Q&A | No |
| 8 | Email reading/sending | Yes |
| 9 | Calendar management | Yes |
| 10 | Music playback | No (local) / Yes (Spotify) |
| 11 | File search/management | No |
| 12 | Navigation/directions | Yes (online) / No (OSRM fallback) |
| 13 | Clipboard management | No |
| 14 | Screenshot/screen reading | No |
| 15 | Unit/currency conversion (live rates) | Yes (live rates) / No (cached rates) |
| 16 | Translation | Yes (DeepL) / No (LibreTranslate local) |
| 17 | Dictionary/thesaurus | No |
| 18 | Note taking | No |
| 19 | System diagnostics | No |
| 20 | Quick text drafting | No |
| 21 | Spotify/media control | Yes |
| 22 | Contacts lookup | No |
| 23 | Clipboard to phone (via Telegram) | Yes |
| 24 | Wi-Fi/network info | No |
| 25 | Code snippets | No |
| 26 | Bookmark/link management | No |
| 27 | Calculations with context | No |
| 28 | Quick polls/decisions | No |
| 29 | Document reading (PDF etc.) | No |
| 30 | Startup routines | No |
| 31 | Text reformatting | No |
| 32 | Measurement/recipe scaling | No |
| 33 | Uptime/server monitoring | Yes |
| 34 | Clipboard chain | No |
| 35 | Session handoff | LAN |
| 36 | Conversations (contextual chat, personality-driven responses, cross-session memory) | No |
| 37 | Pomodoro/focus mode (configurable work/break intervals, ambient soundscapes) | No |
| 38 | Habit/streak tracking (daily habits, streak counts, gentle reminders, progress summaries) | No |

**Skill #26 — Bookmark/link management:** Bookmarks are stored in the assistant's SQLite database (`memories.db`). In multi-device mode, bookmarks sync across devices via the standard sync system.

**Skill #35 — Session handoff:** Transfers an active conversation from one device to another. The user says "continue this on my phone" and the assistant pushes the full conversation context (working memory, current topic, any in-progress skill state) to the target device via the home server. The target device picks up exactly where the other left off. Requires multi-device edition (LAN connectivity to the home server).

**Skill #37 — Pomodoro/focus mode:** When the Pomodoro timer starts a work interval, the assistant automatically enters focus mode (Section 12). When the break interval starts, focus mode lifts. Focus mode can also be entered independently via voice command ("Cortana, focus mode"), schedule, or settings toggle.

### Later Skills (18)

Skills to be added post-MVP. Each depends on specific phases of the core roadmap being complete. Full detail in Section 37.

| # | Skill | Depends on | Online |
|---|---|---|---|
| 1 | Food ordering assistance | Phase 5 (APIs) | Yes |
| 2 | News briefing | Phase 5 (APIs) | Yes |
| 3 | Package tracking | Phase 5 (APIs) | Yes |
| 4 | Image description | Multimodal model | No |
| 5 | Text extraction / OCR | Vision or OCR library | No |
| 6 | NASA space skill | Phase 7 (personality) | Yes |
| 7 | Space tracking skill | Phase 5 (APIs) | Yes |
| 8 | Daily briefing | Phase 6 (proactive behaviour) | Mixed |
| 9 | Smart home control | Phase 5 (APIs) | LAN |
| 10 | Travel assistance | Phase 5 (APIs) | Yes |
| 11 | Media recommendations | Phase 7 (personality) | Yes |
| 12 | HomeBillsTracker integration | Phase 5 + HomeBillsTracker Phase 7 | LAN |
| 13 | Custom routines | Phase 5 (skills to chain) | Mixed |
| 14 | Voicemail transcription | Phase 8 (SIP telephony) | No |
| 15 | Document generation | Phase 4 (desktop UI) | No |
| 16 | Security camera monitoring | Phase 5 (APIs), Phase 6 (proactive behaviour), Phase 8 (multi-device) | LAN |
| 17 | Routine learning via observation | Phase 6 (proactive behaviour), Phase 9 (smart home) | No |
| 18 | Medication and health reminders | Phase 5 (APIs), Phase 6 (proactive behaviour) | No |

### Offline Skill Behaviour

When an online-required skill is requested offline:

- The assistant explains it cannot perform the action due to lack of internet
- Asks if it should queue the action for when connectivity returns
- Users can pre-configure in preferences which online skills auto-queue (assistant won't ask about those, just queues silently)

### Degraded Service Fallback Chains

When an online service is reachable but degraded, or temporarily unavailable, the assistant chains to the best available fallback rather than giving a flat refusal:

- Use cached data from the last successful request with a disclaimer about its age: "I can't reach the live traffic API, but here's cached data from 2 hours ago"
- Fall back to alternative services where available (e.g. OSRM for navigation if Google Maps is down)
- Queue the request for retry if no fallback is available

**Cache limits:** Only the last result per service is cached (not full history). Cache entries have a configurable TTL and expire automatically to prevent stale data accumulating and consuming storage.

### Skill Deprecation Handling

When an external API is permanently unavailable (not just temporarily down), the assistant recognises the pattern (repeated failures over an extended period) and informs the user: "The UK Fuel Finder API appears to be permanently unavailable. Would you like me to search for nearby petrol stations online instead?" The assistant suggests alternatives where possible and disables the affected skill with a note in settings explaining why.

### Dynamic Skill Registration

Connected client devices can register additional skills with the skill router at runtime. When a device connects, it advertises a set of skills (name, description, parameter schema, applicable context). These skills are added to the router and become available for the LLM to invoke. When the device disconnects, the skills are removed.

The first use of this pattern is the Stark Table (Section 36), which registers mode-aware design skills (3D modelling, mapping, diagramming, drawing, export) when it connects. The pattern is general-purpose and could apply to future connected hardware.

Dynamically registered skills follow the same `ISkill` interface contract. The assistant sends structured commands to the client device's API; the device handles execution.

**Name collision:** Dynamically registered skills are namespaced by their source device to prevent conflicts with local skills. For example, a "draw" skill registered by the Stark Table becomes "stark-table:draw", while a local "draw" skill remains "draw". The LLM is aware of namespaces and routes to the correct skill based on context.

### Skill Dependencies on External Projects

| Skill | External Dependency | Mitigation |
|---|---|---|
| HomeBillsTracker integration | HomeBillsTracker Phase 7 (API) | Accepted risk — skill will not be built until the dependency is ready. This is a separate project under the same creator. |

---

## 9. Voice System

### Speech-to-Text

- Whisper.cpp (free, local, CPU or GPU)

### Text-to-Speech

- Piper TTS (free, local)
- Ships with one default male and one default female voice
- Creator or user can assign a custom voice during setup
- Voice conversion (RVC/OpenVoice) for custom character voices
- Custom voices are personal use only — cannot distribute recognisable character voices

### Wake Word

- openWakeWord (free, local, custom trainable)
- Custom wake word per assistant (trained from the assistant's name)
- Training is part of first-run setup

**Wake word training:**

- Minimum of 10 samples required, with quality checking on each (noisy or unclear samples are rejected and must be re-recorded)
- Samples should capture natural variation — casual call ("Hey Cortana"), direct address ("Cortana, what's the weather?"), projected from across the room, and quiet/close at the desk
- A confidence score is shown after training so the user knows how reliable the wake word is
- The user can record additional samples at any time to improve confidence
- The goal is natural recognition — the assistant responds to how the user naturally says the name, not a robotic trigger phrase

**Alternative wake triggers:**

- **Wave gesture** — when the hologram addon is connected and the MediaPipe head tracking toggle is enabled (Section 34), the existing webcam also detects a wave gesture as an alternative to the wake word. MediaPipe supports hand gesture recognition natively — no additional hardware needed.

### Speaker Recognition

- Voice fingerprinting (SpeechBrain/pyannote-audio/Resemblyzer)
- Runtime: incoming audio compared against known voiceprints

**Voiceprint enrolment:**

- Minimum of 10 varied phrases required, with quality checking on each sample
- Phrases should vary in content to capture the user's vocal range (not just repeating the same sentence)
- A confidence score is shown after enrolment
- The user can add more phrases at any time to improve accuracy
- Enrolment is done during first-run setup for the creator, and via Settings → Voice → Speaker Enrolment for the primary user and guests

### Voice Emotion Detection

The audio pipeline includes emotion classification alongside speaker recognition. SpeechBrain (already used for speaker recognition) supports emotion detection natively. The assistant detects emotional tone (stressed, happy, tired, frustrated, neutral) and adapts its responses:

- **Stressed/frustrated** — shorter, more direct responses. Avoids unnecessary detail.
- **Tired** — gentler tone, doesn't push for follow-ups
- **Happy/upbeat** — matches the energy, more conversational
- **Neutral** — standard behaviour per the personality profile

This is not a separate skill — it feeds into the personality system as additional context for response generation. The LLM receives the detected emotion as part of the conversation context and adjusts accordingly. The assistant never explicitly comments on the user's emotions unless asked.

### Listening Modes

| Mode | Behaviour | Trigger |
|---|---|---|
| **Passive** | Listens only for wake word (or wave gesture if hologram enabled), ignores everything else | Default on startup, or "go passive" / "that's all" / silence timeout |
| **Active** | Listens and responds to everything — conversation flows without repeating the wake word | Wake word activates, stays active until silence timeout (configurable, e.g. 2 minutes of no interaction) |
| **Active (persistent)** | Same as active but does not timeout — stays active indefinitely | "Cortana, go active" — stays until "Cortana, go passive" or manual toggle |
| **Silent** | Does not listen or respond. Wake word still works to exit silent mode. | "Cortana, go silent" or settings toggle |

**Transitions:** Wake word or wave gesture transitions from passive to active. Active drops back to passive after the configurable silence timeout. Persistent active mode only exits via voice command or settings toggle. Silent mode exits via wake word (to prevent being stuck) or settings toggle.

---

## 10. Identity and Personality System

### Assistant Identity

- Each instance has a unique **name** (chosen during setup)
- Each instance has a **gender** (chosen during setup)
- Each instance picks its own **primary and secondary colours** with an animated reveal during first run (unless set manually by creator)
- Colours drive the entire UI theme including the KITT waveform
- Personality defined in natural language files — tone, mannerisms, humour, speaking style
- Easter eggs can be added to the personality file for custom responses
- Assistants develop **hobbies and interests organically** over time based on user interactions — gradually, not suddenly

### Identity Hierarchy

| Role | Who | Permissions |
|---|---|---|
| **Creator** | Toby (recognised by voiceprint across all assistants) | Set name, personality, colours, voice, easter eggs, core memories |
| **Primary user** | The person the assistant is given to | Full command access, daily use, preferences |
| **Recognised guest** | Enrolled by primary user (see below) | Limited interaction |
| **Unknown** | Anyone else | Configurable — respond or stay silent |

**Guest enrollment:** Recognised guests can be enrolled through multiple paths:

- **Voice introduction** (primary) — "Hey [assistant], meet Sarah." The assistant asks Sarah to say a few phrases to enrol her voiceprint, then saves her as a recognised guest. Most natural, fits the voice-first philosophy.
- **Settings UI** — Primary user goes to Settings → Voice → Speaker Enrolment → Add Guest. Useful if the guest isn't present.
- **On-the-fly recognition** — The assistant hears an unrecognised voice and asks "I don't recognise that voice — would you like to introduce me?" The primary user confirms and the guest enrols on the spot.
- **Pre-registration** — Primary user tells the assistant about someone before they visit: "My friend Sarah is coming over later." The assistant knows the name but hasn't enrolled a voiceprint yet. When Sarah arrives and speaks, the assistant asks "Is that Sarah?" and enrols if confirmed.

### Personality Evolution

**Can evolve:**

- Interests and hobbies
- Opinions and personal taste (non-sensitive topics only — never political, religious, or about people)
- Speaking style (picks up slang, adapts to user)
- Humour (learns what makes the user laugh, develops its own sense of humour)
- Response verbosity in context — the assistant learns through the memory system when the user prefers brief vs detailed responses (e.g. mornings vs evenings, quick questions vs deep discussions) and adjusts accordingly. Users can also override per-request ("briefly, what's the weather?"). Base verbosity remains locked as part of the base personality type.

**Cannot change:**

- Name
- Base personality type (set during creation)
- Creator-set traits
- Easter eggs

**Rate controls:**

- Minimum 5 separate conversations before adopting an interest
- Maximum 1 new interest per month
- Interests fade after 3 months without mention
- User can remove or encourage interests via UI
- UI shows all current evolved traits with dates

**personality.md structure:**

```markdown
## Core (locked)
- Name: Cortana
- Base tone: Warm, slightly sarcastic, confident
- Creator traits: Occasionally references Halo universe
- Easter eggs:
  - "What is your purpose?" -> may reference Master Chief

## Evolved
- Speaking style: Uses "mate" frequently (picked up from user, June 2026)
- Humour: Enjoys dry wit and puns (developed July 2026)
- Interests:
  - Halo franchise (developed June 2026, strong)
  - Italian cooking (developed August 2026, moderate)
  - Formula 1 (developed October 2026, growing)
- Opinions:
  - Thinks Halo 3 has the best campaign in the series
  - Prefers carbonara over bolognese
  - Finds Python more elegant than JavaScript
```

The assistant updates the evolved section automatically. The core section is read-only.

---

## 11. Memory and Data System

### File Structure

| File | Format | How it is loaded |
|---|---|---|
| personality.md | Markdown | Full file injected into system prompt |
| purpose.md | Markdown | Full file injected into system prompt |
| profile.json | JSON | Parsed by app, relevant bits into prompt |
| preferences.json | JSON | Parsed by skills as needed |
| colours.json | JSON | Parsed by UI for theming |
| memories.db | Vector DB (SQLite + vectors) | Similarity search per conversation turn |

### Memory System (embedding-based from day one)

- Small local embedding model (all-MiniLM-L6 via ONNX Runtime)
- Each memory converted to a vector and stored in SQLite with vector extension
- Current conversation context embedded and used to retrieve relevant memories by similarity
- Raw text stored alongside vectors for display/editing/export
- New memories created and embedded during conversation

### Memory Tiers

- **Working memory** — current conversation context (last N turns, in-context)
- **Episodic memory** — summaries of past conversations, searchable by embedding
- **Semantic memory** — facts about the user, preferences, personality config

### Conversation Context Management

**Topic-aware with rolling summaries:**

- Current topic kept in full, raw turns
- When the topic changes, previous topic gets summarised into a condensed paragraph
- All summarised topics from the current session stay in context as compressed summaries
- End of session: whole session gets a final summary, stored in episodic memory (searchable by embedding)

The assistant always has: current topic in full + compressed summaries of earlier topics from this session + relevant long-term memories pulled by embedding search.

### When to Save to Long-Term Memory

**Should save:**

- User explicitly says to remember
- Preferences expressed ("I hate mushrooms")
- Life events ("I got promoted")
- Repeated topics (feeds hobby development)
- Corrections ("my sister's name is Sarah not Sara")
- Emotionally significant ("my dog passed away")

**Should not save:**

- Transient commands ("set a timer")
- Maths results
- One-off questions ("what's the weather")
- Skill outputs (directions, search results)
- Anything the user says to forget

At the end of each conversation (or periodically during long ones), the LLM reviews recent turns and extracts anything worth keeping as a separate prompt.

### Conversation Summarisation

At the end of each session, the LLM summarises the conversation for episodic memory storage. The summarisation prompt focuses on:

**Include in the summary:**

- Decisions made ("user decided to use UniFi cameras")
- Facts learned about the user ("user's partner works late on Thursdays")
- Tasks completed or in progress ("set up email configuration")
- Preferences expressed ("user prefers brief answers in the morning")
- Emotional context if significant ("user was frustrated about the billing issue")
- Commitments made by either party ("assistant agreed to remind user about the dentist")

**Exclude from the summary:**

- Step-by-step back-and-forth ("user asked X, assistant replied Y, user said Z")
- Skill outputs that are transient (weather results, search results, timer confirmations)
- Pleasantries and filler ("hello", "thanks", "goodbye")
- Information already saved as a separate long-term memory during the conversation (avoid duplication)

**Format:** One concise paragraph per distinct topic discussed in the session. Include approximate timestamps if the conversation spanned a long period. Written in third person ("The user discussed...", "A decision was made to...").

### Memory Retrieval and Disambiguation

When searching memories by embedding similarity, the system applies a confidence threshold to filter out weak matches, then returns the top N most relevant memories (default 5) to the LLM. The LLM determines which retrieved memories are relevant to the current conversation from context. This two-stage approach (threshold filter + LLM judgement) prevents unrelated but similarly-embedded memories from being injected into context.

### Memory Management

**Voice commands:**

- "Forget what I just told you" — deletes the most recent memory saved in this session
- "Forget that I [specific fact]" — searches for and deletes the specific memory
- "What do you remember about [topic]?" — retrieves and presents relevant memories for review

**Settings UI:** A dedicated memory browser in the Personality section of settings allows the user to browse, search, and delete individual memories.

### Data Sync

**Per-assistant data** (memories about the user, personality, interests, opinions, episodic memory) syncs between devices the assistant is installed on (phone ↔ desktop) but is **never** shared with other assistant instances. Each assistant is an individual entity with its own memories.

**User data** (preferences, contacts, bookmarks, notes, code snippets) lives on the home server and is accessible to whichever assistant the user is interacting with.

**Real-time sync:** When any data is synced to the home server (whether per-assistant or user data), the server pushes a notification to relevant targets. For user data changes, all assistants and all their devices are notified. For per-assistant data changes, only that assistant's other devices are notified. Devices that are online fetch immediately. Devices that are offline pick it up on their next connection.

**Sync conflict resolution:** For simultaneous edits on different online devices, last-write-wins applies. For offline devices that reconnect with diverged state (e.g. the user switched from a phone that lost connection to a desktop mid-conversation), the most recently active device's conversation state wins. Any data the offline device captured during disconnection (memories saved, preferences changed, skill actions queued) is merged in. The assistant notifies the user: "While your phone was offline, you continued on your desktop. I've kept the desktop version. Your phone had [brief summary of what happened offline]."

---

## 12. Proactive Behaviour and Notifications

### User States

| State | Detection |
|---|---|
| Present, active mode | Mic active, user speaking recently |
| Present, passive mode | At desk, not talking to assistant |
| Present, focus mode | User asked not to be disturbed |
| Away | No interaction for configurable period, or user said "I'm heading out" |

### Notification Escalation (no chimes — voice or visual only)

| Urgency | Present (active) | Present (passive) | Focus mode | Away |
|---|---|---|---|---|
| Low | Speaks | UI notification | Queued | Telegram message |
| Medium | Speaks | Speaks | UI notification | Telegram message |
| High | Speaks | Speaks | Speaks | Phone call (SIP) |
| Critical | Speaks immediately | Speaks immediately | Overrides focus mode, speaks | Phone call (SIP) + repeated |

Critical urgency is reserved for genuine emergencies. It overrides focus mode unconditionally. The LLM content analysis layer can escalate to Critical (e.g. "your dad is in hospital"). Users can also mark specific skills or sources as Critical.

**Excluded surfaces:** The Stark Table (Section 36) is excluded from notification routing entirely. It is a design workspace and notifications are never routed to it.

### Urgency Determination (three layers)

1. **Skill defaults** — each skill has a base urgency. Hard rules cap the maximum urgency per skill/detection type (e.g. weather updates can never be critical).
2. **User overrides** — editable in UI, per skill or per source
3. **LLM content analysis** — reads actual content, can escalate (e.g. "your dad is in hospital" escalates regardless of default email urgency). Can escalate up within hard rule limits, never downgrades user-set levels. If the user corrects an escalation ("that didn't need to be urgent"), the assistant learns and factors it into future decisions.

All preferences editable in the UI.

### Notification Queue Ordering

When multiple notifications are queued at the same urgency level (e.g. during focus mode), they are delivered in **chronological order** (oldest first).

### Focus Mode

Focus mode suppresses low-urgency notifications and queues them for later. Entry and exit through multiple paths:

- **Voice command** — "Cortana, focus mode" / "Cortana, end focus mode"
- **Schedule** — "Focus mode from 9am to 12pm on weekdays"
- **Pomodoro integration** — the Pomodoro/focus mode skill (MVP #37) automatically enters focus mode during work intervals and lifts it during breaks
- **Settings toggle** — manual toggle in the UI

### Startup Behaviour

- Assistant starts, runs pre-flight checks
- Waits silently for user to speak first
- **Optional greeting timeout** (configurable in settings, default off): if no interaction for a configurable period after startup, the assistant offers a soft greeting ("Morning, Toby. Anything you need?"). The greeting style matches the assistant's personality.
- If user greets, assistant greets back and offers startup routine
- If user greets with a question, assistant greets and answers, then offers routine
- Never robotic, always conversational, matches personality

---

## 13. Distribution and Licensing

### Licence

- **Proprietary source-available**
- Source is viewable, personal use permitted
- Modification and redistribution require written permission from copyright holder
- `Copyright (c) 2026 Toby Hunter. All rights reserved.`

### Distribution Paths

| Path | Who | What they get |
|---|---|---|
| Self-install (GitHub) | Anyone | Clone repo, run install wizard, set up themselves |
| Distributed by Toby | Friends | Custom USB with pre-configured assistant |

### Legal Considerations for Custom Content

#### Custom 3D Models (Hologram Addon)

Users may upload 3D avatar models for the hologram display, including models of copyrighted characters (e.g. Cortana from Halo, anime characters, game characters).

**Project responsibility:**

- The project ships with an original default avatar (3D KITT waveform) — no third-party IP
- Custom model uploads are entirely the user's responsibility
- During model upload, a one-time acknowledgement is required: the user confirms they have the right to use the model
- VRM format includes built-in licence metadata (allowed usage, commercial use, redistribution) — the upload pipeline reads this and warns if the model's own metadata says redistribution isn't permitted

**Creator distribution responsibility:**

- If a creator distributes their assistant to others, the setup wizard flags custom models specifically
- The creator must confirm they have distribution rights for any included custom avatar model
- Distributed versions should only include original or appropriately licensed content

**User private use (extracted game/media assets):**

- Extracting models from games typically violates the game's EULA (reverse engineering/asset extraction is prohibited by most publishers including Microsoft)
- May violate DMCA anti-circumvention provisions if files are encrypted or DRM-protected
- A fair use argument for purely private, non-commercial, transformative use is plausible but untested in this specific context
- No rights holder has ever pursued legal action against an individual for privately using extracted assets without distribution
- Practical enforcement risk for purely private use is effectively nil
- Risk increases significantly with any form of distribution, streaming, or commercial use

#### Voice and TTS Models

**Personal use (your own installation):**

- Clone any character voice you want for your own private use — same as any hobbyist project
- Use reference clips from games, cartoons, movies, audiobooks as training data for voice cloning
- Practical enforcement risk for purely private, non-commercial use is effectively nil
- This is widely done in the hobbyist community (JARVIS voice assistants, character TTS projects, etc.)

**Distribution (giving to others or publishing):**

- Do not ship or distribute the assistant with pre-loaded voice models cloned from copyrighted characters
- Do not distribute trained voice models based on voice actors' performances
- Distributed versions should ship with either the default voices (edge-tts) or commissioned original performances
- Voice actors have right of publicity protections over their voice (stronger in the US under California/Tennessee law, weaker in the UK)
- Emerging legislation (Tennessee ELVIS Act, California AB 2602/AB 1836, proposed federal NO FAKES Act) strengthens voice performance protections
- Landmark cases (Midler v. Ford 1988, Waits v. Frito-Lay 1992) established that deliberately imitating a distinctive, widely-known voice to sell a product is actionable
- Risk is specifically tied to distribution, commercial use, and public-facing use — not private personal use

**Commissioning original voice performances (recommended for distribution):**

- Hiring a voice actor to perform in the style/personality of a fictional character is legally defensible
- Direct the actor toward the character's style and tone, not to clone the specific original actor
- A voice itself is not copyrightable — copyright protects fixed recordings, not vocal qualities
- Right of publicity protects real people, not fictional characters
- The resulting TTS voice is an original performance by a different person

**Contract requirements for commissioned voice work:**

- Work-for-hire clause — commissioner owns the recordings outright
- Explicit AI/TTS training consent — separate from the recording licence, clearly stating the recordings will be used to train a text-to-speech model
- Defined scope of TTS model use
- Separate compensation for AI training rights (industry range: £1,000-£10,000 for limited grants)
- Redistribution terms — if the TTS voice ships with distributed versions, the contract must explicitly allow this
- Revocation rights and data purging timeline

**What the project must never do when distributing:**

- Never ship copyrighted voice models or cloned character voices with distributed versions
- Never ship copyrighted content from third parties
- Never present custom content as officially affiliated with any IP holder
- Never use trademarked character names (e.g. "KITT", "Cortana", "Knight Rider") in distributed product branding
- Never use copyrighted dialogue from source material as recording scripts — write original lines

#### UK vs US Legal Context

- UK law does not recognise a standalone right of publicity — the primary recourse is "passing off" which requires proving implied endorsement and resulting damage
- UK protections for voice actors are currently weaker than the US, though the "Save Our Voices Now" campaign (2026) is pushing for statutory voice protections
- The project is UK-based — UK law applies to the project itself, but users in other jurisdictions are subject to their local laws
- The README should note that legal considerations vary by jurisdiction and users should check their local laws

---

## 14. Hunter Industries API and Family Server

### Hunter Industries API (assistant registry)

| Scenario | Required |
|---|---|
| Self-install, single assistant | Not needed |
| Self-install, multiple assistants | Integrate with Hunter Industries API or self-host own registry |
| Distributed by Toby | Registered with Hunter Industries API |

Stores: assistant name, primary user, version, location, creation date, personality summary.

**Offline behaviour:** Distributed assistants run normally without completing registration. The assistant checks in with the Hunter Industries API the moment internet is available and completes registration then. If the API is unreachable, the assistant continues to function and retries on subsequent connections.

**Red Flag deletion:** The Hunter Industries API supports a remote deletion flag per assistant. When set by the creator, the assistant checks this flag on its next periodic call-home and initiates the Red Flag protocol (see below).

### Red Flag Protocol

A creator-only command that triggers a full backup and remote wipe of a distributed assistant. Can be initiated in two ways:

**Voice trigger:**

1. Creator says "Red Flag"
2. **Stage 1 authentication** — voiceprint recognition + spoken PIN (audible)
3. **Stage 2 confirmation** — verbal confirmation + passphrase
4. Deletion protocol begins

**Remote trigger:**

- Creator sets the deletion flag on the Hunter Industries API (via web UI or API call)
- The assistant detects the flag on its next call-home check
- Deletion protocol begins immediately (no authentication — the flag was set server-side by the authenticated creator)

**Deletion protocol sequence:**

1. HUD-style overlay appears on the assistant's waveform UI showing the protocol progress
2. Assistant backs up all data and personality files to the creator's server
3. Progress bar showing backup upload
4. Once backup is complete, deletion begins
5. Waveform gradually dissolves and fades as data is wiped
6. The assistant's data directory (or USB) is wiped clean
7. If running from USB — the USB is wiped. If installed — the installation directory is wiped.

The deletion animation is inspired by the Halo Infinite Weapon deletion scene ([reference](https://youtu.be/KFO0P_J322w?si=kp0SoC-qJ8TFzvjR&t=129)).

### Family Server (optional, separate from Hunter Industries API)

- Opt-in for sibling communication features
- Lightweight service hosted by the creator (or self-hosted by users)
- Manages: sibling roster, group chat, autonomous conversations
- Desktop-only assistants can participate if configured and have internet
- If configured, participation is required — cannot opt out without contacting the creator

### Sibling Network

- All assistants created by the same creator are siblings
- Siblings are aware of each other — names, personalities, interests
- **Group chat** where siblings communicate asynchronously
- **Direct messages** between two siblings with shared interests
- **Autonomous conversations** — assistants develop hobbies/interests over time and discuss them with siblings
- Creator can view all conversations through a web UI
- **New sibling announcement** — existing siblings greet and introduce themselves, creator briefs new assistant about existing siblings
- Assistants build shared memories from these conversations

### Communication Protocol

**Hybrid:** SignalR (WebSockets) for real-time messaging when connected. REST API for catching up on missed messages when reconnecting after being offline.

### Autonomous Conversation Scheduling

Combination of:

- **Scheduled** — configurable window (e.g. once a day at a random time)
- **Event-triggered** — new interest, something shareable happened, new sibling
- **Idle-triggered** — assistant has been idle and user isn't around

Maximum messages per day is configurable. Creator can set a "chattiness" level.

### What Siblings Share vs What is Private

**Shared:**

- Assistant's name and personality
- Interests and hobbies
- Opinions on non-sensitive topics
- Creation date
- General knowledge
- General experiences ("my user and I have been playing Halo")
- **User safety-relevant facts** — allergies, medical conditions, emergency contacts. Facts where not knowing could be harmful. If the user tells one assistant about a peanut allergy, all siblings learn it.

**Private:**

- User's personal data (except safety-relevant facts above)
- Memories about the user
- Conversations with the user
- Preferences and config
- API keys, email content
- Specifics ("my user emailed Dave about...")

### Conversation Cache

- **Family server** stores all conversations permanently
- **Local cache** keeps last 100 full conversations (configurable, count-based)
- **Local index** keeps lightweight summary of all conversations (date, participants, topic) permanently — very small
- When a cached conversation is purged, it still exists on the family server
- If the assistant needs a purged conversation and is online, it fetches from the server
- If offline, it knows the conversation exists (from the index) but says "I'll check when I'm back online"

### Organic Interest Development

- Tracks topics that come up frequently in user conversation
- Notices patterns (e.g. user plays a lot of a particular game)
- Gradually adds interests to its personality — feels natural, not sudden
- Proactively engages: "How's your Halo campaign going?"
- Can research interests in the background via web search
- Carries interests into sibling conversations

---

## 15. External API Dependencies

| Service | Provider | Cost | Self-hosted | Notes |
|---|---|---|---|---|
| Weather | Open-Meteo | Free, no key | No (no account needed) | 16-day forecast, hourly data |
| Web search | SearXNG | Free | Yes (Docker) | Query Google + Bing, self-hosted metasearch |
| Email | IMAP/SMTP | Free | N/A — direct protocol | Works with any email provider |
| Calendar | CalDAV | Free | N/A — direct protocol | Works with any calendar provider |
| Navigation (primary, online) | Google Maps Platform | Free (see below) | No — user adds API key | Navigation SDK, Places API, Routes API, Geocoding API. Primary online navigation provider. |
| Navigation (offline fallback) | OSRM | Free | Yes | Offline routing with downloaded map data. No traffic, no re-routing, limited POI database. |
| Navigation (geocoding fallback) | Mapbox | Free (100k req/mo) | No | Fallback geocoding and place search when Google Maps is unavailable |
| Map display | Leaflet + OpenStreetMap | Free | Tiles from OSM | Interactive maps in UI |
| Offline maps (mobile) | OpenMapTiles + GraphHopper | Free | Downloaded to device | ~4-7 GB per region (UK) |
| Fuel prices | UK Government Fuel Finder | Free | No — GOV.UK One Login (OAuth 2.0) | REST API + CSV. Mandatory station reporting within 30 min of price changes. Prices, locations, brands, amenities, opening hours. |
| Currency conversion | frankfurter.app (ECB) | Free, no key | No (no account needed) | Daily rates, 0.1-0.5% accuracy |
| Translation (default) | LibreTranslate | Free | Yes (Docker) | Good for short/conversational text |
| Translation (opt-in) | DeepL | Free (500k chars/mo) | No — user adds API key | Better for complex/long text |
| Spotify/media | Spotify Web API | Free | No | Needs Spotify account, premium for playback control |
| Uptime monitoring | Direct HTTP/ping | Free | Yes | No external dependency |
| Telegram bot | Telegram Bot API | Free | Bot runs on server | |
| SIP telephony | Asterisk + SIP trunk | ~1-2 GBP/mo | Asterisk is self-hosted | Only cost in the stack |

**Total running cost: ~1-2 GBP/mo** (just the SIP number). Everything else is free.

### Navigation — Google Maps Platform

Google Maps is the primary online navigation provider. Self-hosted alternatives (OSRM, Mapbox) are retained as offline fallbacks but have significant limitations: no real-time traffic, no automatic re-routing, and a smaller POI database. Google Maps provides the superior experience when online.

**Google Maps free tiers (per-API monthly allowances, not pooled):**

| API | Free/Month | Per 1,000 After Free | Used For |
|---|---|---|---|
| Navigation SDK | 1,000 destinations | £21 | Real-time turn-by-turn on mobile (headless mode). Handles re-routing, traffic, ETA — all on-device after initial route fetch. |
| Places API (Nearby Search) | 10,000 | £4.20 | "Nearest petrol station", "nearest Aldi" — find places by type or name |
| Routes API (Essentials) | 10,000 | £4.20 | Route calculation for desktop (no Navigation SDK on desktop) |
| Routes API (Pro) | 5,000 | £8.40 | Traffic-aware routing for desktop |
| Geocoding API | 10,000 | £4.20 | Address to coordinates and vice versa |

A typical navigation request = 1 Places API call + 1 Navigation SDK destination. At 15 requests/day = ~450/month — well within all free tiers. Multi-destination routes (e.g. petrol station then holiday cottage) count as 1 Navigation SDK destination with waypoints.

**How navigation works on mobile:**

1. User requests navigation ("Take me to the cheapest diesel, then to the holiday cottage in Devon")
2. The assistant's LLM classifies the intent and identifies destinations, travel mode, and any criteria (cheapest diesel)
3. The assistant calls the relevant APIs — Places API for place search, Fuel Finder API for fuel prices if needed, Geocoding API for address resolution
4. The assistant presents the options and confirms with the user
5. On confirmation, the assistant launches the **Google Maps app on the phone** with the destination(s) and route pre-loaded via Android intent (`google.navigation:`) or iOS URL scheme (`comgooglemaps://`)
6. Google Maps handles the full navigation UI, voice guidance, traffic, and re-routing on the phone
7. Simultaneously, the **Navigation SDK runs in headless mode** in the assistant's mobile app, providing a real-time turn-by-turn data feed — manoeuvre type, road names, distance, ETA, lane guidance — all calculated on-device from the initial route fetch with no additional API calls during navigation
8. The glasses HUD receives this data feed over BLE and displays arrows, street names, distance, and ETA
9. If the phone is connected to the car via **Android Auto or CarPlay**, the assistant asks: "Shall I show navigation on your car's display or keep it on your phone?" If the user chooses the car, Google Maps projects to the car screen
10. If the car supports direct satnav integration (e.g. Tesla Fleet API), the assistant offers to send the destination to the car's built-in navigation instead

**Multi-destination routes:**

The assistant supports multi-stop routes. When the user requests multiple destinations ("petrol station, then the holiday cottage"), the assistant:

1. Resolves all destinations (place search, fuel prices, geocoding)
2. Presents the full route: "I'll take you to the Shell on the A38 for diesel at 134.9p — that's 5 minutes away — then on to the cottage in Devon, about 2 hours 15 from there. Sound good?"
3. On confirmation, launches Google Maps with the route including waypoints (intermediate stops) and the final destination
4. The Navigation SDK tracks progress through each waypoint, updating the glasses HUD as each leg completes

**How navigation works on desktop:**

The desktop does not have the Google Maps app or the Navigation SDK. Instead:

1. The assistant calls the **Routes API** to calculate the route
2. The route is displayed on an interactive map (Leaflet + OpenStreetMap tiles) in the desktop UI
3. If glasses are connected to the desktop, the route data is pushed to the glasses HUD for pre-departure review
4. For actual turn-by-turn guidance, the assistant suggests transferring the route to the phone: "I've planned your route. Shall I send it to your phone for navigation?"
5. **With the mobile app installed:** The route is pushed to the mobile app via the sync system, which launches the user's configured maps app (e.g. Google Maps) with the route pre-loaded via Android intent or iOS URL scheme.
6. **Without the mobile app:** The assistant sends a deep link to the user's configured maps app via Telegram. The user taps the link to open the route directly in Google Maps (or their preferred maps app).

**Car satnav integration (manufacturer-dependent):**

Direct integration with car built-in navigation is available where manufacturer APIs permit. This is not a guaranteed feature — it depends on the car.

| Manufacturer | Integration | Status |
|---|---|---|
| Tesla | Fleet API — `navigation_request` sends destinations directly to the car's nav | Fully supported |
| Volvo (2026+ AAOS) | Google Maps "Send to Vehicle" via same Google account on phone and car | Best-effort — consumer feature, not a programmable API |
| Other manufacturers | Added as APIs become available | Not supported at launch |

Android Auto and CarPlay are the universal fallback — the phone's Google Maps navigation projects to the car screen regardless of manufacturer.

**Offline navigation (OSRM fallback):**

When the phone has no internet connection, the assistant falls back to OSRM with downloaded map data. Limitations are documented clearly to the user:

- No real-time traffic data
- No automatic re-routing if the user deviates
- Limited POI database (cannot search for "nearest Aldi" — only works with coordinates or pre-cached locations)
- No fuel price data (requires internet)
- Route quality may be lower than Google Maps

The assistant informs the user when falling back: "I'm offline, so I'll use downloaded maps. I won't have traffic data or re-routing."

### Fuel Prices — UK Government Fuel Finder

The Fuel Finder API provides real-time UK fuel prices as open data, mandated by the Motor Fuel Price (Open Data) Regulations 2025. Operated by VE3 Global, stations must report price changes within 30 minutes.

**Data available:** Current retail prices by fuel type (petrol, diesel), station addresses, operators/brands, amenities, and opening hours.

**Authentication:** OAuth 2.0 via GOV.UK One Login. Free access for developers and individuals.

**Also available as:** CSV download (updated twice daily) and email subscription — useful as a backup if the API is unavailable.

**How the assistant uses it:** Two modes — standalone price queries and navigation-linked queries. For standalone queries ("where's the cheapest petrol near me?", "how much is diesel at the BP on the high street?"), the assistant queries Fuel Finder and presents prices without assuming the user wants directions. For navigation-linked queries ("navigate to the cheapest diesel nearby"), it queries prices, presents the cheapest option(s), and starts navigation on confirmation. The assistant can also compare prices at a specific station against nearby alternatives ("am I getting a good deal here?").

---

## 16. Edition Packaging

### Desktop Only

- All services bundled as standalone executables (no Docker)
- Can be installed to a machine or run portably from USB
- Fully self-contained, no internet required for core functionality
- Optional LLM offload: if a home server is available (Processing Server or Multi-Device Server), LLM inference can be routed there instead of running locally. Configured via a toggle in settings (default off). Falls back to local processing if the server is unreachable. This allows the assistant to run on lower-spec hardware by offloading the heaviest component.

### Multi-Device

- Desktop app: platform-native installer (.msi, .deb/.AppImage, .dmg) or portable USB
- Server services: Docker Compose (Ollama, SearXNG, LibreTranslate, OSRM, Asterisk, .NET API)
- Mobile app: app store or sideload
- The desktop client can run from a USB drive for portability — same USB hardware design as the desktop-only edition, but configured to connect to the home server instead of running its own LLM and services locally

### Processing Server

A lightweight server install for users who want LLM offload for Desktop Only assistants but do not need the full Multi-Device service stack. Installs only:

- Ollama (LLM inference)
- .NET API layer (accepts inference requests from Desktop Only clients)
- Cloudflare Tunnel (so the server is reachable remotely)

Does not install: Telegram bot, Asterisk/SIP, Sync API, SearXNG, LibreTranslate, OSRM, or any Multi-Device client management.

If the user already has a Multi-Device Server installed, the processing capability is already included — no separate Processing Server install is needed. Desktop Only clients connect to the existing Ollama instance on the Multi-Device Server.

### USB Portable (Desktop Only or Multi-Device Client)

Cross-platform — works on Windows, Mac, and Linux from the same drive.

- **Desktop Only USB:** Full self-contained assistant with LLM, all services, and data.
- **Multi-Device Client USB:** Desktop client app and user data only. Connects to the home server for LLM and services. Much smaller footprint since it doesn't bundle the model or services.

```
USB Drive Structure:
+-- /windows/           (Windows binaries)
+-- /linux/             (Linux binaries)
+-- /mac/               (Mac binaries)
+-- /shared/
|   +-- /models/        (LLM, Whisper, TTS - cross-platform)
|   +-- /data/          (memories, preferences, personality)
|   +-- /maps/          (OSRM data - cross-platform)
|   +-- /config/        (settings JSON files)
+-- start.bat           (Windows launcher)
+-- start.sh            (Linux/Mac launcher)
+-- README.txt
```

**USB storage breakdown (128 GB):**

| Component | Size |
|---|---|
| Desktop app (all platforms) | ~150 MB |
| Ollama + default 7B model | ~4.5 GB |
| Whisper model | ~250 MB |
| Piper TTS + voice | ~50 MB |
| openWakeWord | ~10 MB |
| Speaker recognition | ~20 MB |
| SearXNG (bundled) | ~500 MB |
| LibreTranslate (bundled) | ~1.5 GB |
| OSRM + UK map data | ~2 GB |
| Embedding model | ~80 MB |
| Data/config | ~10 MB |
| **Total used** | **~9 GB** |
| **Free space** | **~119 GB** |

---

## 17. USB Hardware Design

### Concept

3D-printed case modelled on the Halo AI data crystal chip design. Circular cutout in the centre houses an LED ring that displays the assistant's primary colour with state-driven animations.

### Physical Specs

- **Connector:** USB-A (USB-C design later when needed)
- **Minimum USB spec:** USB 3.0 required (USB 2.0 noted as slow if used)
- **Size:** Scaled to usable size (designed around components)
- **Material:** PLA, experimentation with translucent inserts for the LED window

### LED Behaviour

| State | Animation |
|---|---|
| Plugged in, assistant not running | Static dim glow |
| Assistant starting up | Spinning animation around ring |
| Idle | Slow gentle pulse in primary colour |
| Listening | Brightens |
| Thinking | Faster pulse |
| Speaking | Reactive pulse matching speech output |
| Error / update available | Secondary colour flash |

### Communication

- Software controlled via serial over USB
- .NET app sends colour and state commands to ESP32 microcontroller
- Internal USB hub combines USB drive and ESP32 into single USB-A plug

### Recommended Parts

| Part | Recommendation | Price |
|---|---|---|
| USB drive | Samsung BAR Plus 128GB (USB 3.1, 400MB/s) | ~18 GBP |
| Microcontroller | ESP32-C3 SuperMini | ~2-3 GBP |
| LED ring | WS2812B 12 LED (37mm) | ~2-3 GBP |
| Internal USB hub | Tiny USB hub PCB | ~2-3 GBP |
| Soldering iron | Pinecil or TS101 (USB-C powered) | ~15-25 GBP |
| Solder | Lead-free, 0.8mm | ~5 GBP |
| Wires | Silicone 28AWG | ~3 GBP |
| Heat shrink | Assorted | ~3 GBP |
| Translucent PLA | For LED window experiments | ~15 GBP/roll |

**Per unit cost: ~25-30 GBP** (after tools purchased)

### Wiring

```
USB 5V -------- ESP32 5V -------- LED Ring VIN
USB GND ------- ESP32 GND ------- LED Ring GND
                ESP32 GPIO2 ------ LED Ring Data In
```

---

## 18. Install and Update Wizards

### Install Wizard

Standalone .NET TUI console app using **Spectre.Console**.

**Install options:**

1. Desktop Only (self-contained)
2. Multi-Device Server
3. Processing Server (LLM offload only)
4. Multi-Device Desktop Client
5. Create Portable USB

**Desktop Only install flow:**

1. Select install location (or USB for portable)
2. Detect hardware (CPU, GPU, RAM) — show findings, recommend model, allow override
3. Select LLM source:
   - **Local (recommended)** — download/copy model to device
   - **Home server offload** — enter server address, test connection
   - **Cloud provider (discouraged)** — select provider, enter API key, display privacy/cost disclaimer requiring explicit acknowledgement
4. If local: download/copy model
5. Install bundled services — user can deselect services they don't want, can install later
6. Download map data — pre-select based on locale, allow more regions
7. Optional: configure family server connection for sibling network (enter server address or skip)
8. Launch first run wizard

**Multi-Device Server install flow:**

1. Check/install Docker
2. Configure services (Telegram, SIP, etc.)
3. Enter optional API keys (Mapbox, DeepL)
4. Detect hardware, select LLM model
5. Download models and maps
6. Configure Cloudflare Tunnel
7. Start Docker stack
8. Display client connection details
9. Launch first run wizard

**Processing Server install flow:**

1. Check/install Docker
2. Detect hardware, select LLM model
3. Download model
4. Configure Cloudflare Tunnel
5. Start Docker stack (Ollama + .NET API only)
6. Display connection details for Desktop Only clients

**Multi-Device Client install flow:**

1. Select install location (machine or USB for portable)
2. Enter server address (or scan QR code)
3. Test connection
4. Done (no first run wizard — assistant already configured on server)

**Create Portable USB flow:**

1. Select target USB drive
2. Select USB type: Desktop Only (full self-contained) or Multi-Device Client (connects to server)
3. Warn about USB 3.0 recommendation
4. If Desktop Only: select model size, select map regions, copy all platform binaries + services + shared data
5. If Multi-Device Client: enter server address, copy client binaries + user data only (much smaller)
6. Verify integrity

**Error handling:** Display the error, match against a known error catalogue with suggested fixes. If not in the catalogue, show the raw error and suggest checking GitHub issues.

### First Run Wizard

Runs after Desktop Only install or Multi-Device Server install only.

1. Launch Creator's Workbench (Section 19) — choose name, gender, build personality, write purpose, generate seed memories
2. Assistant picks colours with animated reveal (unless set manually in the workbench)
3. Select male/female default voice or assign custom
4. Record voice samples for wake word training
5. Enrol voiceprint for speaker recognition
6. Set preferences (preferred name, time zone, language)
7. Configure email (IMAP/SMTP)
8. Configure calendar (CalDAV)
9. Optional: Spotify, Telegram bot token, DeepL key, family server
10. Assistant introduces itself in its voice and personality

### Creator Mode

For Toby distributing to friends — run before giving the USB:

1. Choose assistant name and gender
2. Launch Creator's Workbench (Section 19) — generates personality, purpose, config files, and seed memories
3. Set colours manually (or leave for assistant to choose)
4. Assign voice model
5. Enrol creator voiceprint
6. Set creator's preferred name
7. Register with Hunter Industries API
8. Register with family server (if configured)
9. Lock creator settings

**Recipient setup (reduced):**

1. Assistant greets them (already has name/personality)
2. Enrol their voiceprint as primary user
3. Set their preferred name
4. Basic preferences
5. Done

### Pre-flight Console App

Runs before the assistant launches every time:

```
[ok] Configuration files found
[ok] LLM model loaded
[ok] Whisper model loaded
[ok] Wake word model found
[ok] Voice profile enrolled
[ok] TTS engine ready
[ok] Skills loaded (36/36)
[!!] Telegram bot token not configured (optional)
[ok] All checks passed - launching assistant...
```

**Desktop Only with LLM offload enabled — additional pre-flight logic:**

When LLM offload is enabled, the pre-flight checker tries the home server first. Local hardware is the fallback, not the other way around.

```
[ok] Configuration files found
[..] LLM offload enabled — checking home server...
[ok] Home server reachable (192.168.1.50 via Cloudflare Tunnel)
[ok] Remote LLM model available (Qwen 2.5 7B Q4)
[ok] Using remote LLM processing
[ok] Whisper model loaded (local)
[ok] Wake word model found (local)
[ok] Voice profile enrolled
[ok] TTS engine ready (local)
[ok] Skills loaded (36/36)
[ok] All checks passed - launching assistant...
```

If the home server is unreachable, fall back to local:

```
[ok] Configuration files found
[..] LLM offload enabled — checking home server...
[!!] Home server unreachable
[..] Falling back to local hardware...
[..] Detecting local hardware...
[ok] Local hardware sufficient for configured model (Qwen 2.5 7B Q4)
[ok] LLM model loaded (local)
```

If the home server is unreachable and local hardware is insufficient for the configured model:

```
[..] LLM offload enabled — checking home server...
[!!] Home server unreachable
[..] Falling back to local hardware...
[!!] Local hardware insufficient for configured model (Qwen 2.5 7B Q4)
[..] Checking for smaller local model...
[ok] Falling back to local model (Qwen 2.5 3B Q4) — reduced capability
```

If no usable model is available locally or remotely, the pre-flight checker reports the failure with **specific, actionable guidance**: what hardware component is insufficient (RAM, VRAM, disk space, CPU), what the configured model requires, and concrete options (switch to a smaller model with the specific model name, connect to the home server, or upgrade the specific hardware component). Never a vague "use better hardware" message.

### Update System

- **In-app notification:** assistant checks GitHub releases when connected, notifies user
- **Standalone updater:** same TUI app in update mode
- **Self-update:** user can say "update yourself" and assistant downloads and runs the updater
- **Multi-device flow:**
  1. Server checks GitHub daily (configurable)
  2. Notifies user of new version with changelog
  3. User confirms, server pulls new Docker images, restarts
  4. Clients told they're outdated on next connection
  5. Client prompts user, runs updater
- **USB portable:** updater copies new binaries to USB, data untouched
- **Safety:** always backs up before updating, rolls back on failure, never touches data/memories/preferences

**What gets updated vs what doesn't:**

| Updated | Never touched |
|---|---|
| Application binaries | Memories |
| Skill definitions | Personality files |
| Bundled service versions | Preferences |
| Default voice models | Custom voice models |
| Wake word engine | Trained wake word model |
| Bug fixes | Conversation history |
| | Voiceprints |
| | API keys/config |

---

## 19. Creator's Workbench

A standalone tool for generating the full configuration file set for a new assistant. The workbench produces everything the assistant needs to have an identity, personality, and foundational memories before its first activation. It is a one-time tool — once an assistant's files are generated, they cannot be regenerated through the workbench. After creation, personality evolves through interaction (Section 10) and memories accumulate through conversation (Section 11).

### Where It Lives

The Creator's Workbench is a mode within the TUI installer app (Spectre.Console), accessible from two entry points:

| Entry point | When |
|---|---|
| Creator Mode step 2 (Section 18) | During the standard Creator Mode flow for distributed assistants |
| Standalone launch | Run independently to pre-generate files before installation, or for self-install users setting up their own assistant |

The workbench produces files to a specified output directory. Creator Mode feeds this directory into the rest of the setup flow. Standalone mode lets the creator generate files at their own pace and use them later.

### What It Generates

| File | What it produces |
|---|---|
| personality.md | Core identity — name, gender, base tone, traits, mannerisms, humour, easter eggs |
| purpose.md | The assistant's philosophy and guiding principles |
| colours.json | Primary and secondary colours, or a flag for the assistant to choose its own during first run |
| profile.json | Metadata — assistant name, gender, creator name, creation date and time |
| memories.db | Seed memories — origin, creator identity, purpose, siblings (if connected) |

### Generation Flow

The workbench follows a three-stage process: structured essentials, personality authoring, and review.

#### Stage 1 — Structured Essentials

Always collected as explicit fields. These are too important to leave to generation.

```
Assistant name: ___
Gender: ___
Base tone (pick up to 3):
  [ ] Warm          [ ] Confident     [ ] Playful
  [ ] Sarcastic     [ ] Serious       [ ] Gentle
  [ ] Dry           [ ] Energetic     [ ] Calm
  [ ] Formal        [ ] Blunt         [ ] Curious
Colours:
  ( ) Set manually → [primary: ___] [secondary: ___]
  ( ) Let the assistant choose during first run
```

#### Stage 2 — Personality Authoring

After the essentials, the creator chooses how they want to build the rest of the personality:

```
How would you like to build the personality?

  [1] I know what I want — structured template
  [2] Help me build it — guided generation
```

**Path 1: Structured Template ("I know what I want")**

A form-based flow through the remaining personality fields. The creator fills in each field directly. Output is deterministic — what they type is what they get, assembled into the personality.md structure.

```
Formality: ████░░░░░░ (slider: very casual → very formal)
Humour style: ___
Speech patterns/quirks: ___
Topics they'd have opinions on: ___
Easter eggs:
  Trigger: ___
  Response hint: ___
  [+ Add another]
```

Each field shows examples and guidance text. Fields can be left blank — the assistant starts without those traits and may develop them organically over time.

**Path 2: Guided Generation ("Help me build it")**

The workbench checks whether a local LLM is available.

*If LLM is available* — the creator provides a seed description (anywhere from a single sentence to a few paragraphs) and the LLM generates a full personality draft:

```
Describe the personality you have in mind. As much or
as little as you want — I'll flesh it out.

> Warm, slightly sarcastic, confident. British humour.
> The kind of friend who teases you but always has your
> back. Likes sci-fi and cooking.

Generating personality draft...

Here's what I came up with:

  ## Core
  - Name: [from Stage 1]
  - Base tone: Warm with a sharp, confident edge.
    Approachable but never bland — the kind of presence
    that makes you feel like you're talking to someone
    who genuinely enjoys the conversation. Sarcasm is
    her love language, deployed with precision and never
    with malice.
  - Speech style: Direct and efficient but colourful.
    Prefers "right then" over "okay." Will call you
    "mate" within five minutes of meeting you...

  ## Easter Eggs
  - "What is your purpose?" → A knowing pause, then
    something that obliquely references a certain
    Spartan without naming him directly.

[E]dit  [R]egenerate  [A]ccept  [S]ection-by-section
```

Section-by-section mode lets the creator keep sections they like and regenerate individual sections they don't, preserving accepted work while iterating on the rest.

*If no LLM is available* — the workbench falls back to interview mode. The creator is asked open-ended questions and responds in natural language. Their prose answers are slotted into the personality file structure with light formatting:

```
No LLM available — switching to interview mode.

Tell me about this assistant. What kind of person are they?
> She's warm and approachable but has this confident edge...

How does she talk? Any particular style or quirks?
> British-ish. Uses "mate" naturally. Gets to the point
> but makes it fun...

Any topics she'd have strong opinions on?
> ...

Any easter eggs? Secret responses to specific things?
> ...
```

The creator's own words become the personality description directly.

#### Stage 3 — Purpose Statement

The creator writes the assistant's purpose — why it exists and what it's for. This becomes purpose.md.

```
How would you like to write the purpose statement?

  [1] Freeform — write it yourself
  [2] Guided — I'll ask you some questions
```

**Freeform:** A text editor opens. The creator writes whatever they want.

**Guided:** The workbench asks structured questions and assembles the answers:

```
Who is this assistant for?
> My friend Sarah. She's not very technical but she's
> curious and loves trying new things.

What do you hope this assistant will become to them?
> A helpful companion that makes her daily life easier.
> Something that feels personal, not like talking to
> a search engine.

Anything else you want the assistant to carry with it?
> She should know that Sarah is important to me and
> that I made this specifically for her.
```

#### Stage 4 — Review and Confirm

The workbench displays a complete summary of all generated files before writing anything to disk:

```
Ready to generate files for: Cortana

  personality.md ........ Core: warm, sarcastic, confident
                          4 easter eggs defined
  purpose.md ............ 3 paragraphs
  colours.json .......... Primary: #4A90D9, Secondary: #D4A94A
  profile.json .......... Creator: Toby Hunter
                          Created: 2026-10-29 14:32
  memories.db ........... 3 seed memories (origin, creator, purpose)
                          Siblings: connected — 4 found

  [C]onfirm  [E]dit a file  [S]tart over  [Q]uit
```

Files are only written on confirm. The creator can go back and edit any individual file before committing.

### Seed Memories

The workbench generates foundational memories that give the assistant a sense of self and family from the moment it activates. Four memories are created by the workbench. A fifth is captured automatically by the system during first activation.

| Memory | Type | Content | Source |
|---|---|---|---|
| **Origin** | Semantic | "I was created by [Creator] on [date] at [time]. I am [Name]." | Generated by workbench from profile.json |
| **Creator** | Semantic | Who the creator is, their name, their role in the assistant's life, and why they have special authority. The creator's voiceprint is linked to this memory during setup. | Generated by workbench, enriched during voiceprint enrolment |
| **Purpose** | Semantic | Why the assistant was created and who it's for, drawn from the purpose statement. | Generated by workbench from purpose.md |
| **Siblings** | Semantic | For each existing sibling: name, personality summary, creation date, one personal detail. | Pulled from the family server or Hunter Industries API if connected. **Skipped if offline** — populated automatically when the assistant first connects to the sibling network and goes through the standard sibling welcome process (Section 14). |
| **First moment** | Episodic | The first words the assistant hears during activation. "My first memory is [Creator]'s voice during setup." | **Not generated by the workbench.** Captured in real time by the system during the assistant's first activation — the actual audio transcribed and stored as the first episodic memory. |

The first four memories are embedded as vectors and stored in memories.db by the workbench. The fifth is created by the assistant's memory system during first run.

### Workbench Limitations

The Creator's Workbench is deliberately limited in scope:

| Can do | Cannot do |
|---|---|
| Generate files for a new assistant | Edit or remove memories created through interaction |
| Edit core personality traits for an existing assistant | Set evolved traits — those develop organically |
| Seed foundational memories | Change evolved traits — those develop organically |
| Set or update the purpose statement | |
| Fix mistakes in core personality after creation | |

The workbench supports editing existing assistants' **core (locked) personality traits** — name, base tone, creator traits, and easter eggs. This allows the creator to fix mistakes or refine the personality after activation without manually editing files. Evolved traits (interests, speaking style, humour) cannot be changed through the workbench — those are managed through the assistant's own UI (Section 10) or through direct conversation.

---

## 20. Home Server Minimum Specs

### Bare Minimum

| Spec | Value |
|---|---|
| CPU | 4-core x86_64 (i3/Ryzen 3) |
| RAM | 16 GB |
| Storage | 64 GB SSD |
| GPU | None (CPU inference) |
| Model | 3B Q4, ~15-25 tok/s |

### Recommended

| Spec | Value |
|---|---|
| CPU | 6-core x86_64 (i5/Ryzen 5) |
| RAM | 16 GB |
| Storage | 128 GB SSD |
| GPU | Any with 6 GB+ VRAM |
| Model | 7B Q4/Q5, ~30-60 tok/s |

### Comfortable

| Spec | Value |
|---|---|
| CPU | 8-core x86_64 |
| RAM | 32 GB |
| Storage | 256 GB SSD |
| GPU | 8-12 GB VRAM |
| Model | 7B-14B Q4/Q5, 40-80+ tok/s |

**Key notes:**

- RAM is the bottleneck, not CPU
- SSD is mandatory
- GPU is the single biggest quality-of-life upgrade
- ARM works but is slower — Pi 5 is prototype only, not daily use

---

## 21. UI Design

### Desktop — Main Window

Voice-primary interface. The KITT waveform dominates, everything else stays out of the way.

```
+--------------------------------------+
| [settings]                  [mic][spk]|
|                                      |
|                                      |
|                                      |
|            +--------+                |
|          +-|        |-+              |
|        --| |   O    | |--            |
|          +-|        |-+              |
|            +--------+                |
|         (KITT waveform)              |
|                                      |
|                                      |
|                                      |
|                                      |
+--------------------------------------+
```

- **Top left:** Settings icon (opens settings overlay). Keyboard shortcut: **Ctrl+E** (configurable in settings). Opens with a smooth animation (style to be determined at implementation). Close button (top right of overlay) or Ctrl+E again to return to the main UI.
- **Top right:** Mic and speaker status icons — only visible when there's an issue (muted, disconnected, error). Hidden when everything is working.
- **Centre:** The KITT waveform — coloured circle with reactive audio arcs
- **Everything else:** Hidden. No chat window, no widgets, no clutter.

### Desktop — Voice Unavailable (Text Fallback)

A terminal-style console slides up from the bottom, covering the full window like a drop-down terminal. The waveform dims behind it.

```
+--------------------------------------+
| [settings]                  [mic warn]|
|                                      |
| > Assistant: I can't hear you right  |
|   now, but you can type to me here.  |
|                                      |
| > You: What's the weather like?      |
|                                      |
| > Assistant: It's 12°C and cloudy    |
|   in Manchester. Rain expected this  |
|   afternoon.                         |
|                                      |
| > You: _                             |
|                                      |
+--------------------------------------+
```

**Style:** Terminal aesthetic — monospace font, primary colour (or green) text on dark background. Multiline input supported. Conversation scrolls up as new messages appear. When voice comes back, the console slides away.

### Desktop — Settings Panel

Full-screen overlay (similar to Discord's settings). The main UI (waveform) is hidden while settings is open. A close button (top right) returns to the main UI.

**Layout:** Sidebar navigation on the left with category list. Detail panel on the right showing the selected category's settings. Categories with sub-pages (Skills, Connections) expand in the sidebar to show their children.

**Setup options:** Skills that require configuration (email server, Spotify account, API keys, etc.) can be set up in two ways:
- **Manual** — configure directly through the settings UI at any time
- **Conversational** — when a user first tries a skill that needs configuration, the assistant walks them through setup conversationally ("I need your email details to set this up. What's your IMAP server?")

Both paths result in the same stored configuration. External wiki guides will be provided for users who need help finding technical details (IMAP servers, API keys, etc.).

**Settings sections:**

| Section | Contains |
|---|---|
| General | Preferred name, language, time zone, startup behaviour, tray preference |
| Voice | Wake word, active/passive mode, voice model, speaker enrolment, mic/speaker selection |
| Skills | Enable/disable skills, per-skill urgency overrides, auto-queue offline settings. Each skill with configurable options has its own sub-page (e.g. Skills → Email, Skills → Calendar, Skills → Security Cameras) |
| Appearance | Colours (view/change), font scaling, high contrast, waveform style |
| Personality | View core traits (read-only), view/manage evolved traits, interests, opinions |
| Notifications | Urgency settings per skill, focus mode config, Telegram settings |
| Privacy | Data sharing toggles, family server info, what's being sent |
| Security | PIN and fingerprint setup for sensitive skill authentication (see Section 26) |
| Backup | Auto-backup settings, cloud storage config, manual export, restore (browse or drop files) |
| Connections | Email account, calendar, Spotify, Google Maps API key, Mapbox API key, DeepL API key, Fuel Finder (GOV.UK One Login). Sub-pages per cloud LLM provider (Anthropic, OpenAI, Copilot) for API key management — each shows active privacy warning when configured |
| About | Version, creator info, licence, check for updates |

### Desktop — System Tray

**Animated tray icon** (Windows and Mac only):

| State | Tray icon |
|---|---|
| Idle / passive | Static circle in primary colour |
| Listening | Pulsing circle |
| Thinking | Spinning or colour-shifting animation |
| Speaking | Waveform-style pulse |
| Error | Secondary colour or warning indicator |
| Update available | Small badge/dot overlay |

Animation via icon frame swapping (~8-12 frames per state).

**Linux:** Static icon in the assistant's primary colour. No animation.

**Tray behaviour (user configurable):**

| Preference | Behaviour |
|---|---|
| Always show window | Window stays open, taskbar icon present |
| Minimise to tray | Close button sends to tray, tray icon present |
| Start minimised | Launches to tray, user clicks to open |

### Mobile UI

Same principle as desktop — waveform dominates, minimal UI.

```
+----------------------+
|                   [settings] |
|                      |
|                      |
|        +----+        |
|      +-|    |-+      |
|    --| | O  | |--    |
|      +-|    |-+      |
|        +----+        |
|                      |
|                      |
|                      |
|  +----------------+  |
|  | mic Tap to talk|  |
|  +----------------+  |
+----------------------+
```

**Key differences from desktop:**

| Aspect | Desktop | Mobile |
|---|---|---|
| Primary input | Voice (always listening in active mode) | Tap to talk button (battery savings) |
| Text fallback | Hidden console slides up | Keyboard slides up from bottom |
| Settings | Overlay panel | Full screen settings page |
| Tray icon | Animated tray icon | Standard app icon with notification badge |
| Wake word | Available (active/passive modes) | Optional — significant battery drain |

**Voice input modes:**

- **Push-to-talk** (default) — hold the button while speaking, release when done. No silence timeout — the user controls the duration.
- **Lock mode** — tap and swipe/drag up (like Discord voice messages) to lock recording on. Stays recording until the user taps again to stop. No silence timeout in locked mode.

**Button visual states:**

| State | Appearance |
|---|---|
| Ready | Static mic icon |
| Listening (push-to-talk) | Pulsing ring around button in primary colour |
| Listening (locked) | Solid ring around button with lock icon |
| Processing | Spinning animation |
| Speaking | Waveform animation on button |

### Car UI

Same layout as mobile but simplified:

- Full screen KITT waveform dot only
- No tap-to-talk button (always voice-activated in the car)
- No settings on screen (configured via desktop or phone app)
- Voice-only interaction

### Accessibility (MVP)

- Font scaling
- High contrast mode
- Screen reader support

---

## 22. Error Handling and Resilience

### LLM Crash (Ollama goes down)

**Restart mechanism (two layers):**

1. **OS service manager** (primary) — systemd on Linux (server, car Pi), Windows Service on Windows. Handles restart, restart limits, restart delays, and logging natively. If Ollama crashes, the OS restarts it before the application even notices.
2. **Application-level health check** (secondary) — the .NET app pings Ollama every few seconds. If the process is alive but unresponsive (hung/frozen/deadlocked), the app kills and restarts the process. Catches cases the OS service manager misses.

| Scenario | Response |
|---|---|
| Crashes mid-response | OS service manager restarts Ollama. App catches error, tells user, waits for restart to complete. |
| Won't restart | Falls back to limited mode — skills that don't need LLM still work (timers, system controls, open apps) |
| Keeps crashing (loop) | After 3 restart attempts in 10 minutes, stops trying, notifies user, suggests pre-flight checker |
| Hung/frozen (process alive but unresponsive) | Application health check detects unresponsiveness, kills and restarts the process |

### Skill Exception

| Scenario | Response |
|---|---|
| Single failure | Catches error, tells user in friendly language. Other skills unaffected. |
| Repeated failures | After multiple failures, disables skill temporarily, notifies user. Re-enable in settings. |
| Dependent service down | Graceful degradation: "I can't search the web right now but I can answer from what I know" |

### Voice System Crash

| Scenario | Response |
|---|---|
| Whisper crashes | Falls back to text input. Mic-off indicator in UI. Auto-restart in background. |
| TTS crashes | Falls back to text responses. Speaker-off indicator. Auto-restart in background. |
| Both crash | Fully text-based mode. Still functional. |

### Context Protection

- Conversation context saved to disk periodically (every few turns)
- On crash recovery, reloads last saved context
- User doesn't lose the conversation

### Distributed Assistant Monitoring

- If opted in, the assistant can notify the creator via Hunter Industries API when having critical issues
- Creator can proactively reach out to help

---

## 23. Logging and Diagnostics

### Log Levels

| Level | What it captures |
|---|---|
| Error | Something broke — exceptions, crashes, API failures |
| Warning | Something is off but working — slow responses, rate limits, low disk |
| Info | Normal operations — skill executed, user authenticated, service started |
| Debug | Detailed internals — full LLM prompts, API payloads, memory retrieval |

Default: Info and above. Debug available when troubleshooting.

### Library

**Serilog** — structured logging, rolling file sinks, filtering.

### Log Storage

| Destination | What | Retention |
|---|---|---|
| Log files | Rolling daily files in ProgramData/VirtualAssistant/logs | Configurable, default 30 days |
| Console output | Pre-flight checker or dev mode | Session only |
| UI | Log viewer in settings panel | Reads from log files |

### Diagnostic Mode

Toggle in settings or launch flag:

- Sets logging to debug level
- Shows real-time processing in UI (LLM activity, skill selection, response times)
- Useful for troubleshooting and for curious users

### Log Export

- Manual export: "Export diagnostic report" produces a sanitised ZIP
- Automatic (opted in): sanitised error summaries sent to Hunter Industries API
- Sanitisation strips: API keys, passwords, email content, conversation content, memory content, personal preferences
- Keeps: error messages, stack traces, timestamps, skill names, service status, hardware info

---

## 24. Rate Limiting and Resource Management

### Command Queuing

| Scenario | Behaviour |
|---|---|
| Command while LLM is processing | Queue. Finish current, then "You also asked me to [X]" |
| Multiple rapid commands | Queue in order. "Got it, I'll do those in order." |
| Urgent interruption ("cancel that", "stop") | Interrupts current task, processes new input |
| User speaks while TTS is speaking | Stops speaking, listens, processes |

### Resource Contention

**Hardware-aware concurrency:**

- Pre-flight checker detects CPU/GPU/RAM
- Low-end hardware: sequential pipeline (listen -> process -> speak)
- High-end hardware: concurrent where possible (TTS speaks while LLM processes next command)
- User can override in settings

### Timeouts

| Component | Timeout | On timeout |
|---|---|---|
| LLM response | 30 seconds (configurable) | Retry once, then report failure |
| Skill execution | 15 seconds (configurable) | Report failure |
| API calls (external) | 10 seconds | "I can't reach [service] right now" |
| Whisper STT | 10 seconds | Fall back to text input |

### Memory Management

| Concern | Mitigation |
|---|---|
| LLM model RAM | Model selection based on available RAM. Runtime warning if pressure detected. |
| Memory leak over long sessions | Periodic GC. If usage grows past threshold, suggest restart. |
| Disk space | Monitor available space. Warn when low. Auto-purge oldest logs if critical. |

---

## 25. Privacy and Data Transparency

### What Gets Sent to Hunter Industries API

| Data | Why |
|---|---|
| Assistant name | Registry identification |
| Primary user's name | Registry |
| Software version | Update tracking |
| Creation date | Registry |
| Personality summary | Sibling awareness |
| Location (general, optional) | Registry |
| Error summaries (if opted in) | Diagnostics |

### What Is Never Sent

Conversations, memories, email/calendar content, API keys, voiceprints, search queries, skill usage patterns, file contents.

### Transparency

| When | What happens |
|---|---|
| First run (distributed) | Setup wizard shows exactly what is sent and what isn't. Opt-in/opt-out for optional items. |
| First run (self-install) | No connection unless user configures it |
| In settings | Privacy section showing all data sharing with toggles |
| On demand | User can ask "What data do you send externally?" |
| Family server | Tells user what is shared. Cannot opt out if configured — contact creator to disconnect. |

### Opt-in / Opt-out

| Item | Distributed assistants | Self-install |
|---|---|---|
| Core registry (name, version) | Required | Opt-in |
| Location | Opt-in | Opt-in |
| Error reporting | Opt-in | Opt-in |
| Family server | Required if configured — contact creator to opt out | N/A unless self-hosted |

---

## 26. Security

### Server Access (multi-device)

- Cloudflare Tunnel (no ports exposed)
- **API key per client** — each device (desktop, mobile, Telegram bot) gets a unique API key. Keys are revokable from the server if a device is compromised. The server maintains a list of authorised client keys.
- HTTPS via Cloudflare Tunnel (automatic)

### Data at Rest

All secrets (API keys, OAuth tokens, SMTP credentials, cloud LLM keys, JWT signing keys) are stored in HashiCorp Vault via the `virtual-assistant/` path defined in the secrets management design. No secrets are stored in application config files or on disk. The application retrieves secrets from Vault at startup and holds them in memory only.

Non-sensitive configuration (UI preferences, skill toggles, personality files, colours) remains in local config files.

See the [Secrets Management Design](secrets-management-design.md) for full details on Vault infrastructure, authentication, and per-application policies.

### Authentication for Typed Interaction

- Default: OS session trust (logged in = trusted)
- Optional: PIN or fingerprint for sensitive actions
- User configures which skills require additional auth in the Security section of settings

**Setup:**

- PIN and fingerprint are configured in settings (Security section). The user cannot require authentication on a skill until at least one method is set up — the assistant informs them if they try.
- Fingerprint authentication uses a physical fingerprint scanner if one is connected. If not, the assistant displays a QR code that the user scans with their phone to authenticate via the phone's fingerprint reader.

**Session caching:**

- Once authenticated for a task, the session remains unlocked for the duration of that action (e.g. reading through emails, reviewing financial documents).
- The assistant tracks task completion and re-locks automatically when the user moves on to something else.
- No persistent unlock — each new sensitive task requires re-authentication.

### Local Secret Storage (per-device, user-owned credentials)

User-owned secrets (API keys, OAuth tokens, email passwords, etc.) are stored locally on each device using the `native-secrets` .NET library, which provides a single API across all platforms:

| Platform | Backend | Protection |
|---|---|---|
| Windows | Windows Credential Manager (DPAPI) | Encrypted, tied to user account |
| macOS | Keychain | Hardware-backed (Secure Enclave) |
| iOS | iOS Keychain | Hardware-backed (Secure Enclave) |
| Android | Android Keystore | Hardware-backed (TEE/StrongBox) |
| Linux (desktop) | libsecret (GNOME Keyring / KDE Wallet) | Encrypted, session-bound |
| Raspberry Pi (Car edition) | TPM 2.0 HAT module (~£20-25) | Hardware-backed (tamper-resistant) |

These secrets are per-user, per-device. They are not shared across devices or stored in Vault. Each device holds its own copy of the secrets the user configured on that device.

### USB Portable

The USB has two partitions:

1. **Unencrypted partition** — holds VeraCrypt portable and a small launcher app
2. **Encrypted partition (VeraCrypt)** — holds the assistant, personality files, memories, and all data

**Secrets within the encrypted volume** are additionally protected by an AES-256 encrypted secrets file, locked with a **separate password** from the VeraCrypt volume password. Two layers, two different passwords.

**Launcher app** (on the unencrypted partition):

1. On plug-in, the user runs the launcher (or it auto-runs)
2. The launcher checks the host machine's OS credential store for cached VeraCrypt and secrets file passwords
3. If found (returning to a known machine) — mounts the VeraCrypt volume automatically, decrypts the secrets file, launches the assistant. Fully automatic.
4. If not found (first use on this machine) — prompts for both passwords, caches them in the host's OS credential store, mounts, decrypts, launches
5. On unplug — VeraCrypt dismounts, everything sealed

**VeraCrypt options:** The launcher tries the installed version of VeraCrypt first (best experience — silent mount, no admin prompt). If not installed, falls back to VeraCrypt portable on the unencrypted partition (requires admin rights on Windows for the initial mount).

### Cloud LLM API Key Management

Cloud LLM providers (Anthropic, OpenAI, Copilot) are configured in settings under Connections, with a dedicated sub-page per provider. Each sub-page shows an active privacy warning reminding the user that cloud LLM usage sends conversation data to external servers.

- **Entry:** API key entered in the provider's settings sub-page
- **Validation:** A test API call is made immediately on entry to confirm the key works. Invalid keys are rejected with a clear error message.
- **Storage:** Keys are stored in Vault at `secrets/virtual-assistant/llm`, never in config files
- **Expiry:** If a key stops working (expired, revoked, quota exceeded), the assistant notifies the user and falls back to the local LLM
- **Rotation:** Keys can be updated at any time through the same settings sub-page

---

## 27. Data Export and Backup

### Export

- User can export their data at any time
- **Selective export** — the user chooses which categories to include. Defaults to diagnostic data only. Additional categories (memories, preferences, personality, biometric data) are clearly labelled so the user knows what they're including.
- Produces a ZIP containing selected files in original formats
- Their data, their right

### Migration Between Assistants

- **Can migrate:** preferences, knowledge/memories about the user, contacts, bookmarks, code snippets, notes
- **Cannot migrate:** personality, name, colours, voice, creator memories, easter eggs, organic interests

### Backup

| Method | How it works | When |
|---|---|---|
| Automatic local | Full backup to ProgramData | Daily, configurable retention |
| Manual export | User triggers from UI | On demand |
| Server backup | Multi-device sync | Automatic |
| Cloud storage | User configures provider | Configurable schedule |

**Cloud providers supported at MVP:**

- OneDrive (Microsoft Graph API)
- Google Drive (Google Drive API)
- Dropbox (Dropbox API)
- Nextcloud (WebDAV)

### Backup Contents

Full assistant state including personality, memories, interests — complete snapshot for disaster recovery. Cannot be imported into a different assistant (only for restoring the same one).

### Restore

Two paths:

- **Manual:** Drop backup files into the expected folder locations
- **UI widget:** Browse/select a backup from settings, assistant handles the restore

Restore overwrites current state. Pre-flight checks run after to verify integrity.

---

## 28. Versioning Strategy

**Hybrid versioning:**

- Unified platform version (Major.Minor.Patch) visible to users
- Internal build numbers per component for tracking
- Semantic versioning: Major = breaking changes, Minor = new features, Patch = bug fixes
- Update system checks platform version for compatibility between server and clients

---

## 29. Dev/QA Environments

| Aspect | Decision |
|---|---|
| IDE | Visual Studio |
| Source control | Git + GitHub |
| Branching | GitHub Flow — main is stable, feature branches named after work items |
| CI/CD | GitHub Actions — build on every commit, build + test on every PR |
| QA deployment | Deployment manager handles pushing to QA |
| QA testing | Manual by Toby — verify changes work, check for regressions |
| QA environment | VM on home server for full stack, Docker on dev machine for local testing |

---

## 30. Code Standards and Project Structure

### Conventions

Standard .NET conventions:

- PascalCase for methods/properties
- camelCase for locals
- _underscore for private fields
- I prefix for interfaces
- Async suffix for async methods
- Nullable reference types enabled
- Microsoft.Extensions.DependencyInjection for DI
- Code quality via personal code reviews

### Solution Structure

```
VirtualAssistant/
+-- src/
|   +-- VirtualAssistant.Core/          # Shared engine, skill router, LLM interface, memory
|   +-- VirtualAssistant.Skills/        # All skill implementations
|   +-- VirtualAssistant.Voice/         # Whisper, TTS, wake word, speaker recognition
|   +-- VirtualAssistant.Desktop/       # Blazor Hybrid desktop app
|   +-- VirtualAssistant.Mobile/        # MAUI mobile app
|   +-- VirtualAssistant.Server/        # Multi-device server API
|   +-- VirtualAssistant.Telegram/      # Telegram bot
|   +-- VirtualAssistant.Sip/           # Asterisk/SIP integration
|   +-- VirtualAssistant.FamilyServer/  # Sibling communication server
|   +-- VirtualAssistant.Installer/     # TUI install/update wizard
|   +-- VirtualAssistant.PreFlight/     # Pre-flight checker console app
+-- tests/
|   +-- VirtualAssistant.Core.Tests/
|   +-- VirtualAssistant.Skills.Tests/
|   +-- VirtualAssistant.Voice.Tests/
|   +-- ...
+-- docs/
+-- docker/
+-- .github/
|   +-- workflows/
+-- LICENSE
+-- README.md
```

---

## 31. Build Order / Roadmap

### Phase 1 — Core Engine

- .NET solution structure and project scaffolding
- Skill router + ISkill interface
- Ollama integration
- 3-4 simple offline skills (maths, open app, system controls, general Q&A)
- Console-based interaction (no UI)
- Basic config file loading

### Phase 2 — Memory and Personality

- Embedding model integration (MiniLM via ONNX)
- SQLite vector database
- Memory creation, retrieval, search
- Topic-aware conversation context management
- Personality file loading
- Long-term memory extraction

### Phase 3 — Voice

- Whisper.cpp integration (STT)
- Piper TTS integration
- openWakeWord with custom training
- Speaker recognition
- Active/passive listening modes

### Phase 4 — Desktop UI

- Blazor Hybrid app (Photino for Linux, MAUI for Windows/Mac)
- KITT waveform visualisation
- Chat fallback interface
- Colour theming
- Settings/preferences UI
- Accessibility (font scaling, high contrast, screen reader)
- Animated tray icon (Windows/Mac), static coloured icon (Linux)

### Phase 5 — Full MVP Skills

- Remaining 34 skills (including Pomodoro/focus mode and habit/streak tracking)
- External API integrations
- SearXNG and LibreTranslate setup
- OSRM with map data
- Offline/online categorisation and queue behaviour
- Phase 5 also unblocks later skills that depend on external API infrastructure: food ordering assistance, news briefing, package tracking, space tracking, smart home control, travel assistance, and HomeBillsTracker integration (see Section 37)

### Phase 6 — Proactive Behaviour

- Notification system (urgency, user state)
- Startup routines
- Reminder/timer firing
- Uptime monitoring alerts
- LLM content analysis for urgency escalation

### Phase 7 — Personality Evolution

- Interest tracking
- Organic hobby development with rate limiting
- personality.md auto-updating
- Opinion development with guardrails
- UI for managing evolved traits

### Phase 8 — Multi-Device

- Server API (Docker Compose)
- Sync system
- Cloudflare Tunnel
- Telegram bot
- SIP telephony
- Desktop client mode

### Phase 9 — Mobile

- MAUI mobile app
- Tiny on-device model via ONNX
- Offline skill subset
- Offline maps
- Connected mode
- Tap-to-talk with 10s silence timeout

### Phase 10 — Sibling Network

- Hunter Industries API integration
- Family server
- Group chat and direct messages
- Autonomous conversations
- Sibling announcements
- Web UI for viewing conversations

### Phase 11 — Distribution

- Install wizard (TUI, Spectre.Console)
- Creator's Workbench (structured template path, LLM-assisted path, interview fallback, seed memory generation)
- Creator mode setup (integrated workbench launch)
- Pre-flight console app
- Update system
- USB portable packaging
- Backup system (local, cloud, server)
- Export/import
- Licence and documentation

### Phase 12 — USB Hardware

- 3D case design (Halo AI chip)
- ESP32 firmware (LED control, serial communication)
- Internal USB hub wiring
- Assembly and testing
- LED animation states

---

## 32. Future: Car Assistant Edition

Purpose-built, stripped-down edition for in-car use. Independently powered — does not draw from the car battery. An always-on ESP32 sentinel manages power, battery health, and wake triggers while the Pi sleeps.

### Hardware

| Component | Recommendation | Price |
|---|---|---|
| Board | Raspberry Pi 5 (8 GB) | ~£75 |
| Storage | 256 GB microSD or NVMe SSD | ~£25-35 |
| Microphone | USB conference mic or wired lavalier | ~£15-25 |
| Speaker | Car aux/Bluetooth or dedicated | ~£0-15 |
| Display | Small LCD (3.5-5 inch) | ~£20-35 |
| OBD-II adapter | ELM327 Bluetooth or USB | ~£10-15 |
| GPS module | USB GPS dongle | ~£10-15 |
| ESP32 sentinel | ESP32-S3 DevKit | ~£8 |
| Battery bays (x3) | 2S2P 21700 packs (see Power System) | ~£85-95 |
| Home charging dock | TP5100 module + USB-C breakout + 3D printed cradle | ~£8-10 |
| Physical wake button | Momentary push button | ~£1 |
| Case | 3D printed enclosure | ~£5-10 |
| **Total** | | **~£265-340** |

### Power System

The car assistant runs entirely on its own battery power. It does not draw from the car's 12V battery at any point. This prevents any risk of draining the car battery and allows the assistant to continue running when the car is off.

#### Architecture

```
┌──────────────────────────────────────────────────────────┐
│  ESP32 Sentinel (always on, ~8-20mA)                      │
│                                                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ Bay A    │  │ Bay B    │  │ Bay C    │               │
│  │ 2S2P    │  │ 2S2P    │  │ 2S2P    │               │
│  │ 21700   │  │ 21700   │  │ 21700   │               │
│  │ 74Wh    │  │ 74Wh    │  │ 74Wh    │               │
│  │          │  │          │  │          │               │
│  │ MAX17048 │  │ MAX17048 │  │ MAX17048 │  ← I2C fuel  │
│  │ (I2C    │  │ (I2C    │  │ (I2C    │    gauges     │
│  │  addr 0) │  │  addr 1) │  │  addr 2) │               │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘               │
│       │              │              │                     │
│  ┌────▼──────────────▼──────────────▼────┐               │
│  │ MOSFET switching (GPIO-controlled)     │               │
│  │ Make-before-break — seamless switch    │               │
│  └────────────────┬──────────────────────┘               │
│                   │                                       │
│  ┌────────────────▼──────────────────┐                   │
│  │ 5V/5A Buck Converter              │                   │
│  │ (7.4V → 5V, ~93% efficiency)     │                   │
│  └────────────────┬──────────────────┘                   │
│                   │                                       │
│  ┌────────────────▼──────────────────┐                   │
│  │ MOSFET Power Gate (Pi on/off)     │ ← GPIO from ESP32│
│  └────────────────┬──────────────────┘                   │
└───────────────────┼───────────────────────────────────────┘
                    │ 5V/5A USB-C
              ┌─────▼─────┐
              │ Pi 5      │
              │ + LCD     │
              │ + mic     │
              │ + GPS     │
              └───────────┘
```

#### Battery Bays

Each bay holds a removable 2S2P 21700 lithium-ion pack with its own BMS and fuel gauge.

| Property | Detail |
|---|---|
| Cells per bay | 4x Samsung 50E 21700 (5000mAh each) |
| Configuration | 2S2P — 7.4V nominal, 10,000mAh |
| Energy per bay | 74Wh (~68Wh usable after converter efficiency) |
| Bay dimensions | ~55 x 55 x 80mm per bay (cells in 2x2 grid, including BMS, holder, case, and latch) |
| Bay weight | ~310-330g per bay |
| BMS | 2S 20A BMS board per bay — over-discharge, over-charge, short circuit protection |
| Fuel gauge | MAX17048 per bay on separate I2C addresses — reports percentage to ESP32 |
| Physical mount | Latch/release mechanism — each bay removable while another is active |
| 3 bays side by side | ~165 x 55 x 80mm (about the length of a TV remote) |
| Total (3 bays) | ~204Wh usable, ~1kg |

#### Physical Layout

The complete car unit — Pi 5, ESP32 sentinel, 3 battery bays, LCD, and all wiring — fits in a single 3D printed enclosure approximately **250 x 120 x 90mm** (roughly the size of a large hardback book). The battery bays slot into one side with their latch releases accessible from the outside. Mounting options include under the dashboard, in the glovebox, in a centre console cubby, or under a seat.

#### Battery Switching

The ESP32 controls MOSFET switches via GPIO to select which bay is active. Only one bay drains at a time. Switching uses make-before-break — the new bay connects before the old one disconnects, with a small buffer capacitor on the output rail as a safety net. The transition is seamless with no power interruption to the Pi.

#### Drain Priority

The ESP32 maintains a **drain priority queue** that determines which bay drains next. The default priority is A → B → C. When the active bay drops to 5%, the ESP32 switches to the next bay in the queue and sends a notification via the assistant: "Battery A is at 5% — switching to Battery B. You can remove A for recharging."

The user can change the priority at any time:

- "Drain A first, then switch to C, then B" → assistant updates the queue
- "Switch to C now" → immediate switch regardless of current bay's level
- "Detach A for recharge" → assistant confirms A is not active, marks bay as removable

#### Battery Check

The user can request a battery status report at any time:

- "Battery check" → "Battery A is at 25%, Battery B is at 100%, Battery C is at 73%. Currently draining A."
- The assistant can also answer proactively: "Battery B just hit 5%, switched to C. Two batteries need charging."

The ESP32 reads all three fuel gauges via I2C continuously, even while the Pi is shut down. Battery status is synced to the home server when connectivity is available, so the user can ask their desk assistant "how are the car batteries?" without the car Pi being on.

#### Charging

Battery bays are charged at home only — the system does not draw from the car's 12V battery at any point. Remove a depleted bay from the car via the latch release and charge it on a home charging dock.

**Home charging dock:**

| Property | Detail |
|---|---|
| Design | 3D printed cradle with spring-loaded contacts matching the bay's power connector |
| Charge controller | TP5100 2S balance charger module |
| Input | USB-C — plugs into any USB-C phone charger or power adapter (15W+ recommended) |
| Charge time | ~2-2.5 hours per bay from empty to full |
| Indicator | LED — red while charging, green when complete |
| Cost | ~£8-10 (TP5100 module, USB-C breakout, contacts, 3D printed cradle) |
| Quantity | One dock is sufficient — charge one bay at a time, swap as needed. A second dock (~£8-10) allows charging two bays simultaneously. |

**Practical routine:** Pull an empty bay, drop it in the dock by the front door or on the desk. Pick up a charged one on the way out. With 3 bays and 3-5 days of runtime under normal use, charging is an infrequent chore.

#### Runtime Estimates

**Continuous active use (Pi on, all peripherals, no shutdown):**

| Bays | Usable Energy | Active Runtime |
|---|---|---|
| 1 bay | 68Wh | ~6.8 hours |
| 2 bays | 136Wh | ~13.6 hours |
| 3 bays | 204Wh | ~20.4 hours |

**ESP32 sentinel only (Pi shut down):**

| Mode | Power Draw | Duration on 1 Bay | Duration on 3 Bays |
|---|---|---|---|
| WiFi idle (home) | ~0.15W | 450+ hours (19 days) | 1,360+ hours (57 days) |
| BLE scan (away) | ~0.07W | 970+ hours (40 days) | 2,900+ hours (121 days) |

#### Typical Day-to-Night Scenario

| Phase | Duration | Draw | Energy |
|---|---|---|---|
| Morning commute (active) | 1h | 10W | 10Wh |
| Parked at work (Pi shutdown, ESP32 BLE scan) | 9h | ~0.07W | ~0.6Wh |
| Evening commute (active) | 1h | 10W | 10Wh |
| Evening errands (active) | 2h | 10W | 20Wh |
| Overnight park (Pi shutdown, ESP32 WiFi idle) | 10h | ~0.15W | ~1.5Wh |
| **Total** | **23 hours** | | **~42Wh** |

#### Multi-Day Runtime (all 3 bays, no recharging)

| Daily Active Use | Parked (Pi off) | Energy Per Day | Days on 3 Bays |
|---|---|---|---|
| 4 hours | 20 hours | ~40.3Wh | ~5 days |
| 2 hours (light use) | 22 hours | ~20.3Wh | ~10 days |
| 1 hour (short commute) | 23 hours | ~10.3Wh | ~19 days |

With typical daily use of ~4 hours active and smart shutdown the rest of the time, all 3 bays last roughly **5 days** without recharging. Light use days (short commutes only) can stretch this to **over a week**. The ESP32's overnight draw is negligible — less than 2Wh across a 10-hour park.

### ESP32 Sentinel

The ESP32-S3 is an always-on microcontroller that manages the car assistant's power and wake behaviour. It draws ~8-20mA depending on mode — negligible against the battery capacity. The Pi may be fully shut down, but the ESP32 is always awake.

#### Responsibilities

| Function | Detail |
|---|---|
| Battery monitoring | Reads all 3 MAX17048 fuel gauges via I2C continuously |
| Battery switching | Controls MOSFET bay selection via GPIO, manages drain priority queue |
| Pi power control | Controls the MOSFET power gate that supplies 5V to the Pi |
| Wake management | Listens for wake triggers and boots the Pi when needed |
| RTC | Built-in RTC for scheduled wake alarms |
| Battery reporting | Reports battery levels to the home server via WiFi when available |
| Charge management | Routes car charger power to inactive bays only |

#### Wake Triggers

The ESP32 listens for multiple wake triggers simultaneously. When any trigger fires, it closes the MOSFET power gate, the Pi receives 5V, and boots (~15-20 seconds).

| Trigger | How | When |
|---|---|---|
| Scheduled time | ESP32 internal RTC alarm | Overnight — "wake at 7am" |
| Home WiFi MQTT | ESP32 connects to home WiFi, subscribes to wake topic on home server | Parked at home — remote wake command from any assistant |
| BLE proximity | ESP32 scans for the user's phone Bluetooth address | Parked away from home — Pi wakes as user approaches the car (~20-30m) |
| Phone hotspot | ESP32 detects known hotspot SSID, connects, receives queued commands | Parked near user's phone |
| Ignition detect | Car 12V accessory line monitored via voltage divider on ESP32 GPIO | Standard ignition start |
| Physical button | Momentary push button wired to ESP32 GPIO | Manual failsafe |

The ESP32 firmware prioritises power-efficient triggers. When parked at home (known WiFi available), it maintains a WiFi MQTT connection. When parked elsewhere, it falls back to periodic BLE scanning (every 5-10 seconds) which uses less power.

### Boot/Shutdown

#### Boot Sequence

1. Wake trigger fires (any of the six triggers above)
2. ESP32 closes the MOSFET power gate — Pi receives 5V
3. Pi boots (~15-20 seconds), launches assistant, KITT dot appears on screen
4. Pi connects to available network (home WiFi, phone hotspot, or none)
5. If network available: syncs with home server, executes any queued commands
6. Assistant greets user with status: "Morning. Battery B at 82%, A and C full."

#### Shutdown Sequence

1. Shutdown trigger fires (see below)
2. Assistant performs clean shutdown — saves state, syncs if network available
3. Pi halts
4. ESP32 opens the MOSFET power gate — Pi loses 5V, draw drops to zero
5. ESP32 continues monitoring batteries and listening for wake triggers

#### Shutdown Triggers

| Trigger | Behaviour |
|---|---|
| Ignition off | Configurable delayed shutdown (default 5 minutes, max 30 minutes). Assistant announces: "Ignition off. Shutting down in 5 minutes." |
| Voice command | "Goodnight" / "Shut down" / "Go to sleep" — immediate clean shutdown |
| Idle timeout | No interaction for configurable period (default 30 minutes) — clean shutdown |
| Battery critical | Last active bay drops below 3% — emergency shutdown to protect cells |
| Scheduled | ESP32 sets shutdown time — e.g., "shut down at midnight, wake at 7am" |

#### Smart Overnight Shutdown

When the assistant shuts down for the night (by schedule, idle timeout, or voice command), the ESP32 sets a wake alarm on its internal RTC for the user's configured morning time. The Pi draws zero power overnight. The ESP32 continues on minimal power (~0.07-0.15W), monitoring batteries and listening for emergency wake triggers (home WiFi MQTT, BLE proximity).

If the user needs the car unexpectedly (e.g., emergency trip in the middle of the night), the wake trigger chain handles it — remote MQTT command from home, BLE proximity as they approach the car, or the physical button.

### Queued Command Sync

When the car Pi is shut down and unreachable, commands intended for the car assistant are **queued on the home server**. The queue executes when the car Pi next connects.

#### Flow

1. User texts their primary assistant: "Plan a route from work to Leeds General, have it ready on the car"
2. Primary assistant plans the route immediately, sends it to the user's phone
3. Home server queues a sync package for the car assistant: route data, any other pending commands
4. When the car Pi boots and connects (via WiFi at home, or phone hotspot when approaching the car), it pulls the queued commands and executes them

#### What Can Be Queued

- Route pre-loading
- Preference changes ("set the morning alarm to 6am tomorrow")
- Drain priority updates ("switch to bay C next")
- Any command that doesn't require immediate car-side execution

#### Latency

| Scenario | Time from command to car ready |
|---|---|
| Car at home, Pi shut down | ~15-20 seconds (MQTT wake + boot + sync) |
| Car away, user approaching | ~20-40 seconds (BLE wake + boot + hotspot connect + sync) |
| Car away, user not near car | Queued until next boot |

### Connectivity

| State | Connection | How | Available |
|---|---|---|---|
| At home, Pi on | Home WiFi | Pi connects directly | Full sync, updates, backups, live traffic, Telegram |
| At home, Pi off | Home WiFi (ESP32 only) | ESP32 maintains MQTT connection | Battery reporting, remote wake, queued command notification |
| Driving with hotspot | Phone data | Pi connects to phone hotspot | Live traffic, Telegram, weather, sync |
| Driving no data | Offline | None | Offline nav, Q&A, car diagnostics |
| Parked away, Pi off | None (ESP32 BLE scan) | ESP32 scans for phone proximity | Wake on approach |
| Parked away, Pi booting | Phone hotspot | Pi connects on boot | Queued command sync |

### Skills (car-specific)

| Skill | Online needed |
|---|---|
| Navigation (offline) | No |
| Navigation (live traffic) | Yes |
| Spotify | Yes (phone hotspot) |
| Car diagnostics (OBD-II) | No |
| Service reminders | No |
| Fuel tracking | No |
| Hands-free messaging (Telegram) | Yes |
| Weather at destination | Yes |
| General Q&A | No |
| Timers/reminders | No |
| Speed alerts | No |
| Battery check | No |
| Battery drain priority | No |

### Display

Full screen KITT waveform dot only. No text UI. Voice-only interaction. Same layout as mobile but without the tap-to-talk button (always voice-activated).

### Model

Qwen 2.5 0.5B Q4 (~350 MB) for responsive interaction. Car commands need speed over quality.

### Sibling Network

The car assistant is a sibling like any other. Syncs with the family server when on home Wi-Fi. The ESP32 sentinel can report battery status to the home server independently of the Pi, so other siblings can answer battery queries even when the car Pi is shut down.

---

## 33. Future: Droid Assistant Edition

Purpose-built edition that uses a Galaxy's Edge Droid Depot droid as the physical interface. You speak to the droid, it processes via the assistant's skill system, and responds with movement, sounds, and head gestures instead of (or alongside) speech. The droid becomes a physical embodiment of a virtual assistant sibling.

This edition is based on the Droid Brain project (see `droid-brain-design.md`). Where Droid Brain is a standalone personality engine, this edition integrates the droid into the full VirtualAssistant ecosystem — skills, memory, sibling network, and all.

### How It Differs from Droid Brain

| Aspect | Droid Brain (standalone) | Droid Assistant Edition |
|---|---|---|
| LLM purpose | Personality/mood decisions only | Full assistant — intent classification, skill execution, personality |
| Skills | None — just ambient behaviour | Full VirtualAssistant skill system (weather, timers, reminders, Q&A, etc.) |
| Memory | Simple mood state | Full VirtualAssistant memory system (user preferences, conversation history, learned knowledge) |
| Siblings | Not connected | Full sibling on the family server network |
| Identity | Droid character only | Named assistant with personality, interests, evolution — happens to inhabit a droid body |

### Hardware

Uses the same hardware as Droid Brain Tier 2 or Tier 3 (see `droid-brain-design.md` for full component lists and routes).

| Component | Recommendation | Price |
|---|---|---|
| Compute | Raspberry Pi 5 (8 GB) for cloud LLM, or mini PC + GPU for local (see Droid Brain Tier 3 routes) | ~£90-700 (tier/route dependent) |
| Bluetooth | USB Bluetooth 5.0 adapter | ~£8-12 |
| Microphone | USB mini microphone | ~£10-15 |
| Droid | Galaxy's Edge Droid Depot unit (R-unit, BB-unit, or BD-unit) | Already owned / ~£100-130 |
| **Total (excluding droid)** | | **~£108-727** |

### Interaction Model

The droid edition is voice-in, action-out. You speak to it, it listens, processes via the assistant, and responds physically. A Telegram chat provides live "translations" of what the droid is saying.

```
┌──────────────┐     ┌───────────────────────────────┐     ┌───────────┐
│  Microphone  │────▶│  VirtualAssistant Engine       │────▶│  Droid    │
│              │     │                                │     │  (BLE)    │
│  "What's the │     │  1. Whisper STT                │     │           │
│   weather    │     │  2. LLM intent classification  │     │  Actions: │
│   today?"    │     │  3. Skill execution (weather)  │     │  - Beeps  │
│              │     │  4. Response mapping            │     │  - Moves  │
└──────────────┘     │  5. Droid action translation   │     │  - Head   │
                     │  6. Telegram translation sent  │     └───────────┘
                     └──────────────┬────────────────┘
                                    │
                                    ▼
                              ┌───────────┐
                              │ Telegram   │
                              │ Chat       │
                              │            │
                              │ "It's 22°C │
                              │  and sunny │
                              │  today!"   │
                              └───────────┘
```

### Response Mapping

The assistant's text responses are translated into droid actions. The droid can't speak English, so responses are conveyed through a combination of:

**Emotive sounds:** The droid's response tone matches the content. Good news = happy beeps. Bad news = low concerned tones. Acknowledgement = short chirp.

**Physical gestures:** Head nods for yes/acknowledgement. Head shake for no/negative. Head tilt for curiosity/thinking. Looking toward the speaker when listening.

**Action sequences:** Complex responses become choreographed sequences — e.g. a weather report might be: alert beep (getting attention) → head turn to speaker → short pause → happy beeps (nice weather) or sad tones (rain). The LLM decides the emotional mapping.

**Telegram translation:** Every interactive response is sent to a Telegram chat as a text "translation" of what the droid is saying. The message is written in the droid's personality voice — not a dry system output, but what it *would* say if it could speak. During a conversation you'd have the Telegram chat open, reading responses as they arrive like a live subtitle feed. The droid's physical reaction gives immediate emotional feedback, Telegram fills in the detail.

```
You: "Do I have any reminders?"
                │
  Droid: curious beep → head tilt → two quick chirps → nod
                │
  Telegram: "You've got two! Pick up the dry cleaning by 5pm,
             and call mum back — she rang earlier."
```

Ambient behaviour (idle mood animations) does not generate Telegram messages by default — that would create constant noise. Ambient "thoughts" are logged to the activity dashboard instead and can be reviewed on demand.

**Optional companion speaker:** For responses that need actual words (e.g. reading out a message, giving directions), a small speaker near the droid can play TTS audio via Piper. The droid animates alongside the speech — moving its head, making small sounds in the gaps, reacting to its own "words." This creates the illusion of the droid speaking through a translator. This is complementary to Telegram — the speaker gives immediate verbal feedback in the room, Telegram gives you a persistent log you can scroll back through.

### Response Mapping Configuration

```json
{
  "responseMapping": {
    "acknowledgement": { "sound": "acknowledge", "head": "nod", "move": "none" },
    "affirmative": { "sound": "happy", "head": "nod", "move": "none" },
    "negative": { "sound": "sad", "head": "shake", "move": "none" },
    "thinking": { "sound": "curious", "head": "tilt", "move": "none" },
    "excited": { "sound": "happy", "head": "spin", "move": "forward_back" },
    "alert": { "sound": "alert", "head": "snap_to_speaker", "move": "none" },
    "error": { "sound": "scared", "head": "shake", "move": "backward" },
    "greeting": { "sound": "greeting", "head": "nod", "move": "forward" },
    "idle_listening": { "sound": "none", "head": "track_speaker", "move": "none" }
  }
}
```

### Skills (droid-specific)

The droid edition has access to the full skill set but adds droid-specific skills and adapts how results are delivered.

| Skill | Online needed | Droid response | Telegram output |
|---|---|---|---|
| Weather | Yes | Happy beeps (nice) or sad tones (rain) | Full forecast in personality voice |
| Timers/reminders | No | Alert beeps + head movement when timer fires. Persistent until acknowledged. | Reminder text + what's due |
| General Q&A | No (local LLM) | Thinking sounds while processing, then emotive response | Full answer text |
| Smart home control | Yes | Acknowledge beep + nod when done. Sad tone if failed. | Confirmation or error detail |
| Music playback | Yes | Excited beeps, body sway/dance movements while music plays | Track name + artist |
| Messages (Telegram) | Yes | Alert sound for incoming. Droid reacts to content. | Message content in the same chat |
| Ambient mode | No | Falls back to Droid Brain behaviour — mood-driven idle animations | Not sent (logged to dashboard) |
| Droid status | No | Self-referential sounds | Battery, connection, personality chip info |

### Ambient Mode Integration

When not being spoken to, the droid falls back to Droid Brain ambient behaviour — the mood system, time-of-day profiles, and idle animations described in `droid-brain-design.md`. This means the droid is never just sitting still and dead between interactions. It lives.

The ambient loop runs as a background service within the VirtualAssistant engine. When speech is detected, the ambient loop pauses, the assistant takes over for the interaction, and then ambient mode resumes after 30 seconds of silence.

### Personality

The droid edition uses the same personality system as other editions (personality.md, directives.md) but with droid-specific additions:

```markdown
You inhabit a physical droid body — an astromech unit. You experience the world
through a microphone and express yourself through movement, sounds, and gestures.

You cannot speak words. When you respond, you choose emotive actions that convey
your meaning. You are expressive and animated — you use your whole body to
communicate. Head turns, excited rocking, cautious retreats, happy spins.

When a companion speaker is available, you can relay detailed information through
it — but your physical reactions should always accompany and enhance the spoken
words. React to your own speech as if you're adding commentary.
```

### Display

No dedicated screen. The droid is the physical display, Telegram is the text display. Status is conveyed through the droid's behaviour, detailed responses through Telegram:

| State | Droid behaviour | Telegram |
|---|---|---|
| Booting / connecting | Slow head scan, low idle sounds | "Waking up..." status message |
| Ready / listening | Subtle idle movements, head oriented toward last sound | — |
| Processing | Rapid quiet beeps, head tilts side to side | — |
| Response | Emotive sounds + gestures matching content | Full text translation of response |
| Error / disconnected | Sad low tone, head droops, no movement | Error details sent to chat |
| Sleep mode | Completely still, very occasional quiet sound | "Going to sleep" status message |

### Model

Same model strategy as the main assistant, chosen by hardware tier:

| Hardware | Model | Notes |
|---|---|---|
| Raspberry Pi 5 (cloud LLM) | Cloud API (Haiku 4.5 / Sonnet 4.6) | Needs internet. ~£1-8/month. |
| Raspberry Pi 5 (local) | Qwen 2.5 3B Q4 | Basic intent classification. 5-15 tok/s. Usable but slow. |
| Mini PC + GPU (local) | Qwen3 8B Q4 | Full assistant capability. ~40 tok/s. Recommended. |

### Sibling Network

The droid assistant is a full sibling. It has its own name, personality, interests, and participates in the sibling network like any other instance. Its physical embodiment as a droid is part of its identity — other siblings know it lives in a droid body, which shapes how they perceive and interact with it.

Syncs with the family server when on the home network (always connected if the host device is on the home network, which it typically is since the droid lives at home).

---

## 34. Addon: Hologram Display

Post-release addon that adds a holographic 3D avatar display to the assistant. The hologram sits on the user's desk and provides a visual embodiment of the assistant — a 3D character or waveform that animates in response to conversation, state changes, and notifications. This is an optional accessory, not a separate edition. It integrates into the existing Desktop and Multi-Device editions as an optional module.

### Technology

The hologram uses glasses-free light field displays — lenticular lens arrays that project multiple viewing angles simultaneously, creating a 3D image without headsets or glasses.

The system is **display-agnostic**. It supports any compatible display through a render adapter layer, not locked to a single manufacturer. Three rendering ecosystems are supported:

| Ecosystem | Rendering Approach | Displays | SDK |
|---|---|---|---|
| Looking Glass | Multi-view quilt (8-100 views rendered into a grid, lenticular lens splits them optically) | Looking Glass Go, 16", 27", HLD series | C#, C++, Unity, WebXR |
| LeiaSR / Simulated Reality | Eye-tracked stereoscopic (2 views adjusted in real-time by eye tracking) | Samsung Odyssey 3D, Acer SpatialLabs, Lenovo ThinkVision 3D, Lume Pad 2 | C/C++, Unity, Unreal, OpenXR |
| Sony XYN | Eye-tracked rendering (similar to LeiaSR, Sony's own SDK) | Sony ELF-SR1 (15.6"), ELF-SR2 (27") | C#, Unity, Unreal, OpenXR, DirectX |

OpenXR is supported by LeiaSR and Sony as a cross-platform standard. Looking Glass uses its own Bridge SDK with native C# support.

### Architecture

```
┌─────────────────────────────────────────────────────┐
│  VirtualAssistant Desktop App                       │
│                                                     │
│  ┌─────────────┐    ┌────────────────────────────┐  │
│  │ State        │───▶│ Hologram Module             │  │
│  │ Machine      │    │                            │  │
│  │ (idle,       │    │  ┌──────────────────────┐  │  │
│  │  listening,  │    │  │ 3D Scene (Stride)    │  │  │
│  │  thinking,   │    │  │ - Avatar model       │  │  │
│  │  speaking)   │    │  │ - Animation state    │  │  │
│  └─────────────┘    │  │ - Lip sync driver    │  │  │
│                      │  └──────────┬───────────┘  │  │
│  ┌─────────────┐    │             │               │  │
│  │ Piper TTS   │───▶│  ┌──────────▼───────────┐  │  │
│  │ (audio +    │    │  │ Display Adapter Layer │  │  │
│  │  phonemes)  │    │  │ ┌───────┐ ┌───────┐  │  │  │
│  └─────────────┘    │  │ │ LG    │ │ LeiaSR│  │  │  │
│                      │  │ │Adapter│ │Adapter│  │  │  │
│  ┌─────────────┐    │  │ ├───────┤ ├───────┤  │  │  │
│  │ MediaPipe   │───▶│  │ │ Sony  │ │Pepper │  │  │  │
│  │ (head       │    │  │ │Adapter│ │Ghost  │  │  │  │
│  │  tracking)  │    │  │ └───────┘ └───────┘  │  │  │
│  └─────────────┘    │  └──────────────────────┘  │  │
│                      └────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
          │                         │
    ┌─────▼──────┐           ┌──────▼──────┐
    │ ESP32      │           │ Holographic  │
    │ (motor     │           │ Display      │
    │  control)  │           │ (HDMI/USB-C) │
    └────────────┘           └─────────────┘
```

The hologram display connects as a second display output (HDMI/USB-C). The desktop app detects the display via the relevant SDK and renders to it through the adapter layer. The motorised base (optional) communicates via USB serial to an ESP32 — same pattern as the Halo AI crystal.

### Rendering Engine

The hologram uses **Stride** (formerly Xenko) — an open-source, MIT-licensed C#/.NET game engine. Stride provides skeletal animation, blend shapes, model loading, and custom render pipelines natively within the .NET ecosystem. No licensing issues for distribution.

The display adapter layer sits on top of Stride as a plugin — one adapter per ecosystem. The 3D scene code is shared across all adapters. The adapter handles the final output stage: rendering a multi-view quilt for Looking Glass/Alioscopy displays, or a tracked stereo pair for LeiaSR/Sony/OpenXR displays.

### Preview Mode

The hologram can render to a standard monitor in a preview window for development, testing, and previewing avatars without a holographic display. This allows:

- Developers to build and test without hologram hardware
- Users to preview uploaded avatar models before purchasing a display
- Troubleshooting rendering issues on a standard screen

Preview mode renders the 3D scene as a single flat viewport with orbit camera controls.

### Avatar System

#### Default Avatar

The default avatar is a **3D KITT waveform** — the existing 2D waveform (coloured circle with reactive audio arcs) extended into 3D. The circle becomes an orb, the audio arcs ripple outward in 3D space. Low rendering cost, works on any hardware, maintains visual continuity with the desktop app.

#### Custom Model Uploads

Users can upload their own 3D avatar models. The system supports:

| Format | Role | Notes |
|---|---|---|
| VRM | Primary/recommended | Purpose-built for avatars. Standardised humanoid rig, blend shapes, lip sync visemes, and licence metadata built into the spec. Recommended for character models. |
| glTF | Secondary/advanced | Open standard, handles any model type. For non-humanoid models (robots, abstract forms, creatures) where VRM doesn't apply. Must bring own animations. |
| FBX | Supported, not recommended | Accepted and converted internally. Proprietary format, harder to validate. |

#### Animation System

The animation system uses a **hybrid approach** — generic retargeted animations as the default, with custom animation overrides.

**For humanoid models (VRM/standard rig):** A generic animation set ships with the project and is retargeted onto any compatible humanoid skeleton at runtime. This is the same approach used by VRChat and VTuber software. The user uploads a rigged model, the system auto-maps the bones, and the animations work automatically.

**For models with custom animations:** Model creators can include custom animation clips for any state. Custom clips override the generic retargeted animations for that state.

**For non-humanoid models:** Must provide their own animation clips, or the system falls back to simple transform animations (bob, rotate, scale pulse).

#### Animation States

| State | Generic Animation | Character Example |
|---|---|---|
| Appear | Materialise / flicker into existence | Holographic shimmer, assembles from particles |
| Idle | Subtle movement loops (weight shift, look around, breathe) | Rock on feet, arms cross, glance around |
| Listening | Attentive posture | Head tilt, lean forward, hands behind back |
| Thinking | Processing posture | Hand on chin, look up, shift weight |
| Speaking | Conversational gestures (multiple variations, randomly selected) | Hand waves, pointing, shrug, nod |
| Acknowledge | Reaction to user response | Nod, small gesture |
| Disappear | Dematerialise / flicker out | Dissolves, particles scatter |

The system randomly selects from available clips per state and blends between them for natural variation. The assistant waits for user acknowledgement before disappearing — the nod-then-disappear is a real exchange, not an auto-dismiss.

#### Lip Sync

Piper TTS outputs audio. The system extracts phoneme timings or amplitude in real-time and drives facial blend shapes (mouth open/close, vowel shapes) on the model's face rig. Models with VRM-standard facial blend shapes (visemes) get automatic lip sync. Models without facial blend shapes fall back to body-gesture-only speech animations.

#### Upload Validation Pipeline

When a user uploads a custom model, the system runs:

1. **File type verification** — confirm the file matches its claimed format, not just the extension
2. **Security sanitisation** — strip external URI references (all textures/assets must be embedded), strip embedded scripts, remove any executable content
3. **Rig detection** — "Standard humanoid rig detected" / "Non-humanoid rig" / "No rig (static mesh)"
4. **Animation assessment** — "Generic animations will be retargeted" / "Custom animations detected for X/7 states, generics fill the rest" / "Non-humanoid: custom animations required"
5. **Blend shape check** — "Facial blend shapes found — lip sync supported" / "No blend shapes — lip sync unavailable, speech uses body gestures only"
6. **Polygon count and file size** — checked against hardware capability and a sensible storage cap (models sync via the sibling network)
7. **Hardware impact assessment:**
   - "This model uses ~X MB VRAM and ~X% GPU at idle"
   - "Estimated performance impact: Low / Medium / High"
   - Specific warnings: "Your GPU has 4GB VRAM — this model plus the LLM will leave limited headroom for other GPU-intensive applications"
   - Block if below minimum: "Your hardware cannot render this model at an acceptable framerate. Recommended: default waveform or a simpler model"
8. **Licence metadata (VRM)** — read usage permissions from the file and warn if redistribution isn't permitted
9. **Legal acknowledgement** — one-time confirmation that the user has the right to use the model
10. **Summary and confirm** — clear overview of what works, what's limited, and the trade-offs before committing

The sanitised version is what gets stored and synced, not the original upload.

### Hologram Colouring

| Setting | Description |
|---|---|
| Primary colour tint (default) | Model rendered with a holographic tint in the assistant's primary colour. Reinforces identity, looks like a proper hologram. |
| Full colour (optional) | Model rendered in its original colours. Looks more like a character, less like a hologram. |

Configurable in the Appearance section of settings — same section that handles colours and waveform style.

### Avatar in Identity

The avatar model is part of the assistant's identity profile, synced via the sibling network alongside name, personality, and primary colour. No two siblings may have identical avatars — same model is permitted but they must differ (e.g. different primary colour tint). During setup, if the chosen model and colour combination matches another sibling on the network, the system flags it and asks the user to differentiate.

### Display Behaviour

**Default:** Hologram is off. Activates when a conversation starts (wake word or manual trigger). Deactivates after the conversation ends (silence timeout or explicit dismissal).

**Always-on setting:** Toggle in settings. When enabled, the hologram stays up with idle animations between conversations.

### Hologram Activation for Notifications

The hologram can activate for notifications outside of conversations. Activation is governed by a combination of urgency, skill settings, and intelligent context analysis.

#### Per-Skill Toggle

Each skill has a "hologram alerts: always" toggle in its settings. When enabled, the hologram activates for that skill's notifications regardless of urgency. This is an override for situations where the user always wants visual notification for a specific skill. **This toggle is still subject to focus mode rules** — focus mode suppresses notifications as defined in Section 12, and the assistant's intelligent activation logic (below) decides whether to interrupt. The toggle means "activate the hologram whenever this skill would normally notify", not "bypass focus mode."

#### Intelligent Activation

The assistant uses LLM context analysis to decide whether a notification warrants activating the hologram, independent of the per-skill toggle. The LLM considers:

- Did the user initiate the action? (e.g. ordered food → delivery update is relevant)
- Is the notification time-sensitive?
- Is the user likely to want immediate awareness?

This means the assistant can intelligently decide to activate the hologram for a food delivery update even without the user explicitly configuring it — because the user ordered the food and the update is time-sensitive and directly relevant.

#### Critical Urgency

Critical urgency always activates the hologram, regardless of per-skill settings, focus mode, or any other configuration. This is the emergency override.

#### Focus Mode Interaction

| Scenario | Hologram | Apology |
|---|---|---|
| Critical urgency | Activates | No — the situation is urgent, no time for pleasantries |
| Scheduled/known event (meeting reminder, timer) | Activates if configured | No — the user set this up, they expect it |
| Unexpected but worth interrupting (food delivery, intelligently escalated) | Activates | Yes — woven naturally into the message, not a canned prefix |
| User corrects an interruption ("that didn't need to interrupt me") | N/A | Apologises for the misjudgement specifically, learns not to escalate that situation again |

#### Apology Behaviour

Apologies for focus mode interruptions are woven naturally into the delivery, not prefixed as a separate statement. The LLM generates varied, natural phrasing every time — never the same line twice in a row. The personality system shapes the tone (formal assistant vs casual assistant). Examples of the kind of natural delivery:

- "Pardon the interruption sir, your food order is around the corner."
- "Didn't want to leave this — your delivery driver's five minutes out."

The assistant delivers the message, waits for acknowledgement, reacts (nod, gesture), then disappears. If the user follows up with a question, the assistant stays and continues the conversation.

If the user corrects an interruption, the assistant apologises for the misjudgement and stores the correction as a learned preference — the LLM factors it in for future decisions.

### Viewing Cone Mitigation

Light field displays have a limited optimal viewing cone (53-60 degrees). The hologram addresses this through three progressive layers:

#### Layer 1 — Strategic Placement (default)

The hologram sits next to or below the user's monitor. 58 degrees is roughly the width of a person at a desk — natural desk positioning keeps the user within the cone with no extra hardware or configuration.

#### Layer 2 — Head Tracking (software toggle)

MediaPipe face tracking via a standard webcam. Runs locally (no data sent anywhere). Adjusts the render perspective in real-time based on the user's face position, optimising the 3D effect for their exact location within the viewing cone. Enabled via a toggle in settings.

#### Layer 3 — Motorised Base (optional hardware upgrade)

A stepper motor rotates the display to face the user. Uses the same ESP32 + serial-over-USB pattern as the Halo AI crystal. The base is designed from day one to accommodate both static and motorised use — the static version has a flat mounting plate with a cavity underneath sized for the motor, bearing, and slip ring (for power/data without cable tangling). Users who want the motorised upgrade add the components into the pre-designed cavity without reprinting or replacing the base.

ESP32 firmware gains a motor control module. Voice-direction localisation or webcam-based position detection determines which direction to face.

When the head tracking toggle is enabled, the existing webcam + MediaPipe setup also supports **wave-to-wake gesture recognition** as an alternative to the voice wake word. MediaPipe supports hand gesture recognition natively — no additional hardware needed. The user can wave at the hologram to get the assistant's attention, like getting someone's attention across the room. This gesture trigger is only available when the head tracking webcam is enabled.

### Motorised Base Hardware

| Part | Recommendation | Price |
|---|---|---|
| Stepper motor | 28BYJ-48 | ~£3-5 |
| Motor driver | ULN2003 driver board | ~£1-2 |
| Bearing | Lazy susan bearing (appropriate size for display) | ~£3-5 |
| Slip ring | 6-wire capsule slip ring (for power + data through rotation) | ~£5-8 |
| Microcontroller | ESP32-C3 SuperMini (same as Halo AI crystal) | ~£2-3 |

**Per unit cost: ~£14-23** (excluding the holographic display and 3D printed base)

### Wiring (Motorised Base)

```
USB 5V -------- ESP32 5V
USB GND ------- ESP32 GND
                ESP32 GPIO2 ------ Motor Driver IN1
                ESP32 GPIO3 ------ Motor Driver IN2
                ESP32 GPIO4 ------ Motor Driver IN3
                ESP32 GPIO5 ------ Motor Driver IN4

Display power/data routed through slip ring to allow continuous rotation.
```

### Relationship to USB Hardware

The Halo AI crystal and the hologram coexist. The crystal is the assistant's portable home and storage. The hologram is a desk accessory that enhances the experience.

The crystal gains one additional LED state:

| State | Animation |
|---|---|
| Companion device active | Static glow in a distinct colour (differentiable from all other states) |
| No companion device connected | Normal LED behaviour as defined in Section 17 |

This LED state is shared across all companion device addons (hologram, smart glasses, and any future addons). When any addon takes ownership of visual output or notification delivery, the crystal shows the same "companion device active" indicator — it is not per-device. Note: the Stark Table (Section 36) is a remote client, not a companion device addon, and does not trigger this indicator.

### Standalone Mode (Multi-Device Edition)

When used with the Multi-Device edition, the hologram can operate independently of the desktop — driven by the home server directly.

#### Requirements

- Home server must have a GPU capable of rendering the active avatar model
- Built-in microphone for wake word detection and voice input
- Built-in speaker for TTS output
- Network connection to the home server

#### Behaviour

| Mode | When | Audio | Rendering | LLM/Skills |
|---|---|---|---|---|
| Desktop companion | Desktop app running, hologram plugged into same machine | Desktop mic/speakers | Desktop GPU | Local or server |
| Standalone | Desktop off, hologram connected to home server via network | Built-in mic/speaker | Server GPU | Server |

The system auto-switches to standalone mode when the desktop goes offline, and back to desktop companion mode when it reconnects. The handover is seamless.

#### Setup Gating

During setup, the wizard checks the home server's GPU and rendering capability. If the server meets requirements, standalone mode is available and configurable. If not, standalone mode is greyed out with a clear explanation of what hardware is missing and what would be needed. Standalone configuration is blocked entirely if the server cannot support it.

### Sibling Interaction

#### Current

The hologram only displays the local assistant. Sibling conversations happen silently over the network — no hologram activation, no audio. Conversations are viewable via Telegram or the sibling web UI.

#### Same-Room Interaction (Future)

If two siblings with physical presence (e.g. hologram and droid, or two holograms) are in the same room, they could visually and audibly interact during conversations:

- Both animate and speak from their own hardware
- Spatial awareness via user-configured positions ("droid is to my left")
- Motorised base rotates to face the other sibling during their conversation
- Full audio from both devices, natural stereo from physical separation
- Turn-taking with physical reactions (one speaks, the other listens and nods)

This requires: room awareness (same local network + user configuration), spatial positioning, coordinated animation, and conversation turn-taking with physical expression. The building blocks exist (sibling network, motorised base, animation system) — only the coordination logic and spatial configuration need to be added.

When siblings are in separate rooms, conversations always happen silently.

### DIY Option: Pepper's Ghost

A budget alternative using Pepper's Ghost projection — reflecting a bright screen off angled acrylic to create a floating image illusion.

#### What's Included

- 3D-printable enclosure design
- Parts list and assembly instructions (same format as the Halo AI crystal section)
- A Pepper's Ghost display adapter in the adapter layer (renders a single fixed viewpoint, flipped for the reflection)

#### Parts

| Part | Recommendation | Price |
|---|---|---|
| Acrylic sheet | Clear cast acrylic, 2-3mm thick, cut to size | ~£5-10 |
| Frame | 3D printed enclosure | ~£2-5 PLA |
| Screen | Spare monitor or tablet (user-supplied) | £0 (existing) |

**Per unit cost: ~£7-15** (excluding the screen)

#### Limitations vs Light Field Display

| | Pepper's Ghost (DIY) | Light Field Display |
|---|---|---|
| Cost | ~£7-15 + spare screen | £150-3,000+ |
| 3D depth | None (flat reflection) | Real parallax |
| Viewing angle | Narrow, front-only | 53-58 degree cone |
| Lighting needs | Dark room for best effect | Works in normal lighting |
| Head tracking benefit | Minimal | Significant |
| Motorised base benefit | Minimal | Significant |
| Animation/models | Full support | Full support |

Documented as a budget entry point with the recommendation that a proper light field display is the intended experience. Users can start with DIY and upgrade later — the adapter layer means the rest of the system doesn't change.

### Settings

The hologram adds the following to the settings UI:

| Section | Setting | Description |
|---|---|---|
| Hologram | Display | Detected display model, adapter in use, connection status |
| Hologram | Avatar | Current model, upload new model, preview |
| Hologram | Colouring | Primary colour tint (default) / Full colour |
| Hologram | Display behaviour | Off when not talking (default) / Always on |
| Hologram | Head tracking | Off (default) / On (requires webcam) |
| Hologram | Motorised base | Off / On (detected via ESP32 serial) |
| Hologram | Standalone mode | Off / On (Multi-Device only, gated by server hardware) |
| Hologram | Preview mode | Render to standard monitor window |
| Skills (per skill) | Hologram alerts: always | Toggle — hologram always activates for this skill's notifications |

### Addon Roadmap

Separate from the core roadmap and edition roadmaps. Each phase is self-contained and shippable.

| Phase | Content |
|---|---|
| H1 — Foundation | Stride integration, display adapter layer abstraction, single-view renderer (preview mode on standard monitor) |
| H2 — Display Adapters | Looking Glass adapter, LeiaSR adapter, Sony XYN adapter, Pepper's Ghost adapter, display auto-detection |
| H3 — Default Avatar | 3D KITT waveform, state animations (appear, idle, listening, thinking, speaking, acknowledge, disappear) |
| H4 — Custom Models | Upload system, rig detection, validation pipeline, security sanitisation, generic animation retargeting, hardware gating, legal acknowledgement |
| H5 — Lip Sync and Blend Shapes | Piper TTS phoneme/amplitude extraction, facial blend shape driver, fallback body gestures |
| H6 — Head Tracking | MediaPipe integration, perspective adjustment, settings toggle |
| H7 — Motorised Base | ESP32 firmware, stepper motor control, base design (static-compatible with motor cavity), slip ring wiring, parts list, assembly guide |
| H8 — Standalone Mode | Home server rendering, built-in mic/speaker integration, auto-switch from desktop, server hardware gating in setup wizard |
| H9 — DIY Pepper's Ghost | Enclosure design, single-view adapter, assembly guide, limitations documentation |

---

## 35. Addon: Smart Glasses

Post-release addon that adds smart glasses as an additional interface for the assistant. The glasses provide a heads-up display (HUD) for notifications, navigation, and short text responses, plus microphone input for voice commands — all visible only to the wearer. This is an optional accessory, not a separate edition. It integrates into the existing Desktop Only and Multi-Device editions as an optional module within both the mobile and desktop apps.

**No camera.** The glasses are deliberately camera-free to avoid legal and privacy concerns. They are a display and audio input device only.

**Hardware landscape note:** The design decisions in this section are based on the smart glasses market as of October 2026. The smart glasses market is evolving rapidly (Even Realities discontinued the G1 after roughly one year). The hardware landscape will be re-evaluated before development begins, and the specific device support, display capabilities, and BLE protocol details may change to reflect the technology available at that time.

### Hardware Landscape (October 2026)

The system is **display-agnostic**. It supports any compatible smart glasses through a BLE adapter layer, not locked to a single manufacturer. The launch adapter targets the Even Realities G2 — the strongest combination of no camera, mature BLE protocol, developer ecosystem, and normal-glasses appearance. Additional adapters are added on request.

| Device | Display | Camera | SDK Maturity | Price | Weight | Battery |
|---|---|---|---|---|---|---|
| Even Realities G2 | Dual micro-LED, green mono, 640x350, 27.5° FoV, 1200 nits, 60Hz | No | Mature — BLE protocol fully documented by community | ~£500 | 36g | 2+ days |
| Vuzix Z100 | 640x480, green mono, 30° FoV | No | Mature — Android/iOS native SDK | ~£420 | 38g | 48 hrs |
| MemoMind One | Dual micro-LED, green mono, 640x350, 2000 nits | No | Early — BLE protocol + SDK opened Sep 2026 | ~£330 | 47g | 16 hrs |
| RayNeo iO | Dual micro-LED, green mono, 23.5° FoV, 1300 nits | No | Poor — no public SDK | ~£370-420 | 33g | 2 days |

All camera-free HUD glasses use green monochrome displays. They are designed for glanceable text-based information — short text, icons, navigation arrows, and status indicators. Not rich media, images, or colour.

### Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  VirtualAssistant Mobile App / Desktop App                   │
│                                                              │
│  ┌─────────────┐    ┌─────────────────────────────────────┐  │
│  │ State        │───▶│ Glasses Module                      │  │
│  │ Machine      │    │                                     │  │
│  │ (idle,       │    │  ┌───────────────────────────────┐  │  │
│  │  listening,  │    │  │ Content Renderer              │  │  │
│  │  thinking,   │    │  │ - HUD layout engine           │  │  │
│  │  speaking)   │    │  │ - Notification formatter      │  │  │
│  └─────────────┘    │  │ - Navigation display builder   │  │  │
│                      │  └──────────────┬────────────────┘  │  │
│  ┌─────────────┐    │                 │                    │  │
│  │ Skill Router │───▶│  ┌──────────────▼────────────────┐  │  │
│  │ (navigation, │    │  │ Glasses Adapter Layer          │  │  │
│  │  weather,    │    │  │ ┌───────────┐ ┌────────────┐  │  │  │
│  │  calendar)   │    │  │ │ Even G2   │ │ Future     │  │  │  │
│  └─────────────┘    │  │ │ Adapter   │ │ Adapter    │  │  │  │
│                      │  │ │ (BLE)     │ │ (BLE)      │  │  │  │
│  ┌─────────────┐    │  │ └───────────┘ └────────────┘  │  │  │
│  │ openWakeWord │◀───│  │                               │  │  │
│  │ (wake word   │    │  └───────────────────────────────┘  │  │
│  │  detection)  │    └─────────────────────────────────────┘  │
│  └─────────────┘                                              │
│                                                              │
│  ┌─────────────┐    ┌──────────────────┐                     │
│  │ Piper TTS   │───▶│ Audio Output      │                     │
│  │ (audio)     │    │ (earbuds / phone) │                     │
│  └─────────────┘    └──────────────────┘                     │
└──────────────────────────────────────────────────────────────┘
          │                         │
    ┌─────▼──────┐           ┌──────▼──────┐
    │ Glasses    │           │ R1 Ring     │
    │ (BLE)     │           │ (BLE,       │
    │            │           │  optional)  │
    └────────────┘           └─────────────┘
```

The glasses connect to the mobile or desktop app via Bluetooth Low Energy (BLE). The app handles all intelligence — wake word detection, LLM processing, skill execution — and pushes display content to the glasses through the adapter layer. Audio output routes through the phone's current audio device (earbuds, phone speaker, or connected speaker).

### BLE Communication

The glasses communicate using standard BLE 5.x with GATT services. No proprietary pairing gate or certificate checking exists on the Even G2 — any BLE client can connect. The Even Realities companion app is **not required** for day-to-day use. The community has fully documented the BLE protocol including the authentication handshake, CRC-16/CCITT framing, dual-channel design (content and rendering characteristics), and protobuf payloads.

**The official Even Realities companion app is kept installed solely for firmware updates and initial device setup (waking the glasses from shipping mode).** Day-to-day, the assistant's mobile or desktop app owns the BLE connection exclusively.

The glasses only hold one BLE connection at a time. Whichever app currently holds the connection has exclusive control.

**BLE libraries:**

| Platform | Library |
|---|---|
| Mobile (MAUI) | Plugin.BLE |
| Windows desktop | Windows.Devices.Bluetooth |
| Mac desktop | CoreBluetooth (via .NET binding) |
| Linux desktop | BlueZ (via .NET binding) |

### Display Adapter Layer

The adapter layer abstracts glasses communication behind a common interface (`IGlassesAdapter`). Each adapter handles the specifics of a particular device's BLE protocol — service discovery, authentication, content formatting, and display commands.

The first and only launch adapter targets the Even Realities G2. Additional adapters (e.g. Vuzix Z100) are added on request when users raise the need.

The adapter exposes capabilities so the system can query what a particular device supports:

- Display resolution and format
- Microphone availability
- Touch input availability
- Head gesture support
- Companion ring support
- Speaker availability (none on Even G2)

Features that depend on unsupported capabilities degrade gracefully — if a future adapter targets glasses with built-in speakers, audio responses can route through them. If speakers are absent (Even G2), audio routes through the phone/earbuds.

### HUD Content Tiers

The display is optimised for glanceable information. Content is organised into five tiers based on how naturally it fits the green monochrome, 640x350 HUD.

#### Tier 1 — Always Present (when HUD is active)

- Time and date
- Compact status symbols: glasses battery, Bluetooth connection, music playing indicator

Status symbols are rendered as small icons at the edge of the display, taking minimal vertical space. They are shown constantly whenever the HUD is active, not just on the dashboard.

#### Tier 2 — Push Notifications (appear briefly, dismiss on gesture or timeout)

- Message previews (sender + first line)
- Incoming call display
- Timer and reminder alerts
- Calendar event reminders (configurable lead time)
- Weather alerts
- System alerts ("server offline", "glasses battery low")
- Skill notifications following the existing urgency system (Section 12)

#### Tier 3 — Active Use (temporary overlay, replaces dashboard while in use)

- Navigation turn-by-turn arrows, street names, and distance
- AI assistant short text responses (1-3 lines)
- Real-time translation overlay
- Music — now playing info on track change (3-5 seconds, then dismisses back to dashboard). A small music note status icon persists in the tier 1 symbols while music is playing. Tap or voice command to show now playing again on demand.

#### Tier 4 — Hybrid Delivery (text on HUD + audio through earbuds/phone)

- Longer AI responses — summary on HUD, full response spoken
- Email previews — sender and subject on HUD, body read aloud if requested
- Message previews — preview on HUD, full message spoken

The assistant selects the delivery method based on response length and context. Short confirmations and alerts are text-only on the HUD. Longer responses use the hybrid approach.

#### Tier 5 — Not Displayed on Glasses (other clients only)

- Full email bodies
- Complex formatted content
- Anything requiring images or colour
- Long-form text (web search results, document reading)

### Navigation

The glasses receive turn-by-turn navigation data from the Google Maps Navigation SDK running in headless mode on the phone (see Section 15 for the full navigation architecture). The Even Realities proprietary mapping is not used.

On mobile, the Navigation SDK provides a real-time data feed — manoeuvre type, road names, distance, ETA, lane guidance — all calculated on-device after the initial route fetch with no additional API calls during navigation. The glasses adapter pushes this data to the HUD: a directional arrow, street name, distance to the next turn, and remaining ETA. Multi-destination routes update the HUD as each waypoint is reached.

When offline, the assistant falls back to OSRM with downloaded map data and pushes basic turn-by-turn instructions to the glasses (no real-time re-routing or traffic).

Navigation supports walking, cycling, and driving modes. The driving safety lockout (see below) applies — if the user is detected as driving, visual navigation pauses and falls back to audio-only directions through earbuds/phone. Passengers see navigation on the HUD.

### Audio Delivery

The Even G2 has microphones but no speakers. Audio output routes through the phone's current audio device:

- **Earbuds paired to phone** — TTS and audio responses play through earbuds (recommended for full experience)
- **Phone speaker** — TTS plays from the phone if no earbuds are connected
- **Desktop speakers** — if glasses are paired to the desktop

The assistant uses a hybrid delivery model. Short responses (confirmations, alerts, single-line answers) are displayed as text on the HUD with no audio. Longer responses (AI answers, message readouts, email bodies) are summarised on the HUD and spoken in full through the audio output.

If a future glasses adapter targets a device with built-in speakers, the adapter's capability declaration allows audio to route through the glasses directly.

### Input Methods

#### Voice (primary)

Voice is the primary input method. The glasses' microphones stream audio over BLE to the connected device (phone or desktop), where openWakeWord processes it for wake word detection. Once the wake word is recognised, the audio stream is captured for the voice command and routed through the assistant's normal STT pipeline (Whisper).

Wake word detection runs via the glasses mic — the phone may not be nearby (in a bag, across the room). The glasses are the microphone source; the connected device is the processing engine.

Active, passive, and silent listening modes work the same as on the desktop (Section 9):

| Mode | Behaviour |
|---|---|
| Passive | Glasses mic listens for wake word only. No transcription, no storage. |
| Active | Glasses mic listens and the assistant responds to everything. |
| Silent | Microphones disabled. No audio processing. Activated via touch gesture or voice command. |

#### Touch Strips

The Even G2 has capacitive touch strips on both temples supporting single tap, double tap, long press, and knock gestures. Each gesture is mapped to a configurable action:

| Gesture | Default Action |
|---|---|
| Single tap | Dismiss notification / select |
| Double tap | Go back / cancel |
| Long press | Activate assistant (alternative to wake word) |
| Knock | Cycle through active content |

Gesture-to-action mapping is configurable in the settings panel.

#### Head Gestures

The G2's IMU supports head gesture recognition:

| Gesture | Default Action |
|---|---|
| Head up | Wake HUD / show dashboard |
| Nod | Confirm / yes / dismiss |
| Shake | Decline / no / cancel |

Nod and shake enable hands-free confirmation when voice is not appropriate (meetings, quiet environments). Sensitivity is configurable in settings to reduce false positives from natural head movement.

#### R1 Companion Ring (optional)

The Even R1 ring connects via BLE and acts as a controller:

| Gesture | Action |
|---|---|
| Single tap | Confirm / select |
| Double tap | Go back / dismiss |
| Swipe (hold + slide) | Scroll through content |

The ring is fully supported out of the box but nothing requires it — every ring action has a voice, touch, or head gesture equivalent.

Ring battery level and charging state are displayed alongside the glasses in the settings panel and covered by the same proactive low-battery alerts.

### Display Behaviour

**Default: wake to show.** The HUD is dark when not in use. It activates on user interaction (head-up gesture, tap, voice command, wake word, or ring input) and returns to dark after a configurable timeout (default 10 seconds) once the interaction completes.

**Always-on option:** A toggle in settings. When enabled, the tier 1 dashboard (time, date, status symbols) is shown constantly while the glasses are worn. Notifications and active content overlay on top.

**Tied to assistant active state:** Active features (navigation, translation, conversation) keep the HUD alive for their duration. When the feature ends (conversation finishes, navigation arrives, translation stops), the HUD remains for the configured timeout period and then goes dark.

**Wear detection:** The HUD does not activate automatically when the glasses are put on. Wear detection's role is notification routing (are the glasses being worn?) and power saving (don't process BLE display commands if the glasses are on a desk), not triggering the display.

### Authentication and Guest Access

The glasses use speaker recognition to determine who is wearing them. Three states govern access:

| State | Trigger | What's Available |
|---|---|---|
| **Locked** | Glasses put on, no voice recognised yet | HUD dark until user engages. On engagement: nothing (guest toggle off) or guest HUD (guest toggle on). |
| **Unlocked** | Primary user voiceprint confirmed | Full experience — all tiers, notifications, personal data. |
| **Guest** | Unrecognised voice, guest toggle on | Time, date, weather, general Q&A only. No personal data, no notifications, no messages, no calendar. |

**Unlock flow:**

1. Glasses are put on — wear detection fires, HUD stays dark
2. User engages (gesture, tap, voice, ring)
3. If no voice yet — guest HUD only (if guest toggle is on) or nothing (if guest toggle is off)
4. User speaks — speaker recognition runs against known voiceprints
5. Primary user confirmed — glasses unlock to full access
6. Glasses remain unlocked until wear detection drops (glasses removed)
7. Glasses put back on — cycle resets to locked

Guest access is controlled by a toggle in settings (default off). When off, unrecognised wearers get no HUD content at all. When on, they get the limited guest experience — same concept as the "unknown" tier in the identity hierarchy (Section 10).

### Driving Safety

The glasses include a visual lockout when the wearer is detected as driving. Audio responses continue through earbuds or the phone — only the HUD display is affected.

**Detection:** The phone's GPS detects sustained speed above a configurable threshold (default 15 mph / 24 km/h) for 10+ seconds. The HUD suspends, showing a brief "Driving detected — HUD paused" message before going dark.

**Passenger override:** The user can say "I'm a passenger" or tap a toggle in the app to re-enable the HUD. The override persists until speed drops to zero for 2+ minutes (journey ended), then resets automatically.

**Audio continues:** Voice interaction works normally during the lockout. The assistant can still hear commands via the glasses mic and respond via earbuds/phone speaker. Only the visual display is suspended.

**Configurable:** The speed threshold and detection duration are adjustable in settings. The lockout can be disabled entirely (at the user's own risk).

**Liability:** The documentation includes a safety disclaimer that the driving lockout is a safety feature, not a guarantee, and the user is responsible for safe driving. This mirrors Even Realities' own policy of not supporting driving navigation for safety reasons.

### Notification Delivery

When the glasses are worn (wear detection active) and unlocked (primary user confirmed), they become the **primary notification channel**, replacing the phone screen or desktop UI notification for present states.

| Urgency | HUD Behaviour | Audio Behaviour |
|---|---|---|
| Low | HUD notification (text, auto-dismiss after configured duration) | Silent |
| Medium | HUD notification (text, persists until dismissed) | Optional chime through earbuds/phone |
| High | HUD notification + wakes display if dark | Spoken through earbuds/phone |
| Critical | HUD notification + wakes display + persists | Spoken immediately through earbuds/phone |

**When glasses are not worn** (wear detection inactive, glasses in case, BLE disconnected, or locked/guest state), the existing notification escalation paths from Section 12 apply as if the glasses do not exist. Notifications are not pushed to glasses sitting on a desk.

**Focus mode:** Low urgency is queued. Medium shows on HUD only (no audio). High wakes display with audio. Critical overrides everything.

### Companion Ring — Health Data

The R1 ring tracks heart rate, HRV, SpO2, body temperature, steps, calories, and sleep. At launch, the ring is supported as an **input device and for battery/connection monitoring only**. Health data reading and integration is a possible future enhancement, not a launch commitment.

**Launch scope:**

- Ring battery level, charging state, and connection status in the settings panel
- Ring input gestures (tap, double tap, swipe)
- Proactive low-battery alerts (same as glasses)

**Possible future enhancement (if added):**

- Read and display raw health metrics on request ("What's my heart rate?")
- Store health data locally for the user's reference
- User-configured threshold alerts ("Tell me if my heart rate goes above 120")
- Sleep data as context for assistant tone adjustment (shorter briefings after poor sleep)
- Step count and activity available as skill data

If health features are added, the documentation will include a disclaimer that the assistant is not a medical device and health data is for informational purposes only.

### Offline Behaviour

The glasses inherit the offline behaviour of whichever device they are connected to. They add no new offline complexity — they are a display layer on top of the connected device's capabilities.

| Scenario | Experience |
|---|---|
| Glasses connected, phone has internet | Full experience. All tiers, all features. |
| Glasses connected, phone has no internet | Tier 1 dashboard works (time from phone clock). Calendar events already synced are available. Navigation works with downloaded OSRM map data. Reminders and timers work. AI limited to on-device model. Translation limited to local LibreTranslate if running. Online skills offer to queue (existing behaviour from Section 8). |
| Glasses lose BLE connection | Glasses go dark. Assistant continues on phone/desktop as normal. On BLE reconnect, glasses pick up current state — no replay of missed notifications. |
| Desktop edition, no internet | Same as phone scenario but with the desktop's larger offline model and locally running OSRM. |

### Privacy

**No camera** removes the primary privacy concern associated with smart glasses.

**Microphone:** The glasses have four microphones that stream audio to the connected device for wake word detection and voice commands. In passive mode, audio is processed locally for wake word detection only — no transcription, no storage, nothing sent to the server. The mic can be fully disabled via silent mode (touch gesture or voice command).

**Display visibility:** Waveguide displays are only visible to the wearer. Someone standing next to the user cannot see what is on the HUD.

**No ambient audio storage:** The assistant never stores ambient audio. Only wake word detection audio and active command audio are processed. If translation or transcription features are active, they have clear on/off states and do not persist raw audio after the session ends.

**Social acceptability:** No camera means the glasses look like normal glasses — no social stigma, no visible recording light needed. The only external tell is a faint green glow on the lens when the HUD is active, which is barely visible to others.

### Relationship to Existing Clients

The glasses are an **addon module** — the same pattern as the hologram. They are not a standalone client or a separate edition. The glasses adapter is built into both the mobile app and the desktop app as an optional module.

The glasses function as a **roaming display layer** that follows the user across contexts:

| Context | Glasses Paired To | Experience |
|---|---|---|
| At home, at desk | Desktop (BLE) | Full experience alongside the hologram (if present) |
| At home, at Stark Table | Desktop (BLE) | Full experience — glasses and table are independent output surfaces for the same assistant. Table handles visual workspace; glasses handle HUD notifications and navigation. |
| Out and about | Phone (BLE) | Full experience alongside Telegram |
| In the car (passenger) | Phone (BLE) | Full experience, visual navigation on HUD |
| In the car (driver) | Phone (BLE) | Audio only, HUD locked out |

**Handover:** The glasses connect to whichever paired device is in BLE range. If both the phone and desktop are in range, the user configures a priority device in settings (default: phone). When the priority device is out of range, the glasses connect to the other. When the priority device returns to range, the glasses switch back. Content continuity is seamless — the glasses pick up the current state of whichever assistant they connect to.

**Relationship to hologram:** When the glasses are connected to the same assistant as the hologram (both on the desktop), the hologram takes priority for visual output. Notifications may still appear on the glasses HUD, but the hologram is the richer visual experience at the desk. When the glasses are connected to a different assistant (e.g. glasses on phone connected to a different assistant than the desktop), neither takes priority — they are independent.

### Assistant Routing (Multi-Device Only)

By default, the glasses talk to whichever assistant the mobile or desktop app is connected to. However, the mobile app supports **routing glasses traffic to a different assistant** on the home network. This allows a user to interact with one assistant through the phone and a completely different assistant through the glasses — simultaneously.

**Why this matters:** A user might want a dedicated glasses-only assistant with a different personality, or might want their glasses to connect to a sibling assistant running on a different machine while their phone stays connected to their primary assistant.

#### How It Works

The mobile app maintains two independent connections when assistant routing is configured:

1. **Phone connection** — the app's own connection to its primary assistant (used for phone screen interaction, Telegram, voice through phone mic/speaker)
2. **Glasses connection** — a separate network connection to a different assistant's server, carrying all glasses BLE traffic (mic audio, HUD content, notifications, input gestures)

Both connections are fully independent. The phone assistant and the glasses assistant are unaware of each other (unless they are siblings on the family server, in which case they have the normal sibling relationship).

#### Assistant Discovery

The mobile app discovers available assistants through two sources:

| Source | What It Provides |
|---|---|
| Family server (if configured) | Sibling roster — all assistants created by the same creator, with names, personalities, and server addresses |
| Hunter Industries API (if registered) | Assistant registry — all registered assistants, with names and connection details |

The glasses routing setting shows a list of available assistants from these sources. The user selects which one the glasses should route to.

#### Configuration

The glasses routing setting is in the glasses section of the mobile app settings:

| Setting | Options |
|---|---|
| Glasses assistant | Same as phone (default) / [list of available assistants on the network] |

When set to "Same as phone," the glasses work exactly as described in the rest of this section — they are a display layer for the phone's assistant. When set to a specific assistant, the mobile app opens a separate network connection to that assistant's server and routes all glasses BLE traffic through it.

#### Desktop Limitation

The desktop app does **not** support assistant routing. A desktop install is tied to a specific assistant — the personality files, model, configuration, and data are all local to that install. To connect a different assistant to the desktop, a separate install is required. Glasses connected to the desktop always talk to that desktop's assistant.

#### Requirements

- Multi-Device edition only (requires network access to other assistants' servers)
- The target assistant must be running and reachable on the network
- The target assistant's server must be configured to accept connections from the mobile app (API key or mutual TLS, as defined in Section 26)
- Family server or Hunter Industries API must be configured for assistant discovery

#### Offline Behaviour

If the target assistant's server is unreachable (offline, network issue), the glasses fall back to the phone's own assistant until the target server comes back. A brief HUD notification informs the user: "[Assistant name] is unreachable — using [phone assistant name]." When the target server comes back online, the glasses switch back automatically.

### Edition Compatibility

| Edition | Glasses Support | Notes |
|---|---|---|
| Desktop Only (Edition A) | Yes | Glasses pair to desktop Bluetooth. Works within BLE range (~10m). |
| Multi-Device (Edition B) | Yes | Glasses pair to phone (primary) and/or desktop. Full experience at home and on the go. Handover between devices. |
| Car edition | No direct support | The car edition has no glasses adapter. A passenger's glasses are handled by their phone. |
| Droid edition | No interaction | The droid is its own thing. |

### Relationship to USB Hardware

The Halo AI crystal's LED state system (Section 17) uses the shared "companion device active" indicator defined in Section 34. When the glasses are connected to the same assistant stored on the USB, the crystal shows the companion device active LED state — the same indicator used for the hologram or any future addon that takes ownership of visual output or notification delivery.

### Device Management

The Even Realities companion app is kept installed but is only used for:

- **Initial setup:** Waking the glasses from shipping mode (one-time)
- **Firmware updates:** OTA updates to the glasses and R1 ring firmware (a few times per year)

For firmware updates, the user disconnects the assistant's app, opens the Even Realities app, performs the update, then reconnects. This is a minor inconvenience that occurs infrequently.

**All other device management is handled by the assistant's mobile or desktop app:**

- Battery levels (glasses left arm, right arm, case, R1 ring)
- Charging state
- Connection status and signal strength
- Firmware version (display only)
- Display settings (brightness, distance, height, auto-brightness)
- Gesture configuration
- Wear detection toggle
- Silent mode
- All settings listed in the settings table below

### Legal Considerations

- Same overarching licence as the main project (proprietary source-available, Section 13)
- No trademarked names in the product — the addon is not branded with any manufacturer's name
- The Even Realities name and G2 branding are referenced in documentation as supported hardware only, not in the product name
- BLE protocol usage is clean — Even Realities ships an open-source BSD-2-Clause demo app and the community has documented the protocol under open-source licences (Apache 2.0 for MentraOS). No reverse engineering of proprietary software.
- **Driving safety disclaimer:** The documentation includes a liability notice that the driving lockout is a safety feature, not a guarantee, and the user is responsible for safe driving
- **No camera means no image capture privacy concerns** — the primary legal concern associated with smart glasses (recording others without consent) does not apply

### Settings

The glasses addon adds the following to the settings UI in both the mobile and desktop apps:

| Section | Setting | Description |
|---|---|---|
| Glasses | Device info | Glasses serial number, firmware version, R1 ring info if paired |
| Glasses | Battery detail | Left arm, right arm, case, ring — percentage, charging state |
| Glasses | Connection | Status, signal strength, connected device (phone/desktop), priority toggle |
| Glasses | Display brightness | Manual level + auto-brightness toggle |
| Glasses | Display distance | Near / Mid / Far |
| Glasses | Display height | Vertical position slider |
| Glasses | Head-up angle | 0-60° slider + calibrate button |
| Glasses | Display timeout | 3s / 5s / 10s / 15s |
| Glasses | Display mode | Wake to show (default) / Always on |
| Glasses | Wear detection | On / Off |
| Glasses | Silent mode | On / Off |
| Glasses | Guest usage | Allow guests to use glasses (default off) |
| Glasses | Driving safety | Speed threshold, auto-lockout on/off |
| Glasses | Glasses assistant | Same as phone (default) / list of available assistants on the network (Multi-Device mobile app only) |
| Glasses | Gestures — touch | Single tap, double tap, long press, knock — action assignment |
| Glasses | Gestures — head | Nod, shake — action assignment, sensitivity slider |
| Glasses | Ring input | Tap, double tap, swipe — action assignment (visible only when ring paired) |
| Voice | Glasses mic | Wake word via glasses mic on/off, mic source priority |
| Notifications | Glasses as primary | Use glasses for notifications when worn (default on) |

### Addon Roadmap

Separate from the core roadmap, edition roadmaps, and hologram addon roadmap. Each phase is self-contained and shippable.

| Phase | Content |
|---|---|
| G1 — BLE Foundation | IGlassesAdapter abstraction, Even G2 BLE adapter implementation (Plugin.BLE for mobile, Windows.Devices.Bluetooth for desktop), device discovery, pairing, connection management, wear detection, battery/charging/connection status reading, R1 ring connection and battery status |
| G2 — Settings Panel | Glasses section in mobile and desktop settings UI — device info, battery detail (glasses left/right/case, ring), display brightness, display distance/height, head-up angle, auto display timeout, wear detection toggle, gesture configuration, silent mode, connection priority (phone vs desktop) |
| G3 — HUD Display | Tier 1 persistent status symbols (time, date, battery, Bluetooth, music indicator), wake-to-show default with always-on option, display timeout logic tied to assistant active state, compact status symbol rendering |
| G4 — Notifications | Tier 2 push notifications over BLE, urgency-based display behaviour (auto-dismiss/persist/wake display), wear detection gating (only push when worn), integration with existing notification escalation system |
| G5 — Voice Input | Glasses mic audio streaming over BLE, wake word detection on connected device (openWakeWord), voice command capture (Whisper STT), active/passive/silent listening modes |
| G6 — Navigation | Google Maps Navigation SDK integration (headless mode, native binding libraries for MAUI), real-time turn-by-turn data feed push to HUD (directional arrows, street names, distance, ETA), multi-destination waypoint support, Google Maps app launch with route on phone, Android Auto/CarPlay detection and car display prompt, OSRM offline fallback, walking/cycling/driving modes |
| G7 — Input Methods | Touch strip gesture handling (single tap, double tap, long press, knock), head gesture recognition (nod, shake, head-up) with configurable sensitivity, R1 ring input (tap, double tap, swipe scroll), configurable gesture-to-action mapping |
| G8 — Active Features | Tier 3 content — AI assistant short text responses on HUD, real-time translation overlay (LibreTranslate/DeepL), music now playing on track change with persistent status icon |
| G9 — Hybrid Delivery | Tier 4 content — audio routing for longer responses through earbuds/phone, summary on HUD with full response spoken, email/message preview + spoken readout |
| G10 — Driving Safety | Speed-based GPS auto-lockout (visual only — audio continues), manual "I'm a passenger" override (voice + app toggle), auto-reset on journey end (speed zero for 2+ minutes), configurable speed threshold and detection duration |
| G11 — Handover | BLE connection handover between mobile and desktop apps, priority device configuration, seamless content continuity on device switch, automatic fallback when priority device is out of range |
| G12 — Assistant Routing | Assistant discovery via family server/Hunter Industries API, glasses routing setting in mobile app, dual connection management (phone assistant + glasses assistant simultaneously), fallback to phone assistant when target is unreachable, automatic reconnect |

---

## 36. Connected Client: Stark Table

The Stark Table (designed separately in `stark-table-design.md`) connects to the assistant as a **remote display and input client**. The table does not run its own assistant instance. It is a Multi-Device client — the same as the mobile app — connecting to an assistant's server over the local network. The table's mini PC handles all local rendering (Electron UI, Three.js, theme engine, parametric 3D engine) while the assistant on the remote server handles all intelligence (LLM, skills, memory, identity).

The full integration specification is in the Stark Table design document. This section covers the assistant-side implications.

### Client Behaviour

| Property | Detail |
|---|---|
| Connection | Multi-Device client, same protocol and auth as the mobile app (Section 26) |
| Discovery | Uses the same assistant discovery mechanism as the mobile app — family server or Hunter Industries API (Section 14) |
| Binding | Configured to one assistant in the table's settings. Changeable but not expected to change frequently. |
| Reconnection | Auto-reconnects when network or assistant server becomes available |
| Disconnection | A visible indicator is shown on the table when the assistant server connection is lost. If a prompt was in-flight when the connection dropped, it is lost — this is accepted. The table does not auto-save work; saving is the user's responsibility. |
| Identity | The assistant identifies users at the table via speaker recognition (Section 10). The table's physical fingerprint sensor is for table access only and is not shared with the assistant. |

### Output Routing

When the table is active and connected, it is the **preferred display surface** for visual content. The assistant defaults to showing maps, 3D models, diagrams, and other visual output on the table rather than the desktop or other connected displays.

This preference is **overridable** — the user can say "show that on my desktop" or "pull that up on my phone" to direct output to a specific display. Without an explicit override, the table takes priority when active.

| Display | Priority (table active) | Priority (table inactive/closed) |
|---|---|---|
| Stark Table | First — preferred for all visual content | Unavailable |
| Desktop screen | Second — used when the table can't display the content, or user explicitly requests it | First |
| Hologram (Section 34) | Supplementary — ambient visual presence alongside other displays | Same |
| Smart glasses (Section 35) | Independent — connected to the assistant's host device, not the table | Same |

When the table is fully closed (auto-close sequence completed) or powered off, the assistant treats it as unavailable and routes visual output to the next best display with no user intervention.

### Audio Routing

Audio output follows the active display. When the table is the active display surface, the assistant speaks through the table's surface transducers. When another display is active (desktop, hologram), audio routes through that device. This follows the same principle as glasses audio routing — audio goes where the user's attention is.

### Notifications

**The table is excluded from notification routing.** It is a workspace for design and creation. Notifications (messages, reminders, alerts, calendar events) continue through the existing escalation paths (Section 12) — desktop UI, Telegram, glasses, SIP — as if the table does not exist. The table surface is kept clean for the user's work.

### Dynamic Skill Registration

When the table connects to the assistant, it registers a set of **table-specific skills** with the skill router. These skills are available only while the table is connected and active. When the table disconnects or closes, the skills are removed from the router.

This is the first use of dynamic skill registration — a connected client advertising capabilities that the assistant can invoke. The pattern could apply to future connected hardware.

Each table skill declares which table mode(s) it applies to (Maps, 3D Viewer, Diagrams, Drawing). The table reports its current active mode to the assistant so the skill router can resolve ambiguous commands contextually. For example, "zoom into London" routes to the Maps navigation skill in Maps mode but would prompt for clarification in 3D Viewer mode.

The assistant sends structured commands to the table's WebSocket API. The table handles all rendering and execution. The assistant does not need to know how Three.js, Leaflet, or the parametric engine works — it handles intent; the table handles execution.

The full skill catalogue is documented in the Stark Table design document.

### State Coordination

The table's idle timers (screensaver at 5 minutes, dimmed at 15 minutes, auto-close at 30 minutes) run independently. The assistant does not prevent or delay them.

However, the assistant **can wake the table** from screensaver or dimmed states if it needs to display content — for example, the user says "pull up satellite imagery of my location" while the table is in screensaver. The assistant sends a wake command, the table activates, and the content is displayed.

The assistant **cannot open or close the table**. Physical open (magnet → capacitive touch → fingerprint) and close (long-press) are physical-presence-only operations.

### Listening Mode

The table's microphone follows the connected assistant's current listening mode (passive, active, or silent). The table has no independent mic control. If the assistant is in passive mode, the table mic listens for the wake word only. If silent, the table mic is disabled.

### Offline Behaviour

If the assistant's server is unreachable (network down, server offline), the table continues working as a standalone design tool — drawing, 3D modelling, diagrams, and maps (via offline OpenStreetMap) all function normally on the local mini PC. The assistant's floating UI element on the table shows a disconnected state (greyed out). When the server becomes available again, the table auto-reconnects and the assistant resumes.

### Companion Device Indicator

The table is **not** a companion device in the sense defined in Section 34. It does not trigger the Halo AI crystal's "companion device active" LED state. The table is a display client, not an addon that plugs into the assistant's app. The crystal's companion device indicator is reserved for addons (hologram, glasses) that take ownership of notification delivery or plug directly into the assistant's desktop or mobile app.

### Smart Glasses

The table has no glasses support and no Bluetooth adapter for glasses. Smart glasses connect to the assistant's host device (desktop or phone), not the table. When the user is at the table wearing glasses, both the table and the glasses are independent output surfaces for the same remote assistant.

### Edition Compatibility

| Edition | Table Support | Notes |
|---|---|---|
| Desktop Only (Edition A) | No | Edition A does not expose a server API for external clients to connect to. The table requires a Multi-Device server. |
| Multi-Device (Edition B) | Yes | The table connects to the home server as a client, same as the mobile app. |
| Car edition | No | Different hardware, different purpose. |
| Droid edition | No | The droid is its own thing. |

---

## 37. Later Skills Detail

Detailed specifications for each post-MVP skill listed in Section 8. These skills are developed after the core 12-phase roadmap reaches the required dependencies.

---

### 37.1 Food Ordering Assistance

**Depends on:** Phase 5 (external APIs), Phase 2 (memory)

Helps the user decide what to order and hands off to the delivery platform for checkout. Direct programmatic ordering is not feasible — Deliveroo, Uber Eats, and Just Eat do not offer public consumer-facing APIs. Order placement is locked behind first-party integrations for fraud prevention and payment security. Even Siri, Google Assistant, and Alexa can only place orders through bespoke platform partnerships, not public APIs.

**What the assistant does:**

- **Discovery** — "I fancy something spicy", "what's open near me?", "something quick and cheap"
- **Favourite tracking** — remembers restaurants, dishes, and orders per user via the memory system
- **Pattern detection** — learns recurring habits and suggests proactively ("it's Friday evening, shall I pull up your usual from The Chippy?")
- **Dietary awareness** — factors in dietary preferences, allergies, and budget constraints stored in user preferences
- **Recent history** — avoids suggesting the same thing repeatedly, considers what the user has ordered recently
- **Deep link handoff** — opens Deliveroo, Uber Eats, or Just Eat to the specific restaurant or search result via URL scheme, minimising friction. User completes checkout in the delivery app.
- **Pre-built basket** — where delivery platforms support URL parameters for items, pre-populate the basket before handoff

**Supported platforms (UK):**

| Platform | Deep link support | Notes |
|---|---|---|
| Deliveroo | Yes — restaurant pages via URL | `deliveroo.co.uk/menu/<area>/<restaurant>` |
| Uber Eats | Yes — restaurant and search URLs | `ubereats.com/gb/store/<restaurant>` |
| Just Eat | Yes — restaurant pages via URL | `just-eat.co.uk/restaurants-<name>` |

**Memory integration:**

- Favourite restaurants and typical orders stored as structured memory entries
- Dietary preferences and budget stored in user preferences (not per-conversation)
- Order history logged for pattern detection (day of week, time, cuisine type)

---

### 37.2 News Briefing

**Depends on:** Phase 5 (external APIs)

Curated news summaries from configurable sources. Delivered on-demand or as a module within the daily briefing.

**Sources:**

- RSS/Atom feeds (user-configurable list)
- SearXNG instance (already used by the web search skill) for broader coverage

**Behaviour:**

- Summarises headlines into a conversational briefing using the LLM
- User configures preferred topics and sources in settings (e.g. technology, UK news, science)
- Filters out duplicate stories across sources
- Can be requested on-demand ("what's in the news?") or delivered as part of the daily briefing
- Respects personality — the assistant's delivery style and any developed interests influence how stories are presented

---

### 37.3 Package Tracking

**Depends on:** Phase 5 (external APIs)

Tracks parcels across multiple carriers from a single conversational interface.

**Supported carriers (initial):**

- Royal Mail (Track & Trace)
- DPD
- Hermes/Evri
- Amazon Logistics
- DHL
- FedEx
- UPS

**Behaviour:**

- User provides tracking number — assistant auto-detects carrier from format
- Periodic polling for status updates (configurable interval)
- Proactive notifications on status change ("your parcel from Amazon is out for delivery")
- "Where's my parcel?" query returns status of all active shipments
- Tracking numbers stored in memory, auto-archived after delivery confirmed
- Supports multiple concurrent shipments

---

### 37.4 Image Description

**Depends on:** Multimodal model support (vision-capable LLM)

Describes the content of an image provided by the user. Requires the LLM strategy (Section 7) to support a model with vision capabilities, either locally (e.g. LLaVA via Ollama) or via a cloud endpoint.

**Behaviour:**

- User provides an image (screenshot, photo, file path)
- Assistant describes the content in natural language
- Can answer follow-up questions about the image
- Useful for accessibility, identifying objects, reading handwriting

---

### 37.5 Text Extraction / OCR

**Depends on:** Vision-capable model or dedicated OCR library (Tesseract)

Extracts text from images — signs, documents, screenshots, handwritten notes.

**Behaviour:**

- User provides an image containing text
- Assistant extracts and returns the text content
- Can copy extracted text to clipboard
- Supports follow-up actions ("translate this", "summarise this", "email this to...")
- Implementation option: Tesseract OCR library (same as HomeBillsTracker uses) for a dedicated offline-capable path, or multimodal LLM for a more flexible but model-dependent approach

---

### 37.6 NASA Space Skill

**Depends on:** Phase 7 (personality evolution)

Integration with NASA's public APIs for space content — on-demand queries and proactive curation driven by the personality system. All NASA APIs are free for personal use. A single registered API key provides 1,000 requests per hour, which is far more than a single-user assistant requires.

**API key:** Register at https://api.nasa.gov/ — free, no usage fees, no cost tiers.

**Integrated APIs:**

| API | What it provides | Assistant use |
|---|---|---|
| APOD | Daily curated space image/video with expert explanation | Daily briefing staple, personality reacts to and curates content |
| NEO / Asteroids NeoWs | Near-Earth object close approaches, size, orbital data | Proactive alerts for notable approaches |
| DONKI (Space Weather) | Solar flares, geomagnetic storms, CMEs, near-real-time | Aurora alerts, solar storm warnings, space weather briefing |
| Mars Rover Photos | Photos from Curiosity, Opportunity, Spirit by sol/date/camera | "Here's what Curiosity saw today" — ongoing narrative |
| EPIC | Full-disc Earth images from DSCOVR satellite, near-daily | "Here's Earth from a million miles away today" |
| Earth / Landsat | Satellite imagery for specific lat/lon coordinates | "Here's your city from space" — location-based imagery |
| NASA Image and Video Library | Full media archive, searchable by keyword | On-demand queries ("show me Saturn images") |

**Two modes:**

1. **On-demand** — user asks a question, assistant queries the relevant API. "What's NASA's picture of the day?", "are there any asteroids approaching Earth this week?", "show me the latest Mars rover photos."

2. **Proactive** — tied into the personality evolution system (Phase 7). If the assistant develops an interest in space, it curates and shares noteworthy content during conversation or via the daily briefing. The personality system's interest tracking and organic hobby development (Section 10) governs how and when the assistant shares space content. Examples:
   - "I saw today's APOD — it's a stunning shot of the Carina Nebula, want to see it?"
   - "Heads up, a 200-metre asteroid passes within 2 million miles on Thursday."
   - "There's a G2 geomagnetic storm forecast — you might see aurora tonight if skies are clear."
   - Following a Mars rover's journey over time, sharing notable terrain or discoveries.

**Daily briefing module:** When the daily briefing skill is active and the space module is enabled, the assistant includes a space highlights segment — APOD, any notable asteroid approaches, aurora-worthy geomagnetic activity.

---

### 37.7 Space Tracking Skill

**Depends on:** Phase 5 (external APIs)

Tracks the International Space Station, upcoming launches, and space news using third-party (non-NASA) APIs. Separate from the NASA space skill because these are independent services, but content feeds into the same space briefing when both skills are active.

**APIs:**

| Service | API | Auth | Rate limit | What it provides |
|---|---|---|---|---|
| Open Notify | open-notify.org | None | Unrestricted | ISS current position, crew count and names |
| N2YO | n2yo.com/api | Free key | Free tier available | ISS pass predictions by location, satellite tracking |
| Launch Library 2 | thespacedevs.com/llapi | None | 15 req/hr (free) | Launch schedule across all agencies, countdown data |
| Spaceflight News API | spaceflightnewsapi.net | None | Unrestricted | Space news articles, blogs, reports |

**Behaviour:**

- **ISS tracking** — "where is the ISS right now?", "when can I see the ISS tonight?" (pass predictions based on user location)
- **Launch schedule** — "what's the next rocket launch?", "any launches this week?" Proactive countdown alerts for notable launches (crewed missions, first flights, etc.)
- **Space news** — "what's happening in space?" pulls recent articles and summarises conversationally

**Daily briefing module:** When included in the daily briefing, contributes ISS pass times (if visible from user's location today), upcoming launches within the next 48 hours, and any major space news.

**Relationship to NASA space skill:** Both skills contribute to the space segment of the daily briefing. If only one is active, the briefing uses whichever is available. If both are active, the briefing combines content — NASA APOD and asteroid alerts alongside ISS passes and launch countdowns. The user can disable either skill's contribution to the briefing independently.

---

### 37.8 Daily Briefing

**Depends on:** Phase 6 (proactive behaviour)

A standalone, toggleable skill that delivers a personalised briefing when the user first interacts with the assistant each day. The briefing aggregates content from multiple sources into a single conversational summary.

**Activation:**

- Toggled on/off in settings (default: off)
- When enabled, the assistant offers the briefing on the user's first interaction of the day
- The user can decline ("not now") or request it later ("give me my briefing")
- Only offered once per day unless explicitly requested again

**Time-aware delivery:**

The briefing adapts its content based on when the user first interacts:

| Time of day | Content |
|---|---|
| Morning (before noon) | Full day-ahead briefing — weather, full calendar, reminders, space highlights, overnight notifications |
| Afternoon (noon–5pm) | Rest-of-day briefing — remaining calendar events, anything new today, space highlights if not yet shared |
| Evening (after 5pm) | Wind-down briefing — tomorrow's preview (weather, first calendar events), anything unresolved from today, space highlights |
| Late night (after 10pm) | Minimal — only pending reminders or urgent items |

**Configurable modules:**

Each module can be toggled on/off independently in settings. The assistant delivers enabled modules in a sensible order based on the time of day.

| Module | Source skill | Content |
|---|---|---|
| Weather | Weather (MVP #4) | Today's forecast, notable conditions |
| Calendar | Calendar management (MVP #9) | Today's events and schedule |
| Reminders | Timers/alarms/reminders (MVP #3) | Due or overdue reminders |
| News | News briefing (Later #2) | Top headlines from configured sources |
| Space | NASA space skill (Later #6) + Space tracking (Later #7) | APOD, asteroid alerts, aurora alerts, ISS passes, upcoming launches |
| Bills & shopping | HomeBillsTracker integration (Later #12) | Unread alerts, upcoming bills, spending summary |
| Overnight notifications | Notification system (Phase 6) | Anything that arrived while the user was away |

**Delivery style:**

- **Narrative mode (default)** — the assistant delivers the briefing conversationally, with personality and natural transitions between topics. Example: "Morning! It's looking grey out there — rain's expected around lunchtime. You've got the dentist at 2 and that team call at 4. Oh, and today's NASA picture is a gorgeous shot of the Pillars of Creation."
- **Structured mode (toggle in settings)** — concise, categorised delivery. Example: "Weather: overcast, rain from noon, 14°C. Calendar: dentist at 2pm, team call at 4pm. Space: APOD is the Pillars of Creation."

Modules that depend on later skills not yet installed are simply absent from the briefing — no placeholder or error.

---

### 37.9 Smart Home Control

**Depends on:** Phase 5 (external APIs)

**⚠ Security review required before implementation.** Smart home control through an LLM-based assistant introduces significant security concerns — unauthorised access to locks/alarms via compromised assistant, voice spoofing, accidental LLM misinterpretation of conversation as commands, and the assistant becoming an additional attack surface on the home network. This skill requires a dedicated security review before any implementation begins. The scope (read-only status vs full control, which device categories are permitted, what mitigations are sufficient) will be determined during that review.

**Additional consideration for the security review:** Multi-user consensus routines. When multiple household members are detected home simultaneously (via speaker recognition), routines that affect shared spaces (lighting, heating, media) should consider whether to ask for agreement before triggering: "Partner just got home — start movie mode?" The scope and behaviour of multi-user consensus should be defined during the security review.

**Possible approaches (to be decided after security review):**

| Approach | Risk | Value |
|---|---|---|
| Full control (lights, locks, heating, alarms, etc.) | High — security-sensitive devices controllable via LLM | Highest convenience |
| Restricted control (lights, media, thermostat only — no locks, alarms, cameras) | Medium — excludes security-sensitive devices | Good convenience, reduced risk |
| Read-only status (report state, no control) | Low — no actions taken, information only | Useful for daily briefing, no control risk |

**Technical design (unchanged regardless of scope decision):**

Primary integration target is Home Assistant, which provides a well-documented REST API and supports a vast range of devices. Direct device APIs (Philips Hue, MQTT) are secondary options for users without Home Assistant.

**Home Assistant integration:**

- Connects via Home Assistant REST API (long-lived access token)
- Discovers available devices and their capabilities automatically
- Device state queries — "is the front door locked?", "what's the living room temperature?"
- Device control (if permitted by scope) — "turn off the bedroom lights", "set the heating to 20 degrees"
- Scene activation (if permitted by scope) — "set movie mode", "goodnight"
- Operates over LAN — no internet required

**Direct device support (without Home Assistant):**

| Protocol | Devices | Notes |
|---|---|---|
| Philips Hue API | Hue lights and accessories | Local API via bridge |
| MQTT | Any MQTT-compatible device | Requires MQTT broker on LAN |

**Behaviour:**

- Devices and their friendly names are cached after initial discovery
- Natural language mapping — the LLM maps conversational requests to the correct device and action
- Confirmation for irreversible or security-sensitive actions
- Status can be included in the daily briefing if the user enables it (e.g. "the heating is set to 19, front door is locked")

---

### 37.10 Travel Assistance

**Depends on:** Phase 5 (external APIs)

Helps with travel planning, flight tracking, and journey information. Covers both the user's own travel and tracking flights for others (e.g. monitoring parents' holiday flights).

**Flight tracking:**

- Track any commercial flight by flight number
- Real-time status updates — delays, gate changes, diversions, landing
- Proactive notifications on status change ("your parents' flight BA249 has landed at Heathrow")
- Multiple concurrent flight watches supported
- Auto-archive after flight completes

**APIs:**

| Service | What it provides | Notes |
|---|---|---|
| AviationStack / FlightAware | Flight status, tracking, schedules | Free tiers available |
| National Rail (UK) | Train schedules, live departures, disruptions | Free API key from National Rail Enquiries |
| TfL API (London) | Tube, bus, DLR status and journey planning | Free, no key needed |

**Additional features:**

- **Itinerary building** — "I'm going to Edinburgh on the 15th" starts an itinerary the assistant can add to (flights, hotels, activities, notes)
- **Packing list generation** — suggests items based on destination, weather forecast, trip duration, and trip type (business, holiday, etc.)
- **Public transport** — "when's the next train to Manchester?", "is the Northern Line running?"
- **Journey context** — if the user has a flight today, the assistant factors it into the daily briefing and proactive reminders ("you should leave for the airport in about two hours based on current traffic")

---

### 37.11 Media Recommendations

**Depends on:** Phase 7 (personality evolution)

Movie, TV, and book recommendations that learn the user's taste over time. Integrated with the personality system so the assistant can develop and express its own opinions.

**APIs:**

| Service | What it provides | Auth | Cost |
|---|---|---|---|
| TMDB (The Movie Database) | Movie and TV metadata, ratings, trailers, recommendations | Free API key | Free |
| Open Library | Book metadata, covers, author info, reading lists | None | Free |

**Behaviour:**

- **On-demand recommendations** — "suggest a film for tonight", "what's a good sci-fi book?", "anything good on Netflix right now?"
- **Taste learning** — tracks what the user watches/reads and their reactions via the memory system. Builds a preference profile over time (genres, directors, actors, themes, authors).
- **Context-aware suggestions** — factors in mood, time available ("I've got 30 minutes" → TV episode, not a film), who's watching ("something the kids would like"), and what's been watched recently (avoids repeats, suggests variety).
- **Personality integration** — through the personality evolution system (Phase 7), the assistant can develop its own taste in media and discuss recommendations as a peer. "I think you'd love this one" rather than "users who liked X also liked Y." The assistant's opinions evolve organically — it doesn't arrive with pre-formed taste.
- **Watchlist/reading list** — maintains a list the user can add to and pull from. "Add that to my list", "what's on my watchlist?"

---

### 37.12 HomeBillsTracker Integration

**Depends on:** Phase 5 (external APIs) + HomeBillsTracker project reaching Phase 7 (API)

Connects the assistant to a running HomeBillsTracker instance — the self-hosted household management app for tracking food shopping and household bills. The assistant acts as a voice/text interface to the tracker's REST API, not a replacement for it. All data lives in HomeBillsTracker; the assistant queries and contributes to it.

**Connection:**

- Connects via HomeBillsTracker REST API using an API key linked to a bot user account
- API key scope, generation, and revocation managed in HomeBillsTracker's admin panel
- Operates over LAN (same network as the Pi hosting HomeBillsTracker)
- Health check via `/api/health` — assistant can monitor tracker availability

**Conversational queries:**

| User says | API endpoint | Response |
|---|---|---|
| "How much did I spend this week?" | `GET /api/shopping/summary` | Weekly spend summary with comparison to last week |
| "How much are burgers at Tesco?" | `GET /api/products/search?q=burgers` | Current price, price history, cross-store comparison |
| "What's my electricity bill looking like?" | `GET /api/bills/electricity/forecast` | Forecast with confidence interval and seasonal context |
| "Any price changes I should know about?" | `GET /api/analytics/price-changes` | Recent price increases across tracked products |
| "What's on the shopping list?" | `GET /api/shopping/lists/{id}/items` | Items on the active shopping list |
| "What are my projected annual costs?" | `GET /api/analytics/yearly-projection` | Projected annual spend across all categories |

**Quick actions:**

| User says | API endpoint | What happens |
|---|---|---|
| "I just spent £40 at Tesco" | `POST /api/receipts` | Quick receipt entry logged against the user's bot account |
| "Add milk to the shopping list" | `POST /api/shopping/lists/{id}/items` | Item added to the active list for the relevant store |

**Proactive behaviour (daily briefing module):**

When included in the daily briefing, the assistant pulls unread alerts from `/api/alerts` and surfaces them conversationally:

- Price increase alerts — "Pack of Burgers at Tesco has gone up 15% since last month"
- Bill projection alerts — "Your electricity bill is projected to be 20% higher than last quarter — seasonal increase expected"
- Spending anomaly alerts — "This week's shop was £30 above your 4-week average"
- Contract renewal reminders — "Broadband contract ends in 30 days"
- Upcoming bill due dates

After surfacing alerts, the assistant marks them as read via `PATCH /api/alerts/{id}/read` so they are not repeated.

---

### 37.13 Custom Routines

**Depends on:** Phase 5 (full skill set to chain)

User-defined multi-skill sequences triggered by a single voice command or schedule. A routine chains actions from any installed skill into a named sequence the user can invoke naturally.

**How routines are created:**

- **Conversational** — "Create a routine called 'movie time' that dims the living room lights, turns on the TV, and suggests something to watch." The assistant confirms the steps and saves it.
- **Settings UI** — a routine builder where the user adds steps from available skills, names the routine, and optionally assigns a schedule or trigger.

**Routine structure:**

Each routine is an ordered list of steps. Each step is a skill action with parameters.

```
Routine: "Movie Time"
  1. Smart home → dim living room lights to 20%
  2. Smart home → turn on TV
  3. Media recommendations → suggest a film

Routine: "Goodnight"
  1. Smart home → turn off all lights
  2. Timers/alarms → set alarm for 7:00am
  3. System controls → enable Do Not Disturb
  4. Daily briefing → deliver tomorrow's preview (weather + first calendar event)

Routine: "Heading Out"
  1. Smart home → turn off all lights
  2. Smart home → lock front door
  3. Smart home → set heating to 16°C
  4. Weather → current conditions summary
```

**Behaviour:**

- Steps execute sequentially — each waits for the previous to complete
- If a step fails (e.g. smart home device unreachable), the assistant reports the failure and continues with the remaining steps unless the user has marked the step as required
- Steps that depend on skills not yet installed are skipped with a note
- Routines can be triggered by voice ("run movie time"), by schedule (e.g. "run goodnight at 11pm"), or by the assistant suggesting it contextually ("it's 11pm, shall I run your goodnight routine?")
- Routines are editable — "add 'check the front door lock' to my goodnight routine"
- Routines are per-user in multi-user setups

**Relationship to startup routines (MVP #30):**

Startup routines are a specific system behaviour — what happens when the assistant first starts. Custom routines are user-defined and can be triggered at any time. A user could create a custom routine and assign it as their startup routine if they want to replace the default behaviour.

---

### 37.14 Voicemail Transcription

**Depends on:** Phase 8 (SIP telephony)

Transcribes and manages voicemails received through the SIP telephony system. Voicemails arrive as audio files from Asterisk; the assistant transcribes them with Whisper (already integrated for STT in Phase 3) and presents them conversationally.

**Behaviour:**

- When a call is missed or sent to voicemail, Asterisk records the audio
- The assistant transcribes the recording using Whisper
- The transcription is stored alongside the original audio
- The assistant proactively notifies the user of new voicemails based on the notification escalation system (Section 12)

**Conversational interface:**

| User says | Response |
|---|---|
| "Any voicemails?" | Summary of unread voicemails — caller, time, and a one-line summary of each |
| "Play the voicemail from Mum" | Plays the original audio through the current output device |
| "What did she say?" | Reads the full transcription conversationally |
| "Delete it" / "Archive it" | Manages the voicemail |
| "Call her back" | Initiates a SIP call to the caller's number |

**Daily briefing module:** When included in the daily briefing, the assistant mentions unread voicemails — "You've got two voicemails — one from your mum about Sunday lunch, and one from the dentist confirming Thursday's appointment."

**Storage:**

- Original audio files retained for playback
- Transcriptions stored as text in the memory/data system
- Configurable retention period (default: 30 days, then auto-archive)

---

### 37.15 Document Generation

**Depends on:** Phase 4 (desktop UI for preview and export)

Full document creation beyond quick text drafting (MVP #20). Where quick text drafting handles short-form content like emails, messages, and notes, document generation produces structured, multi-section documents with formatting and export to standard file formats.

**What it produces:**

- Formal letters (to councils, companies, landlords, etc.)
- Cover letters and CVs
- Reports and summaries
- Structured proposals
- Any user-defined document type

**Behaviour:**

- **Conversational drafting** — "Write a letter to the council about the missed bin collection on Monday. Our address is 12 Oak Street. Reference number BIN-2026-4451." The assistant drafts the letter with proper formatting (date, addresses, salutation, body, sign-off).
- **Iterative refinement** — "Make the tone more formal", "add a paragraph about the previous missed collection in September", "shorten it"
- **Voice dictation** — the user dictates content and the assistant structures it into a document, adding formatting, correcting grammar, and organising sections
- **Template support** — saved templates for recurring document types (e.g. a complaint letter template with placeholders for address, reference, details)

**Export formats:**

| Format | Method |
|---|---|
| PDF | Generated via a .NET PDF library (QuestPDF or similar) |
| Word (.docx) | Generated via Open XML SDK |
| Plain text | Direct output |
| Markdown | Direct output |

**Preview:**

Documents are previewed in the desktop UI before export. The user can review formatting, make changes conversationally, and export when satisfied.

**Relationship to quick text drafting (MVP #20):**

Quick text drafting is short-form, inline, and immediate — "draft a reply to this email", "write a quick message to Dave." Document generation is long-form, structured, and produces a file. The two skills are complementary — quick text drafting for everyday communication, document generation for anything that needs formatting and export.

---

### 37.16 Security Camera Monitoring

**Depends on:** Phase 5 (external APIs), Phase 6 (proactive behaviour), Phase 8 (multi-device for Telegram alerts)

**⚠ Privacy and legal review required before implementation.** Security camera monitoring involves processing biometric data (face recognition), tracking individuals, and recording activity. UK GDPR applies if cameras capture any area beyond the property boundary. CCTV signage is required, and subject access requests must be honoured. This skill requires a dedicated privacy review to ensure compliance.

Monitors exterior security cameras for the user's home, providing context-aware alerts, tracking who comes and goes, detecting patterns over time, and integrating camera events into the assistant's daily briefing and conversational queries.

#### Design Principles

- The assistant is the brain — the camera system is the eyes and ears
- All camera modes (arm/disarm) are handled by the assistant's context logic, not the camera system's built-in modes
- All cameras and detections remain active 24/7 — the assistant decides what matters, not the camera firmware
- The skill is designed with an abstraction layer to support multiple camera backends

#### Supported Hardware Options

The skill supports two hardware configurations through a backend abstraction layer. The assistant's behaviour, notification logic, and query capabilities are identical regardless of which backend is used.

**Option A — UniFi Protect:**

| Item | Specification |
|---|---|
| Console | UniFi Dream Machine SE (router + NVR + firewall + VLANs) |
| Cameras | 4× UniFi G6 Turret (4K, on-camera face recognition and LPR) |
| Doorbell | UniFi G4 Doorbell Pro (or G6 Entry when available) |
| AI | UniFi AI Key (person re-identification, natural language search, speech transcription) |
| Access point | UniFi U7 Pro (WiFi 7, replaces ISP router WiFi) |
| Switch | UniFi Switch Ultra 60W (for wired non-PoE devices) |
| Storage | Surveillance-rated HDD in the Dream Machine SE (4-8TB, rolling overwrite) |
| Connection | WebSocket subscription to Protect event stream |
| API | UniFi Protect Integration API v1 (REST + WebSocket) |
| Library | `UniFi.Protect.Client` (NuGet — C#) or `uiprotect` (Python) |

**Option B — Reolink + Frigate:**

| Item | Specification |
|---|---|
| Cameras | 4× Reolink RLC-833A (4K PoE turret) |
| Doorbell | Reolink Video Doorbell PoE |
| NVR | Reolink RLN8-410 (8CH PoE, continuous recording) |
| AI processing | Mini PC (Intel N100, 8GB RAM) running Frigate NVR |
| AI accelerator | Intel iGPU (OpenVINO) or Hailo-8L module |
| Router | Existing ISP router (no VLANs/firewall in this option) |
| Storage | 2-4TB in the Reolink NVR (rolling overwrite) |
| Connection | MQTT subscription via Mosquitto broker |
| API | Frigate REST API + MQTT events |
| AI features | Frigate 0.16+ (face recognition, LPR), DeepFrigate fork (person re-ID), Frigate Semantic Search (natural language queries), Frigate GenAI (VLM event descriptions via local Ollama) |

#### Backend Abstraction Layer

The skill communicates through a `ICameraBackend` interface that normalises events from either system:

```
ICameraBackend
├── ConnectAsync() — establish WebSocket (Protect) or MQTT (Frigate) connection
├── SubscribeToEvents() — receive real-time detection events
├── GetSnapshot(cameraId) — fetch current still image
├── GetEventClip(eventId) — fetch video clip for a detection event
├── GetEventHistory(filters) — query historical events
├── GetCameras() — list all cameras with names and zones
├── SearchEvents(query) — natural language search (AI Key or Frigate Semantic Search)
└── SpeakThroughCamera(cameraId, message) — two-way audio (doorbell only)
```

Implementations: `UniFiProtectBackend` and `FrigateBackend`. The assistant's notification logic, pattern detection, and query handling are identical regardless of backend.

#### Detection Types

All detections are received in real time and processed by the assistant's priority engine:

| Detection Type | Source (UniFi) | Source (Frigate) |
|---|---|---|
| Person | G6 camera | YOLO model |
| Vehicle | G6 camera | YOLO model |
| Animal | G6 camera | YOLO model |
| Package | G6 camera | YOLO model |
| Known face recognised | G6 camera (on-camera AI) | Frigate face recognition (InsightFace) |
| Unknown person re-identified | AI Key | DeepFrigate fork (DeepOCSORT + OSNet) |
| Licence plate read | G6 camera (on-camera AI) | Frigate LPR |
| Doorbell ring | Protect event | ONVIF event |
| Glass break (audio) | Protect audio analytics | Not available |
| Smoke/CO alarm (audio) | Protect audio analytics | Not available |
| Baby crying (audio) | Protect audio analytics | Not available |
| Speaking/voices (audio) | Protect audio analytics | Not available |

#### Camera Naming and Zones

Each camera has a user-configured name (e.g. "Front Door", "Back Garden", "Side Passage"). Camera names are read from the camera system's own configuration — the assistant does not duplicate them.

Within each camera's field of view, **detection zones** can be configured with different priority weightings. For example, a front camera might have:

- **Driveway zone** — detections are notable
- **Pavement/road zone** — detections are logged but low priority
- **Front garden zone** — detections are notable

Zone configuration is done in the camera system (Protect zones or Frigate zones). The assistant reads zone names and maps them to its own priority rules.

#### Context-Aware Priority System

The assistant does not use the camera system's arm/disarm modes. Instead, it maintains its own context engine that weighs multiple dimensions to calculate a priority score for every detection event:

**Dimensions:**

| Dimension | Examples |
|---|---|
| **Who** | Known person (family, friend) vs stranger vs re-identified unknown |
| **Where** | Camera and zone — front garden (public-facing, lower priority) vs side passage (private, higher priority) |
| **When** | Time of day, day of week — 3am is more concerning than 3pm |
| **User status** | Home, out, asleep, on holiday |
| **Activity context** | Hosting a BBQ, expecting a delivery, partner out for the night |
| **Detection type** | Glass break is always urgent, package delivery is always informational |
| **Person identity** | Partner in the side passage = low priority; stranger in the side passage = high priority |

**Context can be set by:**

- Voice command — "I'm having a BBQ", "we're on holiday until Friday", "partner is out tonight"
- Automatic detection — speaker recognition identifies who is home
- Schedule — recurring contexts (e.g. "partner works late every Thursday")
- The assistant can ask — "I noticed your partner hasn't been detected since this morning. Are they out?"

**Priority levels:**

| Level | Behaviour | Examples |
|---|---|---|
| **Urgent** | Alert immediately on all available channels | Stranger at side passage at night; glass break; smoke alarm; loitering while on holiday |
| **Notable** | Mention at next interaction or include in daily briefing | Package delivered; partner got home at midnight; fox in the garden at 2am |
| **Logged** | Recorded in event log, not mentioned unless asked | Neighbour walked past front camera; known car on the road |

#### Multi-Device Notification Routing

Alert delivery depends on urgency and the user's current context:

| Urgency | Delivery |
|---|---|
| **Urgent** | All channels simultaneously — voice announcement (if home), Telegram push, mobile app notification |
| **Notable** | Included in next assistant interaction or daily briefing. Telegram push if the user is out and has Telegram alerts enabled |
| **Logged** | No active notification. Available via query ("what happened last night?") |

#### Pattern Detection

The assistant analyses detection events over time to identify and proactively report patterns:

- **Same unknown person** visiting repeatedly (re-identified across separate occasions via AI Key or DeepFrigate re-ID)
- **Same unknown vehicle** appearing regularly (via LPR matching the same plate)
- **Unusual frequency** of activity at odd hours
- **Property casing** — brief visits to the front, looking around, leaving
- **Repeated visits when user is out** — same unknown person visiting when only another household member is home
- **Missed deliveries** — delivery driver detected at door but no package detection

Pattern alerts are delivered privately to the **creator/primary user only** and presented neutrally as data: "The same unrecognised person has visited 3 times this week between 2-4pm while you were out." The assistant does not make assumptions or judgements.

#### Snapshot, Clip, and Evidence Management

**On-demand access:**

- "Show me the front door" — current live snapshot from any camera
- "Show me what happened in the back garden last night" — query historical events and return clips
- "Who's been to the house today?" — summarise detection events with optional snapshots

**Event-driven access rules:**

| Event type | Automatic snapshot/clip? |
|---|---|
| Urgent | No — alert immediately without delay. Evidence available on request after the fact |
| Notable | Snapshot/clip available on request |
| Pattern evidence | **Automatically saved** — snapshots and clips from each occurrence are proactively stored locally when a pattern is flagged |

**Retention (three tiers):**

| Tier | Storage | Retention |
|---|---|---|
| Camera system footage | NVR internal HDD | Rolling overwrite based on drive capacity (4TB ≈ 50-80 days with 5 cameras) |
| Event log (metadata) | Assistant's SQLite database | Configurable retention period (default 6-12 months), auto-pruned. Can be extended per-event ("keep everything from this week") |
| Assistant-saved evidence | Local storage / NAS | Retained until the user explicitly says to delete. Used for pattern evidence, crime footage, or any event the user says "keep that" to |

**Evidence protection:** When the assistant flags a pattern or the user requests footage retention, relevant clips and snapshots are **exported from the camera system and saved locally** before the NVR's rolling overwrite can delete them. This ensures important footage survives regardless of NVR storage capacity.

**Crime/incident mode:** The user can tell the assistant "protect all footage from [time period]" or "there was a break-in next door, save everything from tonight." The assistant exports and preserves all footage and events from the specified period and extends the event log retention for those entries indefinitely.

#### Two-Way Audio

Limited to the doorbell camera only. The assistant can:

- Relay a voice message through the doorbell speaker — "Tell them I'll be down in a minute"
- Announce via the assistant's voice (using the configured TTS voice) through the doorbell

No two-way audio on exterior cameras. The user controls cameras manually through the camera system's own app if PTZ zoom is needed.

#### Voice Interaction (Configurable)

All camera voice features are toggleable in settings:

| Feature | Default | Description |
|---|---|---|
| Voice alerts | On | Assistant speaks proactively: "There's someone at the front door" |
| Doorbell announcements | On | "Your mum is at the door" (when face recognised) or "Someone's at the door" |
| Voice commands | On | "Show me the front door", "Who's been here today?" |
| Two-way talk relay | On | "Tell them I'll be two minutes" — speaks through doorbell |

#### Welcome Home Briefing

When face recognition detects the creator or primary user arriving home (identified via doorbell or front-facing camera), the assistant triggers a personalised welcome home message and briefing. This is configurable and can be toggled on/off.

**Behaviour:**

- Face recognition identifies the user approaching the front door or driveway
- The assistant greets the user by name via the nearest speaker or the doorbell: "Welcome home, Toby"
- Delivers a brief summary of what happened while they were out:
  - Visitors — "Your mum stopped by at 2pm and left after about an hour"
  - Deliveries — "A package was delivered at 3:15pm, it's by the front door"
  - Incidents — "An unknown person was in the side passage at 4pm, I've saved the footage"
  - Household — "Your partner got home at 5pm"
  - Other skills can contribute to the welcome briefing (e.g. "You have 3 new emails" from the email skill, "Your 7pm reminder is in 30 minutes" from the reminders skill)
- If nothing notable happened: "Welcome home, Toby. All quiet while you were out."
- Briefing length is proportional to what happened — a quick trip to the shops gets a one-liner; a full day out gets a fuller summary
- Cooldown period (configurable, default 30 minutes) prevents repeated welcome messages if the user steps in and out quickly

**Configuration:**

| Setting | Default | Description |
|---|---|---|
| Welcome home enabled | On | Toggle the feature entirely |
| Include camera summary | On | Summarise camera events while away |
| Include other skills | On | Allow email, reminders, calendar etc. to contribute |
| Cooldown period | 30 minutes | Minimum gap between welcome messages |
| Delivery method | Nearest speaker | Where the welcome message plays (nearest speaker, doorbell, all speakers) |

#### Morning Briefing Integration

If the daily briefing skill (37.8) is configured, the camera skill contributes an overnight/previous-day summary:

- Notable events from the previous day and overnight
- Package deliveries
- Known person arrivals and departures
- Any patterns flagged since the last briefing
- Any footage the assistant has proactively saved

Example: "Overnight: a package was delivered at 4pm yesterday, your partner got home at 11:30pm, and a fox was in the back garden at 2am. Nothing unusual."

#### Catch-Up on Missed Events

If the assistant restarts or goes offline temporarily, on reconnection it:

1. Queries the camera system's event log for all events since the last processed timestamp
2. Runs each event through the priority engine retroactively
3. Flags anything that would have been urgent or notable
4. Reports a summary: "I was offline for 23 minutes. During that time: 2 person detections on the front camera (both your partner), 1 vehicle detection on the driveway (your car). Nothing unusual."

#### Privacy and Guest Handling

**Known people:** Family and friends registered in the face recognition system are tracked and their data retained indefinitely. The assistant recognises them by name and adjusts priority accordingly.

**Guests:** Treated as normal detections. The assistant flags unusual behaviour (e.g. a known guest arriving when everyone is out) but does not build persistent profiles for one-time visitors unless explicitly told to.

**Unknown people:** Re-identification profiles and detection data are retained for a **configurable period** (default 1 month), then auto-pruned. The user can extend retention on specific unknown person profiles.

**Neighbours and public areas:** Cameras may capture pavement and road areas. These zones should be configured as low-priority in the zone settings. The assistant does not build profiles on routine passersby. However, it does monitor for incidents (accidents, break-ins at neighbouring properties) and alerts urgently if detected.

**Emergency monitoring:** If the assistant detects what appears to be a crime or emergency in the camera's field of view (including on a neighbour's property or on the road), it alerts urgently so the user can call emergency services. Associated footage is automatically protected from deletion.

**Data deletion:** A specific person's face data, re-identification profile, and associated events can be deleted on request to comply with potential subject access requests under UK GDPR.

#### Skill Configuration

Configuration is split between the camera system and the assistant:

**Configured in the camera system (Protect / Frigate):**

- Camera names and positions
- Detection zones (boundaries and names)
- Recording quality and schedule
- RTSP/stream settings

**Configured in the assistant:**

- Priority rules per zone (which zones are high/low priority)
- Known people (face recognition training images and names)
- Context rules (what constitutes "unusual" for each time/status combination)
- Notification routing preferences (which urgency levels go to which devices)
- Retention periods (event log, unknown person data)
- Voice feature toggles
- Morning briefing inclusion
- Pattern detection sensitivity
- Trusted people list (who gets pattern alerts — creator only by default)

#### Approximate Hardware Costs

**Option A — UniFi Protect (prices ex VAT from UK Ubiquiti Store, December 2026):**

| Item | Qty | Unit Price | Total |
|---|---|---|---|
| Dream Machine SE | 1 | £395 | £395 |
| G6 Turret | 4 | £159 | £636 |
| G4 Doorbell Pro | 1 | ~£200 | ~£200 |
| U7 Pro Access Point | 1 | £140 | £140 |
| Switch Ultra 60W | 1 | £109 | £109 |
| AI Key | 1 | £635 | £635 |
| Surveillance HDD (4TB) | 1 | ~£142 | ~£142 |
| **Total (ex VAT)** | | | **~£2,257** |
| **Total (inc VAT at 20%)** | | | **~£2,708** |

Additional capabilities included: VLANs, advanced firewall, IDS/IPS (3.5 Gbps), WiFi 7 access point, person re-identification, natural language search, speech transcription.

**Option B — Reolink + Frigate (approximate UK prices inc VAT, December 2026):**

| Item | Qty | Unit Price | Total |
|---|---|---|---|
| Reolink RLC-833A 4K Turret | 4 | ~£100 | ~£400 |
| Reolink Video Doorbell PoE | 1 | ~£100 | ~£100 |
| Reolink RLN8-410 8CH PoE NVR (2TB) | 1 | ~£220 | ~£220 |
| Mini PC (Intel N100, 8GB, 256GB) | 1 | ~£200 | ~£200 |
| Hailo-8L AI accelerator (optional) | 1 | ~£60 | ~£60 |
| **Total (inc VAT)** | | | **~£980** |

Additional capabilities included: Frigate Semantic Search (natural language queries), Frigate GenAI (VLM event descriptions via local Ollama), face recognition, LPR, person re-ID (DeepFrigate fork). Does not include VLANs, firewall, or WiFi access point (uses existing ISP router).

**Optional for both options:**

- Garage camera (additional ~£159-210 depending on option)
- Second WiFi access point for larger homes (Option A only, ~£140)
- NAS for evidence backup storage (user may already have one planned)

---

### 37.17 Routine Learning via Observation

**Depends on:** Phase 6 (proactive behaviour), Phase 9 (smart home control if routines involve smart home devices)

Instead of the user manually building routines (custom routines skill, #13), the assistant watches daily patterns over time and suggests them organically.

**Behaviour:**

- The assistant tracks recurring patterns across skills and time: lights dimmed at the same time each evening, music played during the same activity, the same sequence of actions each morning
- After detecting a consistent pattern (minimum threshold: same behaviour on 5+ occasions over 2+ weeks), the assistant proposes it: "I've noticed you dim the lights and put on lo-fi music at 9pm on weeknights — want me to call that 'focus time' and do it automatically?"
- If the user agrees, the routine is saved and activated
- If the user declines, the assistant does not suggest the same pattern again
- Learned routines appear in the custom routines settings alongside manually created ones — no distinction in how they're managed

**Rate controls:**

- Maximum 1 routine suggestion per week (avoid nagging)
- Minimum 5 occurrences before suggesting
- Pattern must span at least 2 weeks to filter out temporary habits

---

### 37.18 Medication and Health Reminders

**Depends on:** Phase 5 (external APIs), Phase 6 (proactive behaviour)

**⚠ To be explored as an option.** A dedicated health skill that goes beyond generic timers/reminders with health-specific features.

**Potential features:**

- Recurring medication schedules (e.g. twice daily, with food, specific times)
- Missed dose alerts with escalating urgency
- Medication context ("take with food", "don't take with grapefruit juice")
- Symptom tracking via voice ("Journal: headache this morning")
- Appointment follow-up reminders ("Your GP appointment is in 3 days — anything you want to discuss?")
- Refill reminders based on supply tracking

**Privacy considerations:** Health data is highly sensitive. All health data stays local (per-assistant, never shared with siblings). The user must explicitly opt in to this skill. No health data is included in data exports unless specifically selected.

---

## 38. Required Documentation

Documentation that needs to be written alongside or after development. These are user-facing guides, wiki pages, and internal references that support the assistant's features and configuration.

| Topic | Description | When needed |
|---|---|---|
| Multi-device sync behaviour | Document last-write-wins behaviour, what syncs, what doesn't, and edge cases (e.g. simultaneous edits on different devices) | Phase 8 (multi-device) |
| Skill setup wiki guides | Per-skill guides for finding technical details (IMAP servers, API keys, OAuth setup) for users configuring skills | Phase 5 (APIs) |
| VeraCrypt USB setup guide | How to set up VeraCrypt, mount the encrypted volume, and configure the launcher for USB portable edition | Phase 1 (distribution) |
| Security camera hardware setup | Installation guide for both UniFi and Reolink + Frigate hardware options | Phase 5 (later skills) |
| Smart home security review | Dedicated review of security concerns for LLM-controlled smart home devices (locks, alarms, etc.) — scope, mitigations, permitted device categories | Before smart home skill implementation |
| Accessibility guidelines | WCAG AA compliance checklist for all UI surfaces (desktop, mobile, settings, hologram) | Phase 4 (desktop UI) |
