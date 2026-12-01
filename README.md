# Live Transcriber

A **local desktop application** for live transcription of a single speaker
(sermon, lecture, presentation). Audio is streamed to either **Deepgram** or
**OpenAI** in real time; the transcript is displayed immediately and saved
locally as `.txt` and `.srt`. No audio is ever saved to disk.

---

## Architecture

```
Audio Input (sounddevice)
        │  PCM mono 16-bit 16 kHz
        ▼
 TranscriptionWorker (QThread)
        │  raw bytes
        ▼
  Selected Engine (WebSocket)
  ┌─────┴────────┐
  Deepgram     OpenAI
  └─────┬────────┘
        │  TranscriptSegment (normalised)
        ▼
  MainWindow (Qt main thread)
     ├── TranscriptManager       → live display + TXT/SRT on save
     ├── TranscriptContextBuffer → rolling 20-second context window
     │        │
     │        ▼  (when candidate detected)
     │   BibleResolverWorker     → debounce → background LLM call
     │        │  list[BibleReference]
     │        ▼
     │   ReferenceHistory        → session history, deduplication
     │        │
     │        ▼
     │   Bible panel (history list + verse display)
     └── WebOutputServer         → HTTP + WebSocket → browser overlay
```

Key modules:

| Module | Responsibility |
|---|---|
| `audio/capture.py` | sounddevice stream → byte queue |
| `transcription/engine.py` | Abstract `TranscriptionEngine` interface |
| `transcription/deepgram_engine.py` | Deepgram WebSocket implementation |
| `transcription/openai_engine.py` | OpenAI Realtime API (`gpt-live-transcribe`) |
| `transcription/__init__.py` | `create_engine(provider)` factory |
| `transcript/models.py` | `TranscriptSegment`, `BibleReference` dataclasses |
| `transcript/manager.py` | In-memory segment store |
| `transcript/srt.py` | SRT generation |
| `bible/parser.py` | 66-book dictionary + alias/spoken-form resolution |
| `bible/detector.py` | Regex candidate detector + `detect_all()` fallback |
| `bible/context.py` | `TranscriptContextBuffer` (rolling window), `ReferenceHistory` |
| `bible/resolver.py` | LLM resolver (`gpt-4o-mini`), `BibleResolverWorker` (Qt async) |
| `bible/config.py` | Environment-variable configuration for the Bible system |
| `bible/KJV/bible.json` | Complete KJV Bible (public domain) |
| `web/server.py` | aiohttp HTTP + WebSocket server for browser overlay |
| `web/static/` | Output page HTML/CSS/JS (lower-third + full-transcript modes) |
| `ui/main_window.py` | PySide6 single-window UI |
| `main.py` | Entry point, `.env` loading, logging setup |

---

## Requirements

- **Python 3.12+**
- A **Deepgram account** (free tier) and/or an **OpenAI account** with
  Realtime API access
- A working **audio input device** (built-in mic is fine for testing)
- **PortAudio** (required by sounddevice)

---

## Windows Setup

> **Two double-clicks** is all a Windows user needs after downloading the project.

### 1. Install Python 3.12 or newer

Download from **<https://www.python.org/downloads/>**

During installation, tick **"Add Python to PATH"** (or "Add python.exe to PATH").

Verify the install:
```
py --version
```

### 2. Run setup

Double-click **`setup.bat`** in the project folder.

Setup will:
- Check that Python 3.12+ is available
- Create a `.venv` virtual environment (only on first run)
- Install all Python dependencies
- Verify that audio (sounddevice / PortAudio) works
- Create `.env` from the template (only if `.env` does not already exist)
- Create `logs\` and `sessions\` directories

> **PortAudio**: `sounddevice` bundles the PortAudio DLLs for Windows inside
> the Python package. You do **not** need to install PortAudio separately.

### 3. Configure API keys

Open **`.env`** (any text editor) and enter your key(s):

```
DEEPGRAM_API_KEY=your_deepgram_key_here
OPENAI_API_KEY=your_openai_key_here
```

You only need to set the key for the provider you plan to use.

### 4. Start the application

Double-click **`run.bat`**.

The application window opens. The console window stays open alongside it —
it shows log output and any error messages.

---

## Setup (macOS / Linux)

### 1 — Install Python 3.12+

macOS (Homebrew):
```bash
brew install python@3.12
```

Windows: download from <https://python.org>.

### 2 — Install PortAudio (macOS / Linux)

```bash
# macOS
brew install portaudio

