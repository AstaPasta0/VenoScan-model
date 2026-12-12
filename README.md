# VenoScan & VenoScan-Geo — Standalone Runnable Package

**VenoScan** is a 100% local, offline clinical decision-support tool for snakebite triage (**Venomous vs. Harmless**) and **1,784-species identification**. Upload 1–6 photos of the same snake and optionally select an encounter country (**209 countries** supported in **VenoScan-Geo** mode) to get a calibrated venomous risk verdict, Top-5 candidate species profiles, and a 4-step visual trace with **LayerCAM** heatmaps showing the exact head and scale features driving the decision. Under the hood, it runs an automatic **`YOLOv8m-oiv7`** snake localizer followed by an **`80/20` `ConvNeXt-V2-Base` + `EfficientNetV2-M`** pure-CNN dual-head ensemble.

---

## System Requirements & First-Time Download Notice

- **GPU Recommended for Fast Speed:** A dedicated **NVIDIA GPU (`4 GB+` VRAM, CUDA-capable)** is strongly recommended for the fastest, sub-second inference (**`~0.4–1.2 s`** per scan with full 4-View TTA + Dual LayerCAM). **Apple Silicon Macs (`M1–M4`)** run via Metal (`MPS`) at **`~1.2–2.5 s`** per scan.
- **Automatic CPU Fallback (Slower):** No GPU is strictly required—if no NVIDIA GPU or compatible CUDA driver is detected, the launcher and app automatically fall back to **CPU mode**. Please note that CPU inference is **noticeably slower** (**`~2.5–4.5 s`** per scan on a typical modern laptop, and slower on older CPUs); VenoScan automatically switches to **Fast 1-View mode** on CPU to keep response times practical.
- **Large One-Time First-Run Download:** The very first launch downloads required libraries and pretrained model weights once:
  - **NVIDIA GPU PCs:** **`~3.2–4.2 GB`** total download (**`~5 GB`** free disk space once unpacked), mainly due to CUDA-enabled PyTorch (`~2.5–3.5 GB`) plus Python dependencies and the `~340 MB` fp16 VenoScan weights.
  - **CPU-Only / macOS PCs:** **`~1.0–1.2 GB`** total download (**`~2 GB`** free disk space unpacked) for standard PyTorch, dependencies, and the `~340 MB` fp16 weights.
- **Offline & Self-Contained Afterward:** This download happens **only once** during initial setup. Every launch after that starts in seconds, runs **100% offline**, and stays completely inside this folder.

| System Type | Inference Backend & Default Mode | Typical Speed / Scan | First-Run Download | Free Disk Needed |
| :--- | :--- | :---: | :---: | :---: |
| **NVIDIA GPU (`4 GB+` VRAM)** *(Recommended)* | CUDA (`bf16`/`fp16`) · 4-View TTA + Dual LayerCAM | **`~0.4–1.2 s`** | `~3.2–4.2 GB` | `~5 GB` |
| **Apple Silicon (`M1–M4`)** | Metal (`MPS`) · 4-View TTA + Dual LayerCAM | `~1.2–2.5 s` | `~1.0–1.2 GB` | `~2 GB` |
| **CPU-Only Laptop / Desktop** *(Auto-Fallback)* | CPU (`fp32`) · Fast 1-View + Stage-3 LayerCAM | `~2.5–4.5 s` *(slower)* | `~1.0–1.2 GB` | `~2 GB` |

---

## Option 1 — Windows 1-Click Run (Easiest, No Git Needed)

1. **Prerequisite:** Install **Python 3.10+** from [python.org/downloads](https://www.python.org/downloads/) and make sure **"Add python.exe to PATH"** is checked during installation.
2. On GitHub, click **Code -> Download ZIP** (or run `git clone https://github.com/AstaPasta0/VenoScan-model.git`) and extract the folder anywhere on your PC.
3. Double-click **`Launch_VenoScan.bat`**.
   - **First run:** Creates a local `.venv`, installs CUDA or CPU PyTorch + dependencies, fetches the `~340 MB` weights from [GitHub Releases (`v1.0.0`)](https://github.com/AstaPasta0/VenoScan-model/releases/tag/v1.0.0), and opens `http://127.0.0.1:7860`.
   - *Windows SmartScreen note:* For downloaded ZIPs, Windows may show a one-time blue prompt on the first double-click — click **More info -> Run anyway**.
   - **Subsequent runs:** Launches directly in seconds.

---

## Option 2 — macOS / Linux Run

```bash
git clone https://github.com/AstaPasta0/VenoScan-model.git
cd VenoScan-model
python3 -m venv .venv && source .venv/bin/activate
pip install --no-cache-dir torch torchvision && pip install --no-cache-dir -r requirements.txt
python download_weights.py
python app.py
```

*(Linux NVIDIA GPU tip: add `--index-url https://download.pytorch.org/whl/cu128` to the `torch torchvision` install line for CUDA acceleration.)*

---

## How to Test It Immediately

- **In the Web App (`http://127.0.0.1:7860`):**
  1. Click **Sample Venomous** or **Sample Harmless** at the bottom-left to test immediately using the **24 built-in blind-test demo photos** (`demo_samples/`).
  2. Or drag-and-drop / paste (`Ctrl+V`) **1–6 photos of the same snake**, optionally choose a **Country** to activate **VenoScan-Geo**, and click **Run Triage**.
  3. Click **Download Report (PNG)** to save a 2-row clinical triage card, and click **Shut Down Server** in the top-right corner when finished.

- **From the Command Line (`predict.py`):**
  ```bash
  # Test a random built-in blind-test specimen
  python predict.py --demo-random

  # Analyze your own photo(s) with an optional ISO-2 country prior and save a PNG report
  python predict.py --images snake.jpg --country EG --out report.png
  ```

---

## Clean Uninstall

- **Zero-Trace Uninstall:** All virtual environment files (`.venv/`), downloaded weights (`release/*.pt` from [Release `v1.0.0`](https://github.com/AstaPasta0/VenoScan-model/releases/tag/v1.0.0)), and library caches (`.cache/`) stay strictly inside this folder. Simply delete the `VenoScan-model` folder to remove everything cleanly from your computer.

> **Clinical Safety Disclaimer:** VenoScan is an academic computer-vision prototype for research and educational demonstration. It is not a certified medical device and must never replace emergency hospital evaluation or antivenom protocols.
