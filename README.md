# RBXV v3 — Roblox Video Streaming via `EditableImage` + Parallel Luau

Open-source video streaming system for Roblox Engine using **`EditableImage:WritePixelsBuffer`**, native **`Zstd` decompression (`EncodingService`)**, **Parallel Luau (`Actors`)**, and **16×16 Dirty-Block Skipping** — achieving **~60 FPS at 640×360 @ 24 fps** without paid `VideoFrame` assets.

---

## How It Works

1. **Encoder (`encode.mjs`):**
   - Converts any video (`.mp4`, `.mov`, `.mkv`, etc.) via `ffmpeg` to RGBA frames and encodes into **RBXV v3 (`RBXV_RGB565_BLOCK_XOR_ZSTD`)**:
     - **RGB565** (2 bytes/pixel, 50% less memory than RGBA).
     - **Temporal deadzone** to suppress compression shimmer/grain between frames.
     - **Delta-XOR** + **16×16 dirty-block mask** (unchanged 256-pixel blocks are skipped in O(1)).
     - **Zstd** per chunk + Base64 (`chunks/chunk_XXXX.zst.b64` + `manifest.json`).
2. **Roblox Server (`VideoStreamServer`):**
   - Fetches each chunk **once** via `HttpService` (with in-flight deduplication and LRU cache), Base64-decodes in native C++, and streams to clients over `RemoteEvent` with **512 KB sub-chunking**.
   - Keeps all players synchronized to the exact same frame via `workspace:GetServerTimeNow()`.
3. **Roblox Client (`VideoStreamClient` + 4 `VideoDecodeWorker` Actors):**
   - 4 parallel `Actor`s (`--!native --!optimize 2`) decompress Zstd chunks and decode their horizontal 16×16 block strips concurrently, updating `EditableImage` via `WritePixelsBuffer`.
4. **Synced Audio (`VideoAudio`):**
   - Keeps `Sound` aligned to the global video clock (auto-correcting drift > `0.15 s`).

---

## Using the Converter on Windows

### 1. Install Dependencies (PowerShell or CMD)
```powershell
winget install OpenJS.NodeJS.LTS
winget install Gyan.FFmpeg
winget install Facebook.Zstandard
```
*(Restart your terminal/Explorer after installing so `PATH` updates.)*

### 2. Extract and Launch the Web UI
1. Download and extract **`RBXV-Conversor.zip`** to any folder (e.g., `C:\RBXV-Conversor`).
2. Double-click **`iniciar.bat`** (or run `node server.mjs` in a terminal).
3. Your browser will open **`http://127.0.0.1:8765`** automatically.
4. Paste the full path to your video (e.g., `C:\Users\YourName\Videos\video.mp4`), pick a resolution (**480×270** or **640×360 @ 24 fps**), and click **Converter & Gerar Chunks**.
5. Output files are written to `stream_data/manifest.json` and `stream_data/chunks/`.

### CLI Conversion (Windows / Linux)
```bash
node encode.mjs "C:\path\to\video.mp4" "./stream_data" 640 360 24 8 6
```
Arguments: `<input_path> <output_dir> <width> <height> <fps> <chunk_frames> <deadzone>`

---

## Using the Converter on Linux

1. Make sure `node`, `ffmpeg`, and `zstd` are installed.
2. Run:
   ```bash
   chmod +x iniciar.sh
   ./iniciar.sh
   ```

---

## Roblox Studio Setup (`MTHW_DBG.rbxl`)

1. Open **`MTHW_DBG.rbxl`** in Roblox Studio.
2. Go to **Home → Game Settings → Security**:
   - Enable **Allow HTTP Requests**
   - Enable **Allow Mesh / Image APIs** (required for `EditableImage`)
3. Open **`ReplicatedStorage.VideoStreamConfig`** and set `BaseUrl`:

   - **Local Studio testing (using the converter's local server):**
     ```lua
     BaseUrl = "http://127.0.0.1:8765",
     Headers = {},
     ```
   - **Pre-hosted videos in this repository (`raw.githubusercontent.com`):**
     ```lua
     BaseUrl = "https://raw.githubusercontent.com/twepro823-beep/rbxv-stream-demo/main/videos/kid-cudi-day-n-nite",
     Headers = {},
     ```
     *(Or `.../videos/ibWzjJinwdK0aTT`)*
   - **Hosting your own video on GitHub:** create a public repository, push `manifest.json` and `chunks/` (or under `videos/your-video/`), and point `BaseUrl` to `https://raw.githubusercontent.com/<user>/<repo>/main/...`.

---

## Synced Audio (Optional)

In `VideoStreamConfig`:
```lua
AudioId = "rbxasset://sounds/your_audio.ogg", -- or "rbxassetid://YOUR_ID" for published games
AudioVolume = 0.7,
```
- **Local Studio testing (`rbxasset://`):** Roblox `Sound` supports `.ogg` and `.mp3` (not `.m4a`). Convert with:
  ```bash
  ffmpeg -i audio.m4a -c:a libvorbis -q:a 6 your_audio.ogg
  ```
  and place it in your Roblox Studio version's `content/sounds/` folder (on Windows: `%LOCALAPPDATA%\Roblox\Versions\<version>\content\sounds\`).
- **Published games:** upload the audio to the Creator Store and use `rbxassetid://<id>`.
