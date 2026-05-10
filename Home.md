
# 🐉 HydraCast Documentation Wiki

Welcome to the HydraCast Wiki! This guide covers the architecture, configuration, and interface usage for managing your RTSP/HLS broadcast schedules.

## 📌 Table of Contents
1. [Core Concepts](#core-concepts)
2. [The Web Dashboard](#the-web-dashboard)
3. [The Terminal UI (TUI)](#the-terminal-ui-tui)
4. [Configuration (`streams.csv`)](#configuration)
5. [Playlists & One-Shot Events](#playlists--one-shot-events)

---

## Core Concepts
HydraCast acts as a smart bridge between **FFmpeg** (which reads, encodes, and pushes your media files) and **MediaMTX** (a lightweight RTSP/RTMP/HLS server). 
* **State Persistence**: HydraCast monitors the progress of FFmpeg. If FFmpeg crashes, HydraCast remembers the playback position and resumes the stream.
* **Hardware Efficiency**: Streams are configured with `ultrafast` zero-latency presets to minimize CPU usage. On Linux machines, HydraCast attempts to pin FFmpeg processes to specific CPU cores.

---

## The Web Dashboard
![HydraCast Web UI Dashboard](https://via.placeholder.com/800x450?text=Web+UI+Dashboard+Screenshot)

Accessible by default at `http://<your-ip>:8080`, the Web UI is the primary control center for HydraCast.

### Tabs & Functionality
* **Streams**: View live progress bars, FPS, and bitrates. You can start, stop, restart, or seamlessly seek through streams using the inline sliders.
* **Upload**: Drag-and-drop support for uploading media directly to the server (supports files up to 10 GB). You can also create subdirectories to organize media.
* **Library**: Browse existing `.mp4`, `.mkv`, `.ts`, and audio files. View durations, resolutions, and codecs.
* **Config**: A visual editor for your `streams.csv` file. Add new streams, assign ports, toggle HLS, and save without needing to use a text editor.
* **Scheduler**: Book "One-Shot" events to interrupt standard programming for special broadcasts.
* **Logs**: Real-time streaming logs with filtering for INFO, WARN, and ERROR levels.

---

## The Terminal UI (TUI)
![HydraCast Terminal UI](https://via.placeholder.com/800x400?text=Terminal+UI+Screenshot)

If you are SSH'd into a server or prefer the command line, HydraCast offers a gorgeous, highly responsive TUI powered by `rich`.

### TUI Hotkeys
| Key | Action |
| :--- | :--- |
| `↑` / `↓` / `1-9` | Select a stream row |
| `T` | Start selected stream |
| `S` | Stop selected stream |
| `R` | Restart selected stream |
| `A` / `X` | Start All / Stop All streams |
| `←` / `→` | Seek backwards/forwards by 10 seconds |
| `Shift` + `←` / `→` | Seek backwards/forwards by 60 seconds |
| `G` | Prompt to jump to a specific time (HH:MM:SS) |
| `L` | Hot-reload the `streams.csv` configuration |
| `U` | Export current stream URLs to a text file |
| `Q` or `ESC` | Safely shutdown HydraCast |

---

## Configuration

The core of HydraCast is the `streams.csv` file. While the Web UI is the easiest way to edit this, understanding the underlying syntax is helpful.

### Key Fields
* **`stream_name`**: The display name for the stream.
* **`port`**: The RTSP port (e.g., `8554`). HLS ports are automatically calculated as `port + 10000` (e.g., `18554`).
* **`files`**: Paths to your media. Multiple files are separated by semicolons (`;`). See the Playlists section below.
* **`weekdays`**: When the stream should run. Accepts `ALL`, `Weekdays`, `Weekends`, or pipe-separated days (`Mon|Wed|Fri`).
* **`stream_path`**: The URL path for RTSP (e.g., setting to `live` makes the URL `rtsp://IP:PORT/live`).
* **`video_bitrate` / `audio_bitrate`**: Target encoding bitrates (e.g., `2500k` and `128k`).

---

## Playlists & One-Shot Events

### Playlists and Offsets
You can string multiple files together in the `files` column. HydraCast also supports starting a file at a specific offset using the `@` symbol.
**Example:**
`/media/intro.mp4;/media/movie.mkv@00:15:30;/media/outro.mp4`
*This plays the intro, starts the movie 15 minutes and 30 seconds in, and finishes with the outro. If `shuffle` is true, these will play in a random order.*

### One-Shot Scheduler
Scheduled via the Web UI, One-Shot events pause the active stream at an exact datetime, play the specified file, and then execute a `post_action`:
1. **Resume**: Goes back to the normal playlist exactly where it left off.
2. **Stop**: Halts the stream entirely until manually restarted.
3. **Black**: Broadcasts a silent black screen (useful for padding dead air).

