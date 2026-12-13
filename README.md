## Demo

> End-to-end execution in self-hosted **n8n**: channel discovery (`yt-dlp`) → async SupoClip clipping → Gemini Flash metadata + guardrails → live YouTube Shorts upload.

https://github.com/user-attachments/assets/4e36be42-bc97-4fe9-948d-2816e9e6fec9

> **Prefer a plug-and-play setup?**  
> The core workflow here is 100% free and MIT-licensed for developers. If you want to skip manual terminal setup, grab the **Turnkey Setup Kit** (1-click Windows/Mac launchers, automated YouTube OAuth refresh-token script, multi-channel + alert workflow upgrade, and a visual step-by-step PDF guide): **[Get the Setup Kit →](YOUR_PRODUCT_LINK_HERE)**  
> *(Note: Strictly for individual creators on their own channels per SupoClip's noncommercial license.)*

# Autonomous YouTube Shorts Pipeline (n8n + Agentic AI Workflow)

An open-source, zero-cost **n8n automation workflow** that orchestrates end-to-end YouTube Shorts production: autonomous channel discovery, stateful deduplication, asynchronous video clipping & retention editing, LLM-powered viral metadata generation with deterministic guardrails, and gated YouTube Data API v3 publishing.

> **Video Clipping Attribution:** The automated clipping, 9:16 reframing, and caption rendering step in this workflow uses [**SupoClip**](https://github.com/FujiwaraChoki/supoclip) ([supoclip.com](https://www.supoclip.com/)) via its self-hosted REST API. This repository is an independent n8n workflow project and is not affiliated with or endorsed by Shiori LLC.

---

## n8n Workflow Architecture

```mermaid
flowchart LR
    T["Manual / Schedule Trigger"] --> CFG["Campaign Config (Set)"]
    CFG --> PRE["Load State & Auth Preflight (Code)"]
    PRE --> DISC["Channel Video Discovery (Execute Command: yt-dlp)"]
    DISC --> PICK["Candidate Filtering & Selection (Code)"]
    PICK --> TASK["Dispatch Clipping Job (HTTP POST /tasks/)"]
    TASK --> WAIT["Wait 10s"]
    WAIT --> AUTH["Refresh HMAC / Bearer Auth (Code)"]
    AUTH --> POLL["Poll Job Status (HTTP GET /tasks/{id})"]
    POLL --> IF{"status == completed?"}
    IF -- "No" --> ERR{"error or cancelled?"}
    ERR -- "No" --> WAIT
    ERR -- "Yes" --> STOP["Stop & Report Error"]
    IF -- "Yes" --> META["LLM Metadata Generation (Gemini Flash)"]
    META --> GUARD["Schema & Shorts Guardrails (Code)"]
    GUARD --> UP{"Upload Enabled?"}
    UP -- "Yes" --> YT1["OAuth2 Token Refresh"] --> YT2["YouTube Resumable Upload Init"] --> STATE["Persist state.json (Code)"]
    UP -- "No" --> STATE
```

### What the n8n Pipeline Executes
1. **Trigger & Runtime Config (`Manual Trigger` / `Daily Schedule Trigger` → `Campaign Config`)**
   - Supports on-demand execution or daily scheduled runs, injecting channel targets, caption styles (`highlighter_swipe`), pause thresholds (`700ms`), and editorial prompt instructions from environment variables.
2. **Stateful Preflight & Auth Setup (`Load State & Preflight`)**
   - Reads `state.json` to maintain an idempotent list of previously processed `video_id`s and dynamically prepares either Bearer API key auth or time-stamped HMAC-SHA256 request signatures (`x-supoclip-user-id`, `x-supoclip-ts`, `x-supoclip-signature`).
3. **Autonomous Discovery & Selection (`Discover Channel Videos` → `Pick Unprocessed Video`)**
   - Executes `yt-dlp --flat-playlist --dump-single-json` locally, excludes Shorts/trailers and out-of-range durations (`< 180s` or `> 3600s`), filters out already-processed videos, and selects a fresh candidate.
4. **Asynchronous Clipping Orchestration (`Create SupoClip Task` → `Wait 10s` → `Refresh SupoClip Auth` → `Poll SupoClip Task`)**
   - Submits a 9:16 vertical highlight-clipping job to the SupoClip REST API (`POST /tasks/`) and runs a non-blocking `Wait` + `IF` polling loop with fresh HMAC token signing until the job reaches `completed` (or exits cleanly via `Stop & Report Error` on `error`/`cancelled`).
5. **Agentic Metadata Generation & Guardrails (`Generate Viral Metadata` → `Enforce Viral Shorts Rules`)**
   - Calls Google **Gemini Flash** (`responseMimeType: "application/json"`) to synthesize a curiosity-gap title, SEO description, hashtags, tags, and pinned comment.
   - Runs a deterministic JavaScript validation node (`onError: continueRegularOutput` fallback) that enforces YouTube Shorts constraints: `<= 52` char titles free of `#Shorts` clutter, deduplicated tags (`<= 15`), disclosure text, and safe fallback values if the LLM API is unconfigured or throttled.
6. **Gated Publishing & State Persistence (`Upload Enabled?` → `Refresh YouTube OAuth Token` → `Init YouTube Resumable Upload` → `Save State`)**
   - When `ENABLE_YOUTUBE_UPLOAD=true`, exchanges the OAuth2 refresh token for a short-lived access token and initializes a resumable upload session on YouTube Data API v3 (`videos.insert`, `private` by default).
   - Appends the completed `video_id` to `state.json` so subsequent runs never duplicate work.

---

## Tech Stack (100% Free Tier / Self-Hosted)

| Layer | Technology | Cost |
| :--- | :--- | :--- |
| **Workflow Orchestration** | Self-Hosted **n8n** (`npx n8n`) | **$0** |
| **Video Clipping API** | Self-Hosted [**SupoClip**](https://github.com/FujiwaraChoki/supoclip) | **$0** |
| **Channel Discovery** | `yt-dlp` CLI | **$0** |
| **AI Metadata Generation** | Google Gemini Flash (Free Tier) + Deterministic Fallback | **$0** |
| **Publishing API** | YouTube Data API v3 (OAuth2, 6 uploads/day free quota) | **$0** |

---

## Run Locally on Your Device

### Prerequisites
- **[Node.js 18+](https://nodejs.org/)** (to run self-hosted n8n via `npx`)
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp#installation)** installed on your system `PATH`
- A running self-hosted **[SupoClip](https://github.com/FujiwaraChoki/supoclip)** backend (default `http://127.0.0.1:8000`) for the video clipping step
- *(Optional)* Free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey)
- *(Optional)* Google Cloud OAuth2 credentials with **YouTube Data API v3** enabled for automated uploads

---

### 1. Clone the Repository & Configure Environment
```bash
git clone https://github.com/VatsalJoshi0/youtube-shorts-n8n-automation.git
cd youtube-shorts-n8n-automation
cp .env.example .env
```

Edit `.env` with your local values (`.env` is gitignored):
```env
TARGET_CHANNEL_URL="https://www.youtube.com/@ExampleChannel/videos"
SUPOCLIP_API_URL="http://127.0.0.1:8000"
SUPOCLIP_API_KEY="your_supoclip_api_key"
GOOGLE_API_KEY="your_free_gemini_api_key"
ENABLE_YOUTUBE_UPLOAD="false"
```
*(If using self-hosted SupoClip HMAC auth instead of an API key, set `SUPOCLIP_USER_ID` and `SUPOCLIP_AUTH_SECRET`.)*

---

### 2. Start Self-Hosted n8n Locally

n8n restricts shell execution, `$env` access, and Node built-ins by default. Start n8n with the runtime flags below so every node executes cleanly:

#### Windows (PowerShell)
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

#### macOS / Linux (Bash / Zsh)
```bash
set -a; source .env; set +a
NODES_EXCLUDE="[]" \
N8N_BLOCK_ENV_ACCESS_IN_NODE="false" \
NODE_FUNCTION_ALLOW_BUILTIN="fs,path,crypto" \
npx n8n
```

> **Security Note:** The startup flags above (`NODES_EXCLUDE="[]"`, `N8N_BLOCK_ENV_ACCESS_IN_NODE="false"`, and `NODE_FUNCTION_ALLOW_BUILTIN`) are intended for **local execution on `localhost:5678` only**. Never expose an n8n instance with these flags directly to the public internet without strict authentication and network isolation.

---

### 3. Import & Execute the Workflow
1. Open **`http://localhost:5678`** in your browser.
2. Click **Add Workflow** → **⋮** → **Import from File...** and select **`workflows/youtube-shorts-automation.json`**.
3. Click **Test workflow** on the **Manual Trigger** node to run the pipeline end-to-end.
4. *(Optional)* To enable YouTube publishing, add `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, and `YOUTUBE_REFRESH_TOKEN` to `.env`, set `ENABLE_YOUTUBE_UPLOAD="true"`, and restart n8n.

---

## Credits & Licensing

- **Workflow & Documentation**: Licensed under the [MIT License](./LICENSE).
- **Video Clipping Engine**: Powered by [**SupoClip**](https://github.com/FujiwaraChoki/supoclip) ([www.supoclip.com](https://www.supoclip.com/)) by Shiori LLC under the [SupoClip Noncommercial Source License v1.1](https://github.com/FujiwaraChoki/supoclip/blob/main/LICENSE) (free for noncommercial use and individual creators on their own channels; commercial/team/agency use requires permission from `support@supoclip.com`).
- **Content Rights**: Ensure you own or have authorization to process and publish any source videos targeted by this workflow.