# Ubuntu / Debian
sudo apt-get install portaudio19-dev python3-dev
```

### 3 — Create a virtual environment

```bash
cd live-transcribe
python3.12 -m venv .venv
source .venv/bin/activate      # macOS / Linux
```

### 4 — Install dependencies

```bash
pip install -r requirements.txt
```

### 5 — Configure environment

Copy the template and fill in your values:

```bash
cp .env.template .env
```

Then edit `.env`:

```dotenv
# Required for Deepgram engine
DEEPGRAM_API_KEY=your_deepgram_key

# Required for OpenAI engine and/or Bible LLM resolver
OPENAI_API_KEY=your_openai_key
```

`.env` is git-ignored and never committed. You only need to set the key(s)
for the provider(s) you plan to use. The app shows a warning banner if the
selected provider's key is missing.

> Shell exports always take priority over `.env`. If `OPENAI_API_KEY` is
> already in your environment, `.env` will not overwrite it.

---

## Running the application

**Windows:** double-click `run.bat`

**macOS / Linux:**
```bash
python main.py
```

Logs are written to `logs/live_transcriber.log` (rotating, 5 MB × 3 files)
and echoed to stderr. Set `LOG_LEVEL=DEBUG` in `.env` for verbose output.

---

## Using the application

### Selecting an audio input

1. The **Audio Input** dropdown lists all detected input devices.
2. Select the device you want to use (e.g. "Built-in Microphone").
3. Click **↺ Refresh** if you plugged in a device after launch.

### Selecting a transcription engine

In the **Session** panel, use the **Transcription engine** dropdown to choose:

- **Deepgram** — requires `DEEPGRAM_API_KEY`
- **OpenAI** — requires `OPENAI_API_KEY`

The status badge always shows the active provider:

```
● Live  [Deepgram]
● Live  [OpenAI]
```

The engine selector is **locked** while a session is active.
Stop the session before switching providers.

### Starting a session

1. Select your **Transcription engine**.
2. Type a **Session name** (used for the saved file names).
3. Click **Start**.
4. The status badge changes: *Connecting → Live*.
5. Speak — transcript appears in real time.
   - **Grey italic** text = current unfinished interim segment.
   - **White** text = finalised transcript.

### Pausing and resuming

Click **Pause** to mute the microphone temporarily.
Click **Resume** to continue.

### Stopping a session

Click **Stop**. This disconnects from the provider and stops audio capture.

### Saving the transcript

After stopping, click **Save Transcript** and choose a folder.
Two files are written:

```
<session-name>.txt   — readable plain text
<session-name>.srt   — subtitle file with timestamps
```

---

## Provider differences

| Feature | Deepgram | OpenAI |
|---|---|---|
| Model | nova-2 | gpt-live-transcribe |
| Interim results | Yes (word-level) | Yes (delta events) |
| Final results | Yes | Yes |
| Timestamps | Per-word from API | Wall-clock (monotonic) |
| Bible references | Works | Works |
| Web output | Works | Works |
| SRT | Works | Works (approx. timestamps) |

OpenAI timestamps in the SRT are derived from wall-clock time because the
Realtime API does not return per-word timestamps. The segments are still
time-ordered and accurate to within the VAD silence window (~500 ms).

---

## Bible reference detection

When the transcript contains a Bible reference, the **Scripture** panel
updates automatically. Detection uses a hybrid approach:

```
Finalised transcript segment
         ↓
 TranscriptContextBuffer     rolling 20-second window
         ↓
 is_candidate()              quick local check (book names + keywords)
         ↓  (if candidate)
 BibleResolverWorker         debounce (800 ms) → background LLM call
         ↓
 gpt-4o-mini                 structured JSON response
         ↓
 ReferenceHistory             dedup + upgrade (chapter-only → verse-specific)
         ↓
 Scripture panel + verse text + web overlay broadcast
