<div align="center">
  <img src="assets/banner.svg" alt="Priyanshu Sinha — AI Systems & Local Inference Engineer" width="100%" />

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

### 1. [`mgmoe`](https://github.com/S1nhaPriyanshu/mgmoe) — *Flagship · LLM Systems &amp; Medical AI*
**Local-first MedGemma 2 (E4B &amp; 26B MoE) hybrid VRAM/RAM launcher, binary GGUF inspector, MCP server &amp; desktop app for 8 GB consumer GPUs.**
- **Hybrid MoE Offloading:** Pins embeddings, attention, routers, and KV cache on an 8 GB GPU while offloading routed experts (`-ncmoe`) to host RAM — sustaining **16.35 tok/s** decode on `26B-A4B (UD-Q3_K_XL)` on an RTX 4070 Laptop.
- **Fast Binary GGUF Parser:** Custom `struct` reader that skips 262k-token Gemma 4 vocab arrays in **~110 ms** (90× faster than `GGUFReader`, zero `mmap` leaks).
- **Systems Guardrails:** `/proc/<pid>/stat` major page-fault (`majflt/s`) SSD-thrash detection, Intel P-core `taskset` pinning, loopback-only (`127.0.0.1`) OpenAI proxy, Antigravity MCP server, and a Svelte 5 + GSAP desktop UI.

---

### 2. [`fake-news-detector`](https://github.com/S1nhaPriyanshu/fake-news-detector) — *Applied NLP &amp; Explainable AI*
**Fake News &amp; Disinformation Intelligence Engine using NLP, live URL scraping, LIME explainability, and multi-tier source verification.**
- Combines classical/statistical NLP pipelines (`scikit-learn`) with **LIME** local interpretable explanations so every prediction surfaces word-level attribution rather than a black-box score.

---

### 3. [`doc-reader`](https://github.com/S1nhaPriyanshu/doc-reader) — *Computer Vision &amp; Neural OCR*
**100% Local-First Universal Document Reader, 11+ Format Converter &amp; Neural OCR Studio (Web/PWA + Android).**
- Runs **Tesseract.js v7 (WASM)** and a client-side **Computer Vision preprocessing pipeline** entirely in-browser / on-device with zero cloud uploads.

---

### 4. [`MEDILOCK`](https://github.com/S1nhaPriyanshu/MEDILOCK) — *Healthcare Systems &amp; IoT*
**Smart IoT Pill Box &amp; Mobile Healthcare Ecosystem (Kotlin / Android).**
- Bridges embedded hardware medication adherence tracking with a native Android companion app.

---

## II. Engineering &amp; Developer Tooling

| Repository | Focus | Stack |
| --- | --- | --- |
| [`frontend-scraper`](https://github.com/S1nhaPriyanshu/frontend-scraper) | Extract design tokens, typography, animations &amp; assets into an editable ZIP | TypeScript |
| [`Image-file-converter`](https://github.com/S1nhaPriyanshu/Image-file-converter) | Batch image &amp; `.DNG` RAW camera converter with retro synthwave UI | React · Python |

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
![TypeScript](https://img.shields.io/badge/TypeScript-3b2a20?style=flat-square&logo=typescript&logoColor=e9dfc7)
![Kotlin](https://img.shields.io/badge/Kotlin-2a211a?style=flat-square&logo=kotlin&logoColor=e9dfc7)
![Linux](https://img.shields.io/badge/Linux_Systems-16130f?style=flat-square&logo=linux&logoColor=c5a059)

---

## IV. Engineering Principles

1. **Local-First by Default:** Sensitive data (medical records, personal documents) belongs on `127.0.0.1`, not in third-party logs.
2. **Hardware-Aware Optimization:** Respect memory bandwidth, VRAM/RAM boundaries, and page-fault telemetry instead of assuming 80 GB datacenter GPUs.
3. **Verifiable &amp; Explainable:** Every inference pipeline ships with deterministic tests, benchmarks, or interpretable attributions.

<div align="center">
  <br />
  <img src="assets/divider.svg" alt="" width="65%" />
  <br />
  <sub><em>Crafted in the spirit of a midnight study — curious, rigorous, and built to run locally.</em></sub>
</div>
