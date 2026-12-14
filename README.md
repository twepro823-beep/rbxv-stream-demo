# RBXV v3 — Streaming de Vídeo no Roblox via `EditableImage` + Parallel Luau

Sistema open-source de streaming de vídeo para Roblox Engine usando **`EditableImage:WritePixelsBuffer`**, descompressão nativa **`Zstd` (`EncodingService`)**, **Parallel Luau (`Actors`)** e **Dirty-Block Skipping (16×16)** — atingindo **~60 FPS em 640×360 @ 24 fps** sem precisar de `VideoFrame` pago.

---

## Como funciona

1. **Encoder (`encode.mjs`):**
   - Converte qualquer vídeo (`.mp4`, `.mov`, `.mkv`, etc.) via `ffmpeg` para frames RGBA e codifica em **RBXV v3 (`RBXV_RGB565_BLOCK_XOR_ZSTD`)**:
     - **RGB565** (2 bytes/pixel, metade da RAM).
     - **Deadzone temporal** para eliminar ruído/granulação entre frames.
     - **Delta-XOR** + **máscara de blocos 16×16** (blocos sem mudança são pulados em O(1)).
     - **Zstd** por chunk + Base64 (`chunks/chunk_XXXX.zst.b64` + `manifest.json`).
2. **Servidor Roblox (`VideoStreamServer`):**
   - Busca cada chunk **uma única vez** via `HttpService` (com deduplicação e cache LRU), decodifica Base64 em C++ e envia aos clientes via `RemoteEvent` com **sub-chunking de 512 KB**.
   - Sincroniza todos os jogadores no mesmo instante usando `workspace:GetServerTimeNow()`.
3. **Cliente Roblox (`VideoStreamClient` + 4 `VideoDecodeWorker` Actors):**
   - 4 `Actor`s em paralelo (`--!native --!optimize 2`) descomprimem Zstd e decodificam suas faixas horizontais de blocos 16×16, atualizando o `EditableImage` com `WritePixelsBuffer`.
4. **Áudio Sincronizado (`VideoAudio`):**
   - Mantém o `Sound` alinhado ao relógio global do vídeo (corrigindo drift > `0.15 s`).

---

## Como usar o Conversor no Windows

### 1. Instalar dependências (PowerShell ou CMD)
```powershell
winget install OpenJS.NodeJS.LTS
winget install Gyan.FFmpeg
winget install Facebook.Zstandard
```
*(Após instalar, feche e abra o terminal/Explorer para atualizar o `PATH`.)*

### 2. Extrair e iniciar a Interface Web
1. Baixe e extraia **`RBXV-Conversor.zip`** em qualquer pasta (ex.: `C:\RBXV-Conversor`).
2. Dê duplo clique em **`iniciar.bat`** (ou rode `node server.mjs` no terminal).
3. O navegador abrirá **`http://127.0.0.1:8765`** automaticamente.
4. Cole o caminho completo do vídeo no Windows (ex.: `C:\Users\SeuNome\Videos\meu_video.mp4`), escolha a resolução (**480×270** ou **640×360 @ 24 fps**) e clique em **Converter & Gerar Chunks**.
5. Os arquivos serão gerados em `stream_data/manifest.json` e `stream_data/chunks/`.

### Conversão via linha de comando (Windows / Linux)
```bash
node encode.mjs "C:\caminho\video.mp4" "./stream_data" 640 360 24 8 6
```
Parâmetros: `<entrada> <pasta_saida> <largura> <altura> <fps> <frames_por_chunk> <deadzone>`

---

## Como usar no Linux

1. Garanta que `node`, `ffmpeg` e `zstd` estejam instalados.
2. Execute:
   ```bash
   chmod +x iniciar.sh
   ./iniciar.sh
   ```

---

## Como configurar no Roblox Studio (`MTHW_DBG.rbxl`)

1. Abra **`MTHW_DBG.rbxl`** no Roblox Studio.
2. Em **Home → Game Settings → Security**:
   - Ative **Allow HTTP Requests**
   - Ative **Allow Mesh / Image APIs** (obrigatório para `EditableImage`)
3. Abra **`ReplicatedStorage.VideoStreamConfig`** e ajuste `BaseUrl`:

   - **Teste local no Studio (usando o servidor do conversor):**
     ```lua
     BaseUrl = "http://127.0.0.1:8765",
     Headers = {},
     ```
   - **Usando vídeos já hospedados neste repositório (`raw.githubusercontent.com`):**
     ```lua
     BaseUrl = "https://raw.githubusercontent.com/twepro823-beep/rbxv-stream-demo/main/videos/kid-cudi-day-n-nite",
     Headers = {},
     ```
     *(Ou `.../videos/ibWzjJinwdK0aTT`)*
   - **Hospedando seu próprio vídeo no GitHub:** crie um repositório público, suba `manifest.json` e a pasta `chunks/` (ou dentro de `videos/nome-do-video/`) e aponte `BaseUrl` para `https://raw.githubusercontent.com/<usuario>/<repo>/main/...`.

---

## Áudio Sincronizado (Opcional)

No `VideoStreamConfig`:
```lua
AudioId = "rbxasset://sounds/seu_audio.ogg", -- ou "rbxassetid://SEU_ID" para jogo publicado
AudioVolume = 0.7,
```
- **Teste local no Studio (`rbxasset://`):** o Roblox `Sound` aceita `.ogg` e `.mp3` (não `.m4a`). Converta com:
  ```bash
  ffmpeg -i audio.m4a -c:a libvorbis -q:a 6 seu_audio.ogg
  ```
  e coloque na pasta `content/sounds/` da versão do Roblox Studio (no Windows: `%LOCALAPPDATA%\Roblox\Versions\<versao>\content\sounds\`).
- **Jogo publicado:** suba o áudio na Creator Store e use `rbxassetid://<id>`.