```

The LLM **never blocks transcription** — it runs in a background thread pool.
If the LLM is unavailable or fails, the local regex detector (`detect_all()`)
is used as a fallback.

### Manual reference lookup

Type any reference directly into the **Reference** field at the top of the
Scripture panel and press **Enter** (or click **Display**). The reference is
parsed locally, added to the session history, and broadcast to the web overlay
immediately — no transcription required.

### Verse-pair navigator

When a ranged reference is detected or entered (e.g. *Romans 8:1–17*), the
overlay and control panel start on the **first 2-verse pair** (*Romans
8:1–2*) rather than dumping the whole passage at once. The panel also shows
a row of clickable 2-verse chunk buttons for the rest of the range (*Romans
8:1–2*, *Romans 8:3–4*, …) so the operator can step through them manually to
keep the overlay in sync with the reader, without changing the session
history or the detected reference.

Book-and-chapter-only references (e.g. *Psalm 23*, no verse spoken/entered)
are handled the same way: the full chapter is loaded from the local KJV data
and paginated into the same 2-verse chunks, so long chapters (Psalm 119,
etc.) get the same click-through navigation instead of showing nothing or
dumping the entire chapter at once. The displayed reference label still
reads the plain chapter reference (e.g. *Psalm 23*); only the verse text
shown at any moment is scoped to the current chunk.

### Supported reference forms

```
John 3:16                          John chapter 3 verse 16
Romans 8:1-4                       Romans chapter 8 verses 1 through 4
Psalm 23                           First Corinthians chapter 13
1 Corinthians 13:4-7               John 3:16, 17, 18, and 19
Matthew 5:3-12
```

### Reference history panel

All detected references accumulate in a **session history list** (newest
first). Click any entry to display its Bible passage without changing the
history.

### Configuration

All Bible resolver settings can be overridden in `.env`:

| Variable | Default | Description |
|---|---|---|
| `BIBLE_LLM_ENABLED` | `true` | Set to `false` to use local regex only |
| `BIBLE_LLM_MODEL` | `gpt-4o-mini` | OpenAI model for reference extraction |
| `BIBLE_REFERENCE_CONFIDENCE_THRESHOLD` | `0.85` | Minimum confidence to accept a reference |
| `BIBLE_CONTEXT_SECONDS` | `20.0` | Rolling context window (seconds) |
| `BIBLE_DEBOUNCE_MS` | `800` | Delay before sending candidate to LLM (ms) |

### Bible text

The complete KJV Bible (`bible/KJV/bible.json`) is used for verse lookup.
KJV text is in the public domain. The code is structured so that a different
translation can be dropped in by replacing the JSON file.

---

## Web output

A local HTTP + WebSocket server runs on `http://localhost:8765` and provides
a browser overlay suitable for OBS, Wirecast, or any browser-source input.

Three modes are available (shown as clickable URLs in the left panel):

| URL | Mode |
|---|---|
| `http://localhost:8765` | **Lower-third** — last paragraph of transcript + current Scripture, bottom-anchored |
| `http://localhost:8765?full=true` | **Full transcript** — scrolling complete transcript |
| `http://localhost:8765?bible=true` | **Bible-only** — current Scripture verse only; transcript ignored |

All modes use a 10:2 aspect ratio slot anchored to the bottom of the
viewport. Text expands upward as needed. The Bible verse overlay takes
full precedence over the subtitle in lower-third mode.

**Scripture styling** is deliberately distinct from the subtitle so a
detected verse visually announces itself rather than just swapping text.
Five styles are available, switchable live from the **Bible style** buttons
on the [control panel](#web-control-panel) (canonical state:
`display.bible_style`, applied instantly to every connected output page —
no page refresh needed):

