# A.I.A.M — Artificial Intelligence Assistant Manager for Football Manager 27

**Offline-First · Local GPU (LM Studio) or Optional Cloud API (BYOK) · Dual-Phase FM27 Tactical Workbench**  
*Developed by Craig Wells · [Dunwell Software](https://www.dunwellsoftware.com)*

A.I.A.M is a locally hosted Windows companion application for **Football Manager 27**. Run **100% offline on your own GPU via LM Studio** (default), or attach your own free-tier or paid **Cloud API key (BYOK)**,such as **Google Gemini**, **OpenRouter**, **Groq**, **OpenAI**, or any OpenAI-compatible endpoint, if you play FM27 on a laptop without a dedicated GPU.

No Dunwell Software accounts, no subscriptions, and no telemetry, your career databases, tactics, squad exports, and API keys stay strictly on your own PC.

> **Important Disclaimer — Model & Hardware Variance**  
> Tactical depth, reasoning quality, and formatting consistency **will vary depending on the model you choose**. Locally, larger models such as **Qwen3-14B** on 16 GB+ VRAM handle full squad dossiers with deeper tactical nuance than 4B/8B models; in Cloud API mode, free-tier models such as **Google Gemini (`gemini-3.5-flash-lite` / `gemini-4-hydrogen`)** or **OpenRouter (`openrouter/free`)** deliver fast audits on any laptop.

---

## What's New in v1.2.0

* **Optional Cloud API (BYOK) Engine, No Dedicated GPU Required:** Switch between **Local AI (LM Studio — 100% Offline)** and **Cloud API (BYOK)** directly inside **⚙ Settings & Paths** with built-in presets for **Google Gemini (Free Tier)**, **OpenRouter**, **Groq**, **OpenAI**, and **Custom OpenAI-Compatible** endpoints (DeepSeek, Mistral, Ollama).
* **Live Connection Probe & Automatic `503` Backoff:** Test your key, endpoint, and Model ID in one click with **⚡ Test Connection**, with clear error guidance and automatic retry backoff for temporary provider spikes.
* **Host-PC Key Security:** API keys are saved locally in `settings.json`, masked in the browser (`••••xxxx`), and locked so they can only be modified on the host PC—never from a Tablet Dugout browser.
* **Includes All v1.1.x Improvements:** Opt-in **Tablet Dugout (Second-Screen LAN Mode)**, automatic repair of reversed Mustermann Exporter CSV headers (preserving `Technique` and all attributes), and clean socket handling.

---

## Workbench Showcase

### Dual-Phase Tactical Board (Combined | In Possession | Out of Possession)
![A.I.A.M Dual-Phase Tactical Board](AIAMScreenshots/Software/tacticsboard.png)

### One-Click FM27 Team Instructions & Player Instruction Overrides
![FM27 Team Instructions](AIAMScreenshots/Software/teaminstructions.png)
![Player Instruction Overrides](AIAMScreenshots/Software/playeroverrides.png)

### Club DNA, Crest, Kits & Live Finances
![Club DNA and Finances](AIAMScreenshots/Software/clubdna.png)

---

## Key Features

* **Guided 3-Step Tactical Pipeline (One-Click Apply):**
  1. **AI Formation Recommender** — Evaluates your squad depth from scratch to recommend the strongest FM27 In-Possession (IP) and Out-of-Possession (OOP) formation pair, Tactical Style, and top recruitment gaps.
  2. **Best Starting XI** — Selects your strongest 11 starters for your active shape with validated FM27 IP and OOP roles and applies them directly to the board.
  3. **★ Recommend Instructions for XI** — Generates all 28 FM27 phase-based Team Instructions plus Player Instruction overrides tailored to your exact starters, ready to mirror straight into FM27.
* **Live 3-Board Dual-Phase Pitch (Combined | IP | OOP):** Drag-and-drop pitch editor with clean spatial transitions, legal FM27 role validation, bench swaps, and mid-season **Audit & Evolve** reviews.
* **Two AI Modes (Your Choice):** Run **100% offline** with **LM Studio** (including one-click **⏻ Offload VRAM** before matchdays), or switch to **Cloud API (BYOK)** on laptops and integrated-graphics PCs.
* **Tablet Dugout (Second-Screen LAN Mode):** Opt-in home Wi-Fi toggle lets you keep FM27 full-screen on your PC while running A.I.A.M beside you on a Surface, iPad, Android tablet, or second laptop via `http://192.168.x.x:5055`.
* **Complete Career Suite:** Isolated per-save SQLite databases, multi-team support (First Team, Reserves, U21, U19), Club DNA & Budgets, Scouting & Moneyball Hub, Training Planner, Season Progression Timeline, and local facepack portrait loading.
* **Optional Community Mod Integration:** Direct `.fm` save syncing (Fixtures, League Tables, Finances, Staff & Facilities) plus optional support for **Heffem's Youth Academy** and **Nations Draw** mods.

---

## Choose Your AI Engine

### Option A — Local AI via LM Studio (100% Offline, Default)

Best if you have a dedicated GPU (8 GB+ VRAM) or want zero internet traffic. A.I.A.M works with **any** LLM in LM Studio, with the **Qwen3** family recommended for native **Fast Dugout / Deep Audit** switching:

| GPU Hardware | Recommended Model (LM Studio) | Context Length (`Settings`) | Matchday Tip |
| :--- | :--- | :--- | :--- |
| **Intel Integrated (UHD / Iris Xe)** | **Qwen3-4B (`Q4_K_M`)** | `8,192` tokens | Turn **Flash Attention OFF** on Intel GPUs. |
| **8 GB VRAM** *(e.g. RTX 4060)* | **Qwen3-8B (`Q4_K_M`)** | `8,192` tokens | Click **Offload VRAM** before entering FM27 matches. |
| **12 GB VRAM** *(e.g. RTX 3060 / 4070)* | **Qwen3-8B (`Q4_K_M` / `Q6_K`)** *(Safe)*<br>**Qwen3-14B (`Q4_K_M`)** *(Tight)* | `12,288` tokens *(8B)*<br>`8,192` tokens *(14B)* | Use 8B for faster responses; use **Offload VRAM** during matches if running 14B. |
| **16 GB VRAM** *(e.g. RTX 4070 Ti Super / 4080)* | **Qwen3-14B (`Q4_K_M`)** *(Recommended)* | `16,384` tokens | Sweet spot for full tactical dossiers and fast Deep Audits. |
| **24 GB+ VRAM** *(e.g. RTX 3090 / 4090)* | **Qwen3-14B (`Q6_K` / `Q8_0`)** or larger | `16,384` – `32,768` tokens | Comfortably runs alongside FM27 or offloads on demand. |

### Option B — Cloud API (BYOK — No Dedicated GPU Needed)

Ideal for laptops or PCs without a gaming GPU. Skip LM Studio completely, open **⚙ Settings & Paths → ☁ Cloud API (BYOK)**, pick a preset, paste your key, and click **⚡ Test Connection**:

| Provider Preset | Default Model ID | Free Tier? | Key Portal |
| :--- | :--- | :--- | :--- |
| **Google Gemini API** | `gemini-3.5-flash-lite` *(plus `gemini-4-hydrogen`, `gemini-3.1-flash-lite`)* | Yes | https://aistudio.google.com/apikey |
| **OpenRouter** | `openrouter/free` *(plus `:free` & paid models)* | Yes | https://openrouter.ai/keys |
| **Groq Cloud** | `openai/gpt-oss-120b` *(plus `openai/gpt-oss-20b`, `qwen/qwen3.8-27b`)* | Free / Developer tiers | https://console.groq.com/keys |
| **OpenAI API** | `gpt-4o-mini` *(plus `gpt-4.1-mini`, `gpt-4.1`)* | Paid | https://platform.openai.com/api-keys |
| **Custom OpenAI-Compatible** | Any model ID *(DeepSeek, Mistral, Ollama, vLLM)* | Varies | Provider URL |

> **Privacy Note:** In Local LM Studio mode, all data stays strictly on your PC. In Cloud API (BYOK) mode, squad prompts are sent **directly from your PC to your chosen API provider**—never through Dunwell Software.

---

## Step 1: Install Prerequisites

### A. AI Engine (Pick One)
* **Local Offline Users:** Download and install **[LM Studio](https://lmstudio.ai/download)**, go to the **Discover** tab (`Ctrl + 2`), and download `Qwen3-14B` (16 GB+ VRAM), `Qwen3-8B` (8 GB–12 GB VRAM), or `Qwen3-4B` (Intel integrated graphics) in `Q4_K_M` GGUF format.
* **Laptop / Cloud BYOK Users:** No LM Studio needed—create a free API key from [Google AI Studio](https://aistudio.google.com/apikey) or [OpenRouter](https://openrouter.ai/keys) and jump straight to **Step 3**.

![LM Studio Model Selection](AIAMScreenshots/LMstudio/modelname.png)

### B. FM27 Mods (Mustermann Required · Heffem Optional)
> *A.I.A.M does not redistribute third-party mod files. Please download them directly from their creators:*

* **Required — BepInEx + Mustermann's Exporter:** Required to export your squad and shortlists to CSV (`Ctrl + A` → `Ctrl + M`). Reversed CSV headers are automatically detected and repaired on import.
  * BepInEx: https://builds.bepinex.dev/projects/bepinex_be
  * Mustermann's Exporter: https://www.mediafire.com/file/7pppz6tevddifz6/MustermannExporter.dll/file *(Creator hub: https://sortitoutsi.net/fmtv/channel/1818)*
* **Optional — Heffem's Youth Academy (`Academy2`) & Nations Draw (`Tirage`):** Leave their paths blank if you do not use these mods—the **Academy** and **Nations** tabs stay cleanly dormant.
  * Heffem's Youth Academy: https://www.fmscout.com/a-academy-manager-fm27-mod.html
  * Heffem's Nations Draw: https://www.fmscout.com/a-nations-draw-fm27-mod.html

---

## Step 2: Configure LM Studio *(Local AI Users Only)*

Skip this step if you are using **Cloud API (BYOK)**.

### 1. Model Load Settings (`Load` Tab)
* **Max Concurrent Predictions (Parallel):** Set from `4` down to **`1`** *(critical on LM Studio `0.4.x` to prevent 4× context memory allocation and `0.0%` timeouts)*.
* **Context Length:** Match your VRAM tier (`8192` for 8 GB / Intel, `12288` for 12 GB, `16384` for 16 GB+, up to `32768` for 24 GB+).
* **GPU Offload:** Set to **Max**.
* **Flash Attention:** **ON** for NVIDIA/AMD GPUs (**OFF** for Intel GPUs).
* **Offload KV Cache to GPU Memory:** **ON**.

| Load Settings (Part 1) | Load Settings (Part 2 — Flash Attention & KV Cache) |
| :---: | :---: |
| ![LM Studio Load Settings 1](AIAMScreenshots/LMstudio/load1.png) | ![LM Studio Load Settings 2](AIAMScreenshots/LMstudio/load2.png) |

### 2. Inference & Local Server Settings (`Developer` Tab)
* Start the **Local Server** on the default port **`1234`** (`http://127.0.0.1:1234`).
* Keep **Serve on Local Network** set to **OFF** (localhost only).
* A.I.A.M automatically handles sampling parameters and **Fast Dugout / Deep Audit** switching on Qwen3 models.

![LM Studio Inference Settings](AIAMScreenshots/LMstudio/inference.png)

---

## Step 3: Install A.I.A.M

Download either option from the **[Releases](../../releases)** page:

1. **Windows Installer (Recommended):** `AIAM-Setup-v1.2.0.exe`
   * Installs cleanly into `Program Files`, adds Start Menu shortcuts, includes an optional **Allow Tablet Dugout LAN access** firewall checkbox, and stores your saves and config safely in `%APPDATA%\A.I.A.M\`.
   * *Upgrading from v1.0.0, v1.1.0, or v1.1.1?* Run the v1.2.0 installer straight over the top—your saves stay intact.
2. **Portable ZIP:** `AIAM-v1.2.0-Portable-Win64.zip`
   * Extract anywhere and run `AIAM.exe`. Includes `portable.txt`, storing all saves and config inside a local `aiam_data\` folder next to the executable.

> **Windows SmartScreen Notice:** Because A.I.A.M is an independently published freeware executable without a paid commercial code-signing certificate, Windows SmartScreen may display *"Windows protected your PC"* on first run. Click **More info → Run anyway** to proceed.

---

## Step 4: Configure Football Manager 27 (IDs & Custom Views)

### 1. Enable Unique IDs in FM27 (Essential)
1. Open **FM27 → Preferences → Interface** (search for `ID`).
2. Tick **Show screen IDs in Title Bar to assist skinning**.
3. Click **Confirm**.

### 2. Import the 3 Bundled A.I.A.M Custom Views
Your installation includes an **`FM27_Views`** folder (also linked in the Start Menu under **A.I.A.M → FM27 Custom Views Folder**):

| View File | Where to Import in FM27 | Purpose |
| :--- | :--- | :--- |
| `A.I.A.M Squad & Attributes.fmf` | Squad Screen → Custom Views → Import View | Exports Unique IDs, IP/OOP roles, contracts, morale, and full 1–20 attributes. |
| `A.I.A.M - Per-90 Analytics.fmf` | Squad Screen → Custom Views → Import View | Exports Per-90 match statistics (xG/90, xA/90, Poss Won/90, Pass %, etc.). |
| `A.I.A.M Shortlist Master.fmf` | Scouting / Shortlist Screen → Custom Views → Import View | Exports shortlisted transfer targets for the Recruitment & Moneyball Hub. |

Copy all three `.fmf` files into `Documents\Sports Interactive\Football Manager 27\views\`, then import them in FM27.

---

## Step 5: First Launch & Day 1 Workflow

1. **Configure AI Engine & Paths (`⚙ Settings & Paths`):**
   * Launch **A.I.A.M** (opens automatically to `http://127.0.0.1:5055`).
   * Click **⚙ Settings & Paths** in the top bar.
   * Pick **🖥 Local AI (LM Studio)** *(default)* or **☁ Cloud API (BYOK)**, test your connection, confirm **FM27 Data Exports Folder** shows **Found**, and click **Save Settings**.

![A.I.A.M Settings and Folder Paths](AIAMScreenshots/Software/settings_paths.png)

2. **Optional — Enable Tablet Dugout (Second-Screen LAN):**
   * In **⚙ Settings & Paths**, tick **Allow Tablet / Second-Screen access**, save, and restart A.I.A.M.
   * Open the exact **`http://192.168.x.x:5055`** address shown in Settings on your tablet browser (always use `http://`, not `https://`).
3. **Create a Blank Save & Export Your Squad:**
   * Create a save slot, open your **First Team** squad in FM27, switch to **`A.I.A.M Squad & Attributes`**, and press **`Ctrl + A`** then **`Ctrl + M`**.
   * Repeat with **`A.I.A.M - Per-90 Analytics`** once you have match data.
4. **Run the 3-Step Tactical Pipeline:**
   * **Step A:** Click **Suggest Best IP / OOP** → **Apply to Tactical Board & Club DNA**.
   * **Step B:** Click **Best Starting XI** → **Apply Starting XI & Roles to Tactical Board**.
   * **Step C:** Open **Tactics**, click **★ Recommend Instructions for XI** → **Apply Team Instructions & PI Overrides**, then mirror the highlighted tiles into FM27.

---

## Troubleshooting

* **LM Studio shows Offline / Stuck at 0.0%:** Confirm LM Studio's Developer Local Server is **Running** on port `1234` and **Parallel is set to `1`**. On Intel GPUs, turn **Flash Attention OFF** and use `Qwen3-4B (Q4_K_M)`.
* **Cloud API `503` (High Demand) or `429` (Rate Limit):** Free-tier cloud models occasionally hit peak demand. Wait a moment and retry, or switch to a faster preset chip (e.g. `gemini-3.5-flash-lite` or `openrouter/free`).
* **Cloud API `401` / `404`:** Re-check your API key and exact Model ID in **⚙ Settings & Paths**, then click **⚡ Test Connection**.
* **No CSV files found:** Verify Mustermann's Exporter is installed and check **⚙ Settings & Paths** to confirm your `data exports` path.
* **Player faces not showing:** Ensure **Show Screen IDs** is ticked in FM27 before exporting, and point **FM27 Graphics / Facepack Folder** in Settings to your `graphics` folder.

---

## Licence & Copyright

**Copyright © 2026 Craig Wells · Dunwell Software. All Rights Reserved.**

A.I.A.M is distributed as **proprietary freeware** for personal, non-commercial use alongside Football Manager 27. Do not re-upload, mirror, sell, or reverse engineer the compiled binaries—always link directly to the official GitHub Release or Sortitoutsi page. See [`LICENSE.txt`](LICENSE.txt) for full terms.

*A.I.A.M is an independent fan-made companion tool and is not affiliated with or endorsed by Sports Interactive, SEGA, LM Studio, Mustermann, or Heffem.*
