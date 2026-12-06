<div align="center">
  <img src="assets/banner.svg" alt="Priyanshu Sinha — AI Systems &amp; Local Inference Engineer" width="100%" />

  <br /><br />

  <img src="https://img.shields.io/badge/Focus-AI_Systems_%26_Local_Inference-c5a059?style=for-the-badge&labelColor=16130f" alt="Focus: AI Systems & Local Inference" />
  <img src="https://img.shields.io/badge/Domain-LLMs_%C2%B7_NLP_%C2%B7_Vision_%C2%B7_MedAI-7a1f1f?style=for-the-badge&labelColor=16130f" alt="Domain: LLMs, NLP, Vision, MedAI" />
  <img src="https://img.shields.io/badge/Location-Dehradun%2C_India-7d8f69?style=for-the-badge&labelColor=16130f" alt="Location: Dehradun, India" />

  <br /><br />

  <img src="assets/dossier.svg" alt="Three Engineering Pillars" width="100%" />

  <br />
  <img src="assets/divider.svg" alt="" width="75%" />
</div>

## I. Selected Works — *The AI &amp; Systems Archive*

> *Ordered by relevance to AI Systems Engineering, Applied Machine Learning, and Local-First Inference.*

### 1. [`hannibal`](https://github.com/S1nhaPriyanshu/hannibal) — *Flagship · Universal MoE Systems &amp; Inference Workbench*
[![CI](https://github.com/S1nhaPriyanshu/hannibal/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/hannibal/actions/workflows/ci.yml)

**Universal, hardware-adaptive Mixture-of-Experts (MoE) GGUF inspector, memory-budget solver, closed-loop auto-tuner, and standalone desktop workbench for `llama.cpp`.**
- **Zero-Download GGUF Inspection:** Parses local `.gguf` files or remote Hugging Face repos via HTTP `Range` requests, modeling GQA, sliding-window attention, `K=V`, MLA, and DeltaNet/SSM KV footprints.
- **3-Strategy MoE Solver &amp; Thrash-Guarded Tuner:** Evaluates `Full GPU`, `-ncmoe`, and `--moe-cache-mib` against VRAM safety margins and sweeps `llama-bench` with `/proc/<pid>/stat` `majflt/s` thrash rejection.
- **Proxy, MCP &amp; Desktop Studio:** Single-slot OpenAI (`/v1/chat/completions`) and Anthropic (`/v1/messages`) hot-swap proxy, stdio MCP server, and Qt6/Svelte 3-pane workbench (**63 passed, 1 network-gated skipped**; Python 3.11–3.13 + wheel CI green).

---

### 2. [`mgmoe`](https://github.com/S1nhaPriyanshu/mgmoe) — *Flagship · Medical LLM Systems &amp; 8 GB VRAM Runtime*
[![CI](https://github.com/S1nhaPriyanshu/mgmoe/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/mgmoe/actions/workflows/ci.yml)

**Local-first MedGemma 2 (E4B &amp; 26B MoE) hybrid VRAM/RAM launcher, binary GGUF inspector, Clinical Studio, MCP server &amp; *Lamplit Terminal* GUI for 8 GB consumer GPUs.**
- **Hybrid MoE Offloading &amp; Fast GGUF Parser:** Splits 26B MoE across 8 GB VRAM and host RAM via `-ncmoe` (`--no-mmproj-offload` for vision) and parses 262k-vocab GGUF headers in **`116.4 ms`** (`82.9×` faster than `GGUFReader`).
- **Local-First Clinical Studio:** Built-in DICOM viewer (HU presets, PHI metadata scrubber, anatomy bounding boxes), FHIR R4 / HL7 v2 parser, deterministic HIPAA Safe Harbor PHI redactor, 8 deterministic clinical calculators, E4B 16 kHz WAV dictation prep, and 6 clinical templates.
- **Systems Guardrails:** `/proc/<pid>/stat` `majflt/s` SSD-thrash detection, Intel P-core `taskset` pinning, `127.0.0.1` OpenAI proxy, 11-tool Antigravity MCP server, and Svelte 5 + GSAP UI (**29/29** pytest + Svelte build CI green).

---

### 3. [`keeler`](https://github.com/S1nhaPriyanshu/keeler) — *Flagship · Explainable NLP &amp; Disinformation Engine*
[![CI](https://github.com/S1nhaPriyanshu/keeler/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/keeler/actions/workflows/ci.yml)

**Explainable disinformation &amp; claim verification engine combining TF-IDF + Calibrated LinearSVC (`99.30%` accuracy / `99.33%` F1 on Kaggle ISOT), live URL scraping, domain authority registries, and LIME attributions.**
- **Aligned NLP Pipeline:** Consistent text cleaning, stopword filtering, Porter stemming, and 10,000-feature 1–2 gram TF-IDF across training, inference, and LIME perturbations, with automatic 30-article bootstrap mode on fresh clones.
- **Multi-Tier Source Verification:** Cross-references curated journalism, satire, and hoax registries alongside sensationalism scoring and TTL-bounded LRU caching (**54 passed, 4 checkpoint-gated skipped**; Python 3.11–3.12 CI green).

---

### 4. [`scribe`](https://github.com/S1nhaPriyanshu/scribe) — *Flagship · Local-First Document Studio &amp; Neural OCR*
[![CI](https://github.com/S1nhaPriyanshu/scribe/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/scribe/actions/workflows/ci.yml)

**100% client-side universal document reader, WYSIWYG editor, 11+ format converter &amp; Tesseract.js (WASM) OCR studio packaged as an offline PWA and Capacitor Android app.**
- **Zero-Cloud Document Workspace:** Views, edits, and converts PDF, DOCX, XLSX/CSV/TSV, EPUB, RTF, Markdown, JSON, and images entirely in-browser via WebAssembly.
- **Computer Vision Preprocessing &amp; OCR:** Otsu adaptive binarization, contrast stretching, unsharp masking, confidence heatmaps, and multi-page scanned PDF OCR (**630/630** Vitest unit tests + Vite PWA build CI green).

---

## II. Engineering &amp; Systems Craft

| Repository | Focus | Stack | CI |
| :--- | :--- | :--- | :--- |
| [`grimoire`](https://github.com/S1nhaPriyanshu/grimoire) | Design-system extractor (tokens, typography, animations &amp; assets as a sanitized ZIP) with DNS-checked SSRF &amp; rate-limit guards | TypeScript · Next.js 16 · Puppeteer | [![CI](https://github.com/S1nhaPriyanshu/grimoire/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/grimoire/actions/workflows/ci.yml) |
| [`alembic`](https://github.com/S1nhaPriyanshu/alembic) | Batch image &amp; camera RAW (`.DNG`) transcoding studio with crop &amp; LANCZOS resize | Python · FastAPI · `rawpy` · React 19 | [![CI](https://github.com/S1nhaPriyanshu/alembic/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/alembic/actions/workflows/ci.yml) |
| [`MEDILOCK`](https://github.com/S1nhaPriyanshu/MEDILOCK) | Smart IoT Pill Box (NodeMCU ESP8266 / Arduino + 3D CAD) &amp; WCAG 2.2 AAA Android companion | Kotlin · Jetpack Compose · Room · C++ | [![CI](https://github.com/S1nhaPriyanshu/MEDILOCK/actions/workflows/ci.yml/badge.svg)](https://github.com/S1nhaPriyanshu/MEDILOCK/actions/workflows/ci.yml) |

---

## III. The Scholar's Apparatus *(Technical Stack)*

**LLM &amp; Local Inference**
<br />
![Python](https://img.shields.io/badge/Python-c5a059?style=flat-square&logo=python&logoColor=16130f)
![llama.cpp](https://img.shields.io/badge/llama.cpp-2a211a?style=flat-square&labelColor=16130f&color=c5a059)
![CUDA](https://img.shields.io/badge/CUDA-7d8f69?style=flat-square&logo=nvidia&logoColor=16130f)
![GGUF](https://img.shields.io/badge/GGUF_Quantization-7a1f1f?style=flat-square)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-3b2a20?style=flat-square)

**ML, NLP &amp; Computer Vision**
<br />
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-c5a059?style=flat-square&logo=scikitlearn&logoColor=16130f)
![LIME](https://img.shields.io/badge/LIME_Explainability-7a1f1f?style=flat-square)
![Tesseract](https://img.shields.io/badge/Tesseract_WASM_OCR-7d8f69?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-2a211a?style=flat-square&logo=streamlit&logoColor=e9dfc7)

**Backend, Systems &amp; Frontend**
<br />
![FastAPI](https://img.shields.io/badge/FastAPI-c5a059?style=flat-square&logo=fastapi&logoColor=16130f)
![Svelte](https://img.shields.io/badge/Svelte_5-7a1f1f?style=flat-square&logo=svelte&logoColor=e9dfc7)
![Next.js](https://img.shields.io/badge/Next.js-3b2a20?style=flat-square&logo=nextdotjs&logoColor=e9dfc7)
![TypeScript](https://img.shields.io/badge/TypeScript-2a211a?style=flat-square&logo=typescript&logoColor=e9dfc7)
![Kotlin](https://img.shields.io/badge/Kotlin-16130f?style=flat-square&logo=kotlin&logoColor=c5a059)
![Linux](https://img.shields.io/badge/Linux_Systems-16130f?style=flat-square&logo=linux&logoColor=c5a059)

---

## IV. Engineering Principles

1. **Local-First by Default:** Sensitive data (medical records, personal documents) belongs on `127.0.0.1`, not in third-party logs.
2. **Hardware-Aware Optimization:** Respect memory bandwidth, VRAM/RAM boundaries, and page-fault telemetry instead of assuming 80 GB datacenter GPUs.
3. **Verifiable &amp; Explainable:** Every inference pipeline ships with deterministic tests, measured benchmarks, or interpretable attributions.

<div align="center">
  <br />
  <img src="assets/divider.svg" alt="" width="65%" />
  <br />
  <sub><em>Crafted in the spirit of a midnight study — curious, rigorous, and built to run locally.</em></sub>
</div>