- **Gold** (default) — a warm gold reference badge (with a small ✦ mark), a
  large decorative quotation mark, a gold accent bar beside the verse text,
  and a brief "pop" entrance animation (scale + fade) that replays every
  time a new reference or verse-pair chunk is displayed. In Bible-only mode
  the verse sits in its own card with a soft gradient gold border and glow.
- **Classic** — the plain, transparent style used before the gold redesign
  (soft blue reference text, no badge/card chrome, no animation) for anyone
  who prefers a minimal look.
- **Royal** — Gold's badge, card and animation in deep indigo and lavender.
- **Modern** — clean sans-serif text with a flat teal badge and accent bar,
  and no quotation mark.
- **Parchment** — dark serif text on a light cream card, in both the
  lower-third and Bible-only layouts.

- **Christmas** — Gold's structure with a crimson badge (snowflake mark) and
  accent on an evergreen card.
All styles remain bottom-anchored, per the rest of the overlay, and respect
`prefers-reduced-motion` (the pop animation is skipped either way).

The page auto-reconnects if the app is restarted. The current Scripture
display updates whenever the operator selects a reference in the Scripture
panel.

---

## Web Control Panel

A control page is available at:

```text
http://localhost:8765/control
```

(use the computer's LAN IP instead of `localhost` to control the app from a
phone or tablet on the same network — e.g. `http://192.168.1.23:8765/control`,
or to embed it as a custom browser dock in OBS running on the same or a
different machine). It is also listed, with **Copy** and **Open** buttons, as "Control panel"
in the **Web Output** panel of the main window.

**Designed to be embedded as an OBS "Custom Browser Dock"** (`View →
Docks → Custom Browser Docks…`, using the `/control` URL above), sitting
alongside OBS's own panels so the operator can run the service without
leaving OBS or touching the PySide6 window. The layout is compact and
mouse/keyboard-oriented by default (small buttons, hover states, no wasted
padding) to fit comfortably in a narrow dock; a `pointer: coarse` media
query automatically restores larger touch targets when the page happens to
be opened on an actual phone or tablet, so opening it directly from a mobile
browser still works well.

The control panel lets an operator run the service without touching the
PySide6 window:

- **Pause / Resume transcription** — uses the same pause/resume mechanism as
  the desktop UI; the engine is never stopped or recreated.
- **Bible reference history** — shows the same `ReferenceHistory` used by the
  desktop app's Scripture panel (no separate history is kept for the web).
  Tapping a past reference makes it the current Scripture, exactly as
  clicking it in the desktop app would.
- **Hide / Show Bible** — toggles whether the Bible passage is shown on the
  output page. This does *not* clear the current reference: hiding and then
  showing again restores the same passage.
- **Display mode** — toggle between **Subtitles + Bible** and **Bible only**
  on the output page. This only changes what is rendered; it never pauses
  transcription, disables Bible detection, or affects `?bible=true`, which
  remains a hard per-browser override for a dedicated OBS scene.
