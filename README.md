# A.I.A.M — Artificial Intelligence Assistant Manager for Football Manager 27

**100% Offline · Local-First · Dual-Phase FM27 Tactical Workbench**  
*Developed by Craig Wells · [Dunwell Software](https://www.dunwellsoftware.com)*

A.I.A.M is a locally hosted Windows companion application for **Football Manager 27** powered by your own GPU via **LM Studio**. No cloud accounts, no subscriptions, and no telemetry—your career databases, tactics, and squad exports stay strictly on your PC.

> **Important Disclaimer — Model & Hardware Variance**  
> Tactical depth, reasoning quality, and formatting consistency **will vary depending on the local LLM, quantisation, and context length your GPU can run**. Larger models (such as **Qwen3-14B** on 16 GB+ VRAM) handle full squad dossiers and multi-phase instructions with noticeably higher tactical nuance than smaller 8B models, though A.I.A.M's step-by-step workflow is designed to get reliable results across 8 GB–24 GB+ GPUs.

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
* **Complete Career Suite:** Isolated per-save SQLite databases, multi-team support (First Team, Reserves, U21, U19), Club DNA & Budgets, Scouting & Moneyball Hub, Training Planner, Season Progression Timeline, and local facepack portrait loading.
* **One-Click VRAM Offload:** Free your GPU memory with a single click (**⏻ Offload VRAM**) before jumping into FM27 matchdays, then reload your model back in seconds afterwards.
* **Optional Community Mod Integration:** Direct `.fm` save syncing (Fixtures, League Tables, Finances, Staff & Facilities) plus optional support for **Heffem's Youth Academy** and **Nations Draw** mods.

---

## Tablet Dugout (Second-Screen LAN Mode)

Want to keep FM27 full-screen on your main monitor and run A.I.A.M on an iPad, Surface, or Android tablet beside you?

1. Open **⚙ Settings & Paths** in A.I.A.M and tick **Allow Tablet / Second-Screen access on my home network (port 5055)**.
2. Click **Save Settings**, then quit and reopen A.I.A.M.
3. Open your tablet browser (on the same home Wi-Fi) and type the **`http://`** URL shown in Settings (e.g. `http://192.168.0.x:5055` — do not use `https://`).
4. If your tablet cannot connect, either tick the optional **Allow Tablet Dugout LAN access** checkbox during installation or copy the one-line Private-network PowerShell firewall command inside **⚙ Settings & Paths**.

*Security note: Tablet Dugout is disabled by default (`127.0.0.1` only). Leave it turned off on public or shared Wi-Fi.*

---

## Hardware & Recommended Models (VRAM Tiers)

A.I.A.M works with **any** LLM downloaded in LM Studio, but the **Qwen3** family is strongly recommended because A.I.A.M's **Fast Dugout / Deep Audit** reasoning toggle natively supports Qwen3's thinking mode (non-Qwen3 models are safely handled without thinking tags).

| GPU VRAM | Recommended Model (LM Studio) | Context Length (`Settings`) | Matchday Tip |
| :--- | :--- | :--- | :--- |
| **8 GB VRAM** *(e.g. RTX 4060)* | **Qwen3-8B (`Q4_K_M`)** | `8,192` tokens | Click **Offload VRAM** before entering FM27 matches. |
| **12 GB VRAM** *(e.g. RTX 3060 / 4070)* | **Qwen3-8B (`Q4_K_M` / `Q6_K`)** *(Safe)*<br>**Qwen3-14B (`Q4_K_M`)** *(Tight)* | `12,288` tokens *(8B)*<br>`8,192` tokens *(14B)* | Use 8B for faster responses; use **Offload VRAM** during matches if running 14B. |
| **16 GB VRAM** *(e.g. RTX 4070 Ti Super / 4080)* | **Qwen3-14B (`Q4_K_M`)** *(Recommended)* | `16,384` tokens | Sweet spot for full tactical dossiers and fast Deep Audits. |
| **24 GB+ VRAM** *(e.g. RTX 3090 / 4090)* | **Qwen3-14B (`Q6_K` / `Q8_0`)** or larger | `16,384` – `32,768` tokens | Comfortably runs alongside FM27 or offloads on demand. |

---

## Step 1: Install Prerequisites

### A. LM Studio (Required)
1. Download and install **[LM Studio](https://lmstudio.ai/download)**.
2. Open LM Studio, go to the **Discover** tab (`Ctrl + 2`), and download your chosen model (search for `Qwen3-14B` or `Qwen3-8B` and select a `Q4_K_M` GGUF quantisation or higher).

![LM Studio Model Selection](AIAMScreenshots/LMstudio/modelname.png)

### B. FM27 Mods (Mustermann Required · Heffem Optional)
> *A.I.A.M does not redistribute third-party mod files. Please download them directly from their creators:*

* **Required — BepInEx + Mustermann's Exporter:** Required to export your squad and shortlists to CSV (`Ctrl + A` → `Ctrl + M`).
  * BepInEx: https://builds.bepinex.dev/projects/bepinex_be
  * Mustermann's Exporter: https://www.mediafire.com/file/7pppz6tevddifz6/MustermannExporter.dll/file *(Creator hub: https://sortitoutsi.net/fmtv/channel/1818)*
* **Optional — Heffem's Youth Academy (`Academy2`) & Nations Draw (`Tirage`):** If you do not use these mods, simply leave their paths blank—the **Academy** and **Nations** tabs will stay cleanly dormant with zero errors.
  * Heffem's Youth Academy: https://www.fmscout.com/a-academy-manager-fm27-mod.html
  * Heffem's Nations Draw: https://www.fmscout.com/a-nations-draw-fm27-mod.html

---

## Step 2: Configure LM Studio (Load & Inference Tweaks)

For smooth tactical audits without overflowing VRAM, apply these settings in LM Studio before launching A.I.A.M:

### 1. Model Load Settings (`Load` Tab)
* **Context Length:** Match your VRAM tier (`8192` for 8 GB, `12288` for 12 GB, `16384` for 16 GB+, or up to `32768` for 24 GB+).
* **Max Concurrent Predictions (Parallel):** Set to **`1`** (newer LM Studio `0.4.x` builds default to `4`, which multiplies KV cache usage and can stall 8 GB–12 GB GPUs).
* **GPU Offload:** Set to **Max** (all layers on GPU). Spilling layers onto system RAM slows responses dramatically.
* **Flash Attention:** **ON** for NVIDIA/AMD GPUs (reduces VRAM usage at longer context lengths). **Turn OFF on Intel GPUs** (Vulkan drivers can hang on prompt processing with Flash Attention enabled).
* **Offload KV Cache to GPU Memory:** **ON** (with K/V Cache Quantization if desired).

| Load Settings (Part 1) | Load Settings (Part 2 — Flash Attention & KV Cache) |
| :---: | :---: |
| ![LM Studio Load Settings 1](AIAMScreenshots/LMstudio/load1.png) | ![LM Studio Load Settings 2](AIAMScreenshots/LMstudio/load2.png) |

### 2. Inference & Local Server Settings (`Inference` Tab)
* Open the **Developer** tab (left sidebar) and start the **Local Server** on the default port **`1234`** (`http://127.0.0.1:1234`).
* Make sure **Serve on Local Network** stays **OFF** (localhost only) unless you intentionally run LM Studio on another PC on your home network.
* **Inference Parameters:** A.I.A.M automatically passes tuned sampling defaults (`Temperature: 0.6`, `Top P: 0.95`, `Presence Penalty: 1.2`) and switches **Deep Audit (`/think`)** vs **Fast Dugout (`/no_think`)** automatically on Qwen3 models—you do not need to edit system prompts inside LM Studio.
* **Recommended:** Keep LM Studio's `lms` CLI enabled (installed by default under `%USERPROFILE%\.lmstudio\bin\lms.exe`) so A.I.A.M's **Auto-Load** and **Offload VRAM** buttons work seamlessly.

![LM Studio Inference Settings](AIAMScreenshots/LMstudio/inference.png)

---

## Step 3: Install A.I.A.M

Download either option from the **[Releases](../../releases)** page:

1. **Windows Installer (Recommended):** `AIAM-Setup-v1.1.1.exe`
   * Installs cleanly into `Program Files`, adds Desktop/Start Menu shortcuts with the A.I.A.M icon, offers an optional Private-network Windows Firewall rule for Tablet Dugout, and stores your saves and config safely in `%APPDATA%\A.I.A.M\`.
   * *Upgrading from v1.0.0 or v1.1.0?* Run the new installer straight over the top—your saves and settings stay intact.
2. **Portable ZIP:** `AIAM-v1.1.1-Portable-Win64.zip`
   * Extract anywhere and run `AIAM.exe`. Includes `portable.txt`, storing all saves and config inside a local `aiam_data\` folder next to the executable.

> **Windows SmartScreen Notice:** Because A.I.A.M is an independently published freeware executable without a paid commercial code-signing certificate, Windows SmartScreen may display *"Windows protected your PC"* on first run. Click **More info → Run anyway** to proceed.

---

## Step 4: Configure Football Manager 27 (IDs & Custom Views)

### 1. Enable Unique IDs in FM27 (Essential)
A.I.A.M relies on FM27's **Unique ID** column to merge your Attributes and Per-90 Analytics exports accurately, match local facepack portraits, and link club UIDs.
1. Open **FM27 → Preferences → Interface** (search for `ID`).
2. Tick **Show screen IDs in Title Bar to assist skinning**.
3. Click **Confirm**.

### 2. Import the 3 Bundled A.I.A.M Custom Views
Your installation includes a **`FM27_Views`** folder (also linked in your Windows Start Menu under **A.I.A.M → FM27 Custom Views Folder**) containing three required views:

| View File | Where to Import in FM27 | Purpose |
| :--- | :--- | :--- |
| `A.I.A.M Squad & Attributes.fmf` | Squad Screen → Custom Views → Import View | Exports Unique IDs, IP/OOP roles, contracts, morale, and full 1–20 attributes. |
| `A.I.A.M - Per-90 Analytics.fmf` | Squad Screen → Custom Views → Import View | Exports Per-90 match statistics (xG/90, xA/90, Poss Won/90, Pass %, etc.). |
| `A.I.A.M Shortlist Master.fmf` | Scouting / Shortlist Screen → Custom Views → Import View | Exports shortlisted transfer targets for the Recruitment & Moneyball Hub. |

Copy all three `.fmf` files into:
`Documents\Sports Interactive\Football Manager 27\views\`  
*(Then select **Import View** inside FM27 on the Squad and Shortlist screens.)*

---

## Step 5: First Launch & Day 1 Workflow

1. **Check Paths & Model (`⚙ Settings & Paths`):**
   * Launch **A.I.A.M** (your default browser opens automatically to `http://127.0.0.1:5055`).
   * Click **⚙ Settings & Paths** in the top bar.
   * Confirm **FM27 Data Exports Folder** shows **Found** (use **Browse...** if your FM27 Documents or graphics live on a custom drive).
   * Pick your downloaded LM Studio model and matching **Context Length**, then click **Save Settings**.

![A.I.A.M Settings and Folder Paths](AIAMScreenshots/Software/settings_paths.png)

2. **Create a Blank Save:**
   * Enter your Save Slot Name, Club Name, Division, and optional FM27 Club UID, then click **+ Create Blank Save & Enter Dugout**.
3. **Export Your Squad from FM27:**
   * Open your **First Team** squad in FM27, switch to **`A.I.A.M Squad & Attributes`**, press **`Ctrl + A`** then **`Ctrl + M`**.
   * Repeat with **`A.I.A.M - Per-90 Analytics`** once you have match data (A.I.A.M merges both exports automatically by Unique ID).
   * *(Optional)* Add Reserves / U21 / U19 via **+ Add Team** in the left rail, select that team, and export them the same way.
4. **Run the 3-Step Tactical Pipeline:**
   * **Step A:** On the Day 1 Checklist, click **Suggest Best IP / OOP** → then click **Apply to Tactical Board & Club DNA**.
   * **Step B:** Click **Best Starting XI** in the chat panel → then click **Apply Starting XI & Roles to Tactical Board**.
   * **Step C:** Open the **Tactics** tab, click **★ Recommend Instructions for XI** → then click **Apply Team Instructions & PI Overrides**, and copy the highlighted active tiles straight into FM27.
5. **Matchday VRAM Tip:**
   * Click **⏻ Offload VRAM** in the top bar before clicking Kick-Off if your GPU has 8 GB–16 GB VRAM, then click the pill again after full-time to reload your assistant.

---

> [!IMPORTANT]
> **LM Studio 0.4.x Setup Tip (Fixes "Stuck at 0.0% / Timed Out")**
>
> Newer versions of LM Studio (`0.4.x`) default to **Parallel 4**, which reserves 4× the context memory and can overflow 8 GB–12 GB GPUs onto your CPU, causing Deep Audits to stall at `0.0%` until they time out.
>
> Before loading your model in LM Studio:
> 1. Open the **Load** tab and change **Max Concurrent Predictions (Parallel)** from `4` down to **`1`**.
> 2. Turn **GPU Offload** up to maximum and enable **Flash Attention** *(keep Flash Attention **OFF** on Intel GPUs)*.
> 3. Match the model to your GPU VRAM:
>    - **Intel Integrated Graphics (UHD / Iris Xe):** Use **Qwen3-4B** (`Q4_K_M`, ~2.5 GB) at `8,192` context
>    - **8 GB – 12 GB VRAM:** Use **Qwen3-8B** (`Q4_K_M`, ~5 GB)
>    - **16 GB+ VRAM:** Use **Qwen3-14B** (`Q4_K_M`, ~9 GB)
>
> 📸 **Full visual LM Studio setup screenshots & walkthrough:** [dunwellsoftware.com/aiam.html](https://dunwellsoftware.com/aiam.html)

---

## Troubleshooting

* **LM Studio shows Offline:** Open LM Studio → **Developer** tab → ensure the Local Server is **Running** on port `1234`, then click the LM Studio status pill in A.I.A.M.
* **No CSV files found:** Verify Mustermann's Exporter is installed properly and check **⚙ Settings & Paths** to confirm A.I.A.M is pointing at your `Football Manager 27\data exports` folder.
* **Player faces not showing:** Ensure **Show Screen IDs** is enabled in FM27 before exporting, and point **FM27 Graphics / Facepack Folder** in Settings to your `graphics` folder.
* **Slow responses (1–2 tokens/sec):** Your model or context length is spilling into system RAM. Lower **Context Length** in **⚙ Settings & Paths** (e.g. `16384` → `8192`) or switch to **Qwen3-8B (`Q4_K_M`)**.
* **Intel GPU / Integrated Graphics hanging on "Processing Prompt":** In A.I.A.M **⚙ Settings & Paths**, drop **Context Length** to `8,192` and untick **Auto-load model into VRAM on startup**. In LM Studio's **Load** tab, set **Parallel = 1** and turn **Flash Attention OFF**. If you are using Intel integrated graphics (UHD / Iris Xe) rather than a dedicated Arc card, switch to **Qwen3-4B (`Q4_K_M`)** for fast, reliable responses.
* **Scrambled squad columns from custom FM27 views:** As of **v1.1.1**, A.I.A.M automatically detects and repairs reversed Mustermann Exporter header rows on both Squad and Scouting Shortlist imports. If an older build scrambled your table, open **Exports**, click **Clear Active Team**, and re-import your CSV.

---

## Licence & Copyright

**Copyright © 2026 Craig Wells · Dunwell Software. All Rights Reserved.**

A.I.A.M is distributed as **proprietary freeware** for personal, non-commercial use alongside Football Manager 27. Do not re-upload, mirror, sell, or reverse engineer the compiled binaries—always link directly to the official GitHub Release or Sortitoutsi page. See [`LICENSE.txt`](LICENSE.txt) for full terms.

*A.I.A.M is an independent fan-made companion tool and is not affiliated with or endorsed by Sports Interactive, SEGA, LM Studio, Mustermann, or Heffem.*
