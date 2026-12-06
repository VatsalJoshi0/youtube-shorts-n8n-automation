# Free Open-Source n8n YouTube Shorts Automation

A **100% free, self-hosted n8n workflow** that automates YouTube channel video discovery (`yt-dlp`), AI highlight clipping and dynamic word-by-word captions (via self-hosted **SupoClip**), viral Shorts metadata generation (Google **Gemini Flash** free tier), and optional **YouTube Data API v3** publishing—with zero paid n8n subscriptions and zero paid clipping/scraping APIs.

> **Powered by SupoClip.** [Original repository](https://github.com/FujiwaraChoki/supoclip) · [Official website](https://www.supoclip.com/)
>
> *Disclaimer: This is an independent, community-built n8n workflow template and is not an official product of or endorsed by Shiori LLC / SupoClip. You must self-host (or connect to) your own SupoClip backend separately.*

---

## Credits & License Compliance (Important)

- **Video Clipping Engine**: All AI highlight detection, 9:16 reframing, and retention captions are powered by [**SupoClip**](https://github.com/FujiwaraChoki/supoclip) by Shiori LLC ([supoclip.com](https://www.supoclip.com/)).
  - SupoClip is governed by the [SupoClip Noncommercial Source License v1.1](https://github.com/FujiwaraChoki/supoclip/blob/main/LICENSE), which is **free for noncommercial use and for Individual Creators** self-hosting on their own hardware for their own channels (including monetized channels and authorized clipping campaigns).
  - Agencies, teams, companies, and paid hosted services require written permission from Shiori LLC (`support@supoclip.com`).
- **This Workflow Template**: The n8n JSON workflow and documentation in this repository are licensed under the [MIT License](./LICENSE).
- **Content & Copyright Responsibility**: Always ensure you own or have explicit permission / campaign authorization to clip and upload any source videos you target.

---

## Zero-Cost Tech Stack

| Component | Tool / Service | Cost | Free Limits & Notes |
| :--- | :--- | :--- | :--- |
| **Workflow Engine** | Self-Hosted `n8n` (`npx n8n`) | **$0** | Open-source Community Edition (no n8n Cloud plan needed) |
| **Clipping & Captions** | Self-Hosted [SupoClip](https://github.com/FujiwaraChoki/supoclip) | **$0** | Runs locally via Docker (`9:16`, `highlighter_swipe`, pause/filler removal) |
| **Video Discovery** | `yt-dlp` | **$0** | Local CLI—no Apify or RapidAPI fees |
| **Transcription** | `youtube_captions` / local Whisper | **$0** | Built into SupoClip—no paid AssemblyAI key required |
| **Viral Metadata AI** | Google Gemini Flash (`GOOGLE_API_KEY`) | **$0** | Free tier via [Google AI Studio](https://aistudio.google.com/apikey) + deterministic fallback |
| **YouTube Publishing** | YouTube Data API v3 | **$0** | 10,000 quota units/day (~6 Shorts uploads/day free) |

---

## How the Workflow Works

```mermaid
flowchart LR
    T["Manual / Daily Trigger"] --> CFG["Campaign Config (Set)"]
    CFG --> PRE["Load State & Preflight (Code)"]
    PRE --> DISC["Discover Videos (yt-dlp)"]
    DISC --> PICK["Pick Unprocessed Video (Code)"]
    PICK --> TASK["Create SupoClip Task (POST /tasks/)"]
    TASK --> WAIT["Wait 10s"]
    WAIT --> AUTH["Refresh SupoClip Auth (HMAC/Bearer)"]
    AUTH --> POLL["Poll SupoClip Task (GET /tasks/{id})"]
    POLL --> IF{"status == completed?"}
    IF -- "No" --> ERR{"error / cancelled?"}
    ERR -- "No" --> WAIT
    ERR -- "Yes" --> STOP["Stop & Report Error"]
    IF -- "Yes" --> META["Generate Viral Metadata (Gemini Flash)"]
    META --> GUARD["Enforce Shorts Rules (Code)"]
    GUARD --> UP{"Upload Enabled?"}
    UP -- "Yes" --> YT1["Refresh OAuth Token"] --> YT2["Init YouTube Resumable Upload"] --> STATE["Save state.json"]
    UP -- "No" --> STATE
```

### Key Features Built Into the Nodes
- **Duplicate Prevention (`state.json`)**: Remembers every processed `video_id` so the same source video is never clipped twice.
- **Shorts Retention Settings**: Sends `workflow: "highlights"`, `output_format: "vertical"`, `caption_template: "highlighter_swipe"`, `pause_threshold_ms: 700`, `cut_long_pauses: true`, `remove_filler_words: true`, and `edit_style` FX (`sfx`, `music`, `zooms`, `transitions`, `censor: "bleep_bar"`, `grade: "punchy"`, `progress_bar`, `loop_ending`).
- **Viral Packaging Guardrails**: Enforces `<= 52` character curiosity-gap titles (free of `#Shorts` clutter), 3–5 hashtags, 10–15 deduplicated tags, disclosure text, and a `suggested_pinned_comment`. Falls back safely if `GOOGLE_API_KEY` is omitted or rate-limited.
- **HMAC & API Key Auth**: Supports both SupoClip `SUPOCLIP_API_KEY` (Bearer) and self-hosted `SUPOCLIP_USER_ID` + `SUPOCLIP_AUTH_SECRET` (auto-refreshed per poll).

---

## Step-by-Step: Run Locally on Your PC (Free)

### Prerequisites
Install these free tools on your Windows, macOS, or Linux PC:
1. **[Node.js 18+](https://nodejs.org/)** (includes `npx` to run n8n for free)
2. **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** (to run self-hosted SupoClip)
3. **[yt-dlp](https://github.com/yt-dlp/yt-dlp#installation)** available on your system `PATH`
   - Windows (`winget`): `winget install yt-dlp.yt-dlp`
   - macOS (`brew`): `brew install yt-dlp`
   - Linux (`pip`): `pip install -U yt-dlp`
4. **Free Gemini API Key** from [Google AI Studio](https://aistudio.google.com/apikey) *(optional—workflow still falls back cleanly without it)*

---

### Step 1: Start Self-Hosted SupoClip (Free Stack)

1. Clone the official SupoClip repository in a separate folder:
   ```bash
   git clone https://github.com/FujiwaraChoki/supoclip.git
   cd supoclip
   cp .env.example .env
   ```
2. Open SupoClip's `.env` and configure it for **zero-cost** operation:
   ```env
   GOOGLE_API_KEY=your_free_google_ai_studio_key
   LLM=google-gla:gemini-3-flash-preview
   YOUTUBE_DOWNLOAD_PROVIDER=yt_dlp
   TRANSCRIPTION_PROVIDER=youtube_captions
   APIFY_EXPENSIVE_FALLBACKS=false
   ```
3. Start SupoClip with Docker:
   ```bash
   docker compose up -d
   ```
4. Wait until `http://127.0.0.1:8000/docs` responds, then generate an API key in SupoClip (`http://localhost:3107/settings/api-keys`) **or** copy `BACKEND_AUTH_SECRET` from SupoClip's `.env` for HMAC auth.

---

### Step 2: Configure This n8n Project

1. Clone this repository and enter the project folder:
   ```bash
   git clone https://github.com/VatsalJoshi0/youtube-shorts-n8n-automation.git
   cd youtube-shorts-n8n-automation
   ```
2. Copy `.env.example` to `.env` and fill in your local values (`.env` is gitignored so your keys stay private):
   ```bash
   cp .env.example .env
   ```
3. Set at minimum:
   - `TARGET_CHANNEL_URL`: YouTube channel URL you are authorized to clip (e.g., `https://www.youtube.com/@ExampleChannel/videos`)
   - `SUPOCLIP_API_URL`: `http://127.0.0.1:8000`
   - `SUPOCLIP_API_KEY` *(or `SUPOCLIP_USER_ID` + `SUPOCLIP_AUTH_SECRET`)*
   - `GOOGLE_API_KEY`: Your free Gemini key

---

### Step 3: Launch Free Self-Hosted n8n on Your PC

> **Important:** Modern n8n disables `Execute Command`, `$env` access, and Node built-ins (`fs`, `path`, `crypto`) by default. Start n8n with the flags below so all workflow nodes work properly.

#### Option A — Windows (PowerShell)
Run this from the project folder (it loads `.env` into your session and starts n8n):
```powershell
Get-Content .env | ForEach-Object {
  if ($_ -match '^\s*([^#=]+?)\s*=\s*(.*)\s*$') {
    $name = $matches[1].Trim()
    $val = $matches[2].Trim().Trim('"')
    [Environment]::SetEnvironmentVariable($name, $val, "Process")
  }
}
$env:NODES_EXCLUDE = "[]"
$env:N8N_BLOCK_ENV_ACCESS_IN_NODE = "false"
$env:NODE_FUNCTION_ALLOW_BUILTIN = "fs,path,crypto"
npx n8n
```

#### Option B — macOS / Linux (Bash / Zsh)
```bash
set -a; source .env; set +a
NODES_EXCLUDE="[]" \
N8N_BLOCK_ENV_ACCESS_IN_NODE="false" \
NODE_FUNCTION_ALLOW_BUILTIN="fs,path,crypto" \
npx n8n
```

---

### Step 4: Import & Run the Workflow

1. Open **`http://localhost:5678`** in your browser (create your free local n8n owner account on first launch—this stays strictly on your PC).
2. Click **Add Workflow** → **⋮ (menu)** → **Import from File...** and select **`workflows/whop-shorts-automation.json`**.
3. Click **Test workflow** (or **Execute workflow**) on the **Manual Trigger** node.
4. Watch each node turn green left-to-right:
   - `Discover Channel Videos (yt-dlp)` fetches recent uploads.
   - `Pick Unprocessed Video` filters out Shorts/trailers and already-processed IDs.
   - `Create SupoClip Task` + `Poll SupoClip Task` renders the vertical Short in SupoClip.
   - `Generate Viral Metadata (Gemini Flash)` + `Enforce Viral Shorts Rules` builds the YouTube title, description, tags, and pinned comment.
   - `Save State (Deduplication)` writes the processed video ID to `state.json`.

---

### Step 5 (Optional): Enable YouTube Data API v3 Upload

1. In [Google Cloud Console](https://console.cloud.google.com/), create a free project, enable **YouTube Data API v3**, and create an **OAuth 2.0 Client ID** (Desktop App).
2. Obtain an OAuth refresh token with the `https://www.googleapis.com/auth/youtube.upload` scope and add `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, and `YOUTUBE_REFRESH_TOKEN` to `.env`.
3. Set `ENABLE_YOUTUBE_UPLOAD="true"` in `.env` and restart n8n.

> **Google OAuth Notes:**
> - **Private Upload Lock**: Unverified Google Cloud projects created after July 28, 2020 lock API uploads to `private` until you pass Google's free API Compliance Audit (or you can flip `Private -> Public` in YouTube Studio).
> - **7-Day Token Expiry**: If your OAuth Consent Screen stays in *Testing* mode, refresh tokens expire every 7 days. Publish the consent screen to *Production* (still $0) for your own account to avoid weekly re-auth.

---

## Troubleshooting

- **`Execute Command` node missing or blocked**: Ensure `NODES_EXCLUDE="[]"` is set before starting `npx n8n`.
- **`access to env vars denied`**: Ensure `N8N_BLOCK_ENV_ACCESS_IN_NODE="false"` is set before starting `npx n8n`.
- **`Cannot find module 'fs'` in Code node**: Ensure `NODE_FUNCTION_ALLOW_BUILTIN="fs,path,crypto"` is set.
- **SupoClip connection refused (`ECONNREFUSED 127.0.0.1:8000`)**: Confirm Docker Desktop is running and `docker compose ps` shows SupoClip's `backend` and `worker` healthy.
- **`No unprocessed source videos matched filter criteria`**: Either all recent videos are already in `state.json`, or the channel's recent videos are outside the `180s–3600s` filter in `Pick Unprocessed Video`.