- **Bible style** — buttons to switch the output page's verse styling
  between **Gold** (the default), **Classic**, **Royal**, **Modern**,
  **Parchment** and **Christmas**. Purely an appearance setting;
  never touches the current reference, transcription, or Bible detection.
  See [Web output](#web-output) for what each style looks like.
- **Verse-pair navigator** — when the current reference spans more than two
  verses, the panel shows the same 2-verse chunks as the desktop app's
  navigator, so the operator can tap along pair-by-pair as the reader reads
  a long passage, from a phone. Tapping a pair updates the output page
  immediately without changing the reference history or selection.
- **Manual reference entry** — a text field (mirroring the desktop app's
  manual lookup) lets the operator type any reference (e.g. `Romans 8:1-4`)
  and display it directly, without waiting for it to be spoken. Parsed with
  the same local detector used everywhere else in the app; an unparseable
  entry shows an inline error and leaves the current state unchanged.

All state shown in the control panel — and on the output page — comes from
one canonical application state owned by the main window and broadcast over
the existing WebSocket connection. A change made from a phone (pause, select
reference, hide Bible, switch mode) is applied to the real application state
and immediately reflected in the desktop UI, the output page, and every other
connected control-panel tab. Browsers never decide state on their own; every
control action is validated and applied server-side, and invalid commands
(e.g. selecting a reference that isn't in the history, or an unknown display
mode) are rejected without changing anything.

The control panel requires no login — like the rest of the app, it is meant
for use on a trusted local network only.

---

## Logging

Logs are written to `logs/live_transcriber.log`:

- Rotating file: 5 MB per file, 3 backups kept (15 MB ceiling)
- Also echoed to stderr during development
- Format: `2026-08-29 09:52:58  INFO  bible.resolver  LLM resolved Romans 8:1-4`

Set `LOG_LEVEL=DEBUG` in `.env` to enable verbose output from all modules.

---

## Running automated tests

```bash
pytest tests/ -v
```

176 tests covering:

- Bible reference parsing (written + spoken forms, ranges, rapid-fire)
- `is_candidate()` gate and `_parse_response()` normalisation
- LLM resolver with mocked OpenAI responses (all reference types)
- Cross-segment context and continuation
- `ReferenceHistory` deduplication and upgrade
- SRT timestamp formatting and file generation
- `TranscriptManager` state management
- Engine interface conformance (Deepgram + OpenAI)
- Provider factory
- OpenAI event handling (interim, final, errors)
- Missing API key error paths
- Web server broadcast and init state
- Web Control Panel: pause/resume, reference selection (valid/invalid),
  hide/show Bible, display-mode switching, Bible style switching
  (valid/invalid), verse-pair navigator, manual reference entry, canonical
  state broadcast, and multi-client synchronization
- Full-chapter verse lookup (`lookup_chapter_verses`) for book+chapter-only
  references

Audio capture and live API calls require a microphone and API key and are
validated manually.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "No input devices found" | Check system audio settings; click ↺ Refresh |
| Status stays "Connecting" | Check your internet connection and API key in `.env` |
| Warning banner at startup | Add the missing API key to `.env` |
| OpenAI auth failed | Verify your key has Realtime API access at platform.openai.com |
| Bible references not detected | Check `OPENAI_API_KEY` is set; try `BIBLE_LLM_ENABLED=false` to test fallback |
| Bible LLM resolver slow | Normal — LLM call is async; transcription is never blocked |
| App freezes on Start (macOS) | Make sure PortAudio is installed (`brew install portaudio`) |
| Garbled / no transcript | Speak closer to the mic; check the level meter shows activity |
| SRT timestamps off | OpenAI uses wall-clock times; Deepgram provides per-word API times |
| Web overlay not updating | Confirm the app is running; the page auto-reconnects after ~3 s |

---

## Windows troubleshooting

### Python not found

Open Command Prompt and run:
```
py --version
```
or:
```
python --version
```

If neither is found, Python is not installed or not on PATH.
Download from <https://www.python.org/downloads/> and tick **"Add Python to PATH"** during installation.

### Python version too old

`setup.bat` requires Python 3.12 or newer. If an older version is installed,
download a newer one from <https://www.python.org/downloads/>. Multiple Python
versions can coexist on Windows — the `py` launcher picks the right one.

### Dependency installation failed

Run `setup.bat` from a **Command Prompt** (not by double-clicking) so you can
scroll up to see the full error:

```
cd C:\path\to\live-transcribe
setup.bat
```

The error message will usually identify the failing package.

### No audio devices

1. Check that Windows has granted microphone access:
   **Settings → Privacy & Security → Microphone** — ensure apps can access the microphone.
2. Check **Sound Settings → Input** — confirm a microphone is listed and not disabled.
3. Click the ↺ Refresh button in the app after connecting a device.

### Audio capture fails (sounddevice error)

`sounddevice` bundles PortAudio DLLs for Windows — no separate install is needed.
If you see a PortAudio error, the **Microsoft Visual C++ Redistributable** may be missing.
Download and install it from:
<https://aka.ms/vs/17/release/vc_redist.x64.exe>

### API key missing / warning banner

Open `.env` in Notepad and add your key:
```
DEEPGRAM_API_KEY=your_key_here
```
or:
```
OPENAI_API_KEY=your_key_here
```
Save the file, then restart the application.

### Application won't start / crashes immediately

Run from Command Prompt to see the full error output:
```
cd C:\path\to\live-transcribe
run.bat
```
Or double-click **`run_debug.bat`** — it sets `LOG_LEVEL=DEBUG` and keeps the
console open so the full error is visible.

### `.venv` missing when running `run.bat`

Run `setup.bat` first. The application cannot start without the virtual environment.

---

## Known limitations

1. **English only** — The transcription model is fixed to `nova-2` (Deepgram)
   / `gpt-live-transcribe` (OpenAI).
2. **Single speaker** — Speaker diarization is not implemented.
3. **No reconnection** — If the WebSocket drops, stop and restart the session.
4. **No auto-save** — If the app crashes mid-session, unsaved transcript is
   lost.
5. **No auto-save** — If the app crashes mid-session, unsaved transcript is
   lost.
6. **OpenAI SRT timestamps** — Approximate (wall-clock relative); Deepgram
   provides more precise word-level timestamps.

---

## Suggestions for future versions

- Automatic WebSocket reconnection on disconnect.
- Auto-save in-progress transcript every 30 seconds.
- Language selection in the UI.
- Font size control in the transcript panel.
- Export to DOCX alongside TXT/SRT.
- Speaker diarization once provider support stabilises.
- Session history — list previously saved sessions in a sidebar.

---

## Project structure

```
live-transcribe/
├── main.py                     Entry point, .env loading, logging setup
├── requirements.txt
├── .env.template               Configuration template — copy to .env
├── setup.bat                   Windows: one-time setup (double-click)
├── run.bat                     Windows: launch the application
├── run_debug.bat               Windows: launch with LOG_LEVEL=DEBUG
├── README.md
├── audio/
│   └── capture.py              sounddevice audio capture
├── transcription/
│   ├── engine.py               Abstract TranscriptionEngine
│   ├── deepgram_engine.py      Deepgram WebSocket implementation
│   └── openai_engine.py        OpenAI Realtime API (gpt-live-transcribe)
├── transcript/
│   ├── models.py               TranscriptSegment, BibleReference dataclasses
│   ├── manager.py              In-memory segment store
│   └── srt.py                  SRT generation
├── bible/
│   ├── parser.py               66-book dictionary + alias resolution
│   ├── detector.py             Regex detector (candidate gate + fallback)
│   ├── context.py              TranscriptContextBuffer, ReferenceHistory
│   ├── resolver.py             LLM resolver + BibleResolverWorker (Qt async)
│   ├── config.py               Environment-variable configuration
│   └── KJV/bible.json          Complete KJV Bible (public domain)
├── web/
│   ├── server.py               aiohttp HTTP + WebSocket server (output + control API)
│   └── static/                 output.html, control.html, style.css, control.css, app.js, control.js
├── ui/
│   └── main_window.py          PySide6 single-window UI
├── logs/                       Rotating log files (git-ignored)
├── sessions/                   Default save location (git-ignored)
└── tests/
    ├── test_bible.py           Book parsing + basic detection
    ├── test_bible_context.py   Context buffer + history + detect_all
    ├── test_bible_resolver.py  LLM resolver (mocked), is_candidate, parse
    ├── test_engines.py         Engine interface + provider factory
    ├── test_srt.py             SRT generation
    ├── test_transcript.py      TranscriptManager
    ├── test_web.py             Web server
    └── test_control.py        Control panel API + canonical state sync
```

---

## License

This application and its source code are for personal use.
KJV text in `bible/KJV/bible.json` is in the public domain.
