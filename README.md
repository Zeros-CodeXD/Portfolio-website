# ZEROS — Software & AI Engineering Portfolio

Personal developer portfolio built with **Astro** and **Tailwind CSS v4**, deployed via GitHub Pages at [**zeros-codexd.github.io/Portfolio-website**](https://zeros-codexd.github.io/Portfolio-website/).

---

## Featured Projects Showcased

- **[Varmaan-24B](https://github.com/Zeros-CodeXD/Varmaan)** — `v0.3.0 (v19 SFT+DPO)` Devstral-24B coding agent CLI (`39/40` HumanEval, `41/50` MBPP+, `~20%` fewer steps, `30/30` tests) · [Q4_K_M GGUF](https://huggingface.co/ZerosCODEXD/varmaan-24b-v1-gguf) · [LoRA](https://huggingface.co/ZerosCODEXD/varmaan-24b-v1-lora).
- **[Varmaan-Decide](https://github.com/Zeros-CodeXD/Varmaan-Decide)** — Zero-config local secret redactor, prompt-injection firewall & router (`DeBERTa-v3-large v6`: `pii F1=0.9747`, `safety F1=0.9843`, `tier=86.77%`, `Tamarillo` `phi4_ood_test 94.83%`) · [HF Weights](https://huggingface.co/ZerosCODEXD/varmaan-decide-deberta-v3-large).
- **[PickFlow](https://github.com/Zeros-CodeXD/PickFlow)** — Deterministic TypeScript A/B merge-sort ranking web app with Undo and zero-backend sharing.
- **[Apex Titan AI](https://github.com/Zeros-CodeXD/Apex-Titan-AI)** — Privacy-first desktop financial terminal using `CustomTkinter`, `yfinance`, `mplfinance`, and local Ollama inference.
- **[Cyan AI Assistant](https://github.com/Zeros-CodeXD/Cyan-AI-Assistant)** — Fully offline voice assistant powered by local Ollama models and Piper TTS.
- **[Titan Forensics](https://github.com/Zeros-CodeXD/Titan-forensics)** — Macro-forensics financial dashboard built with Python, Streamlit, Supabase, and PostgreSQL.
- **Nexus V2 & Titan Intel API** — Async OSINT extraction tools and FastAPI domain intelligence endpoints.

---

## Tech Stack

- **Framework:** Astro `^7.0.6` (`@tailwindcss/vite ^4.3.2`)
- **Styling:** Tailwind CSS v4 + custom dark glassmorphic CSS tokens
- **Deployment:** Automated GitHub Actions workflow (`.github/workflows/deploy.yml`) -> GitHub Pages

---

## Local Development

Requires **Node.js `>=22.12.0`**.

```bash
git clone https://github.com/Zeros-CodeXD/Portfolio-website.git
cd Portfolio-website
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

---

## Project Structure

```text
Portfolio-website/
├── .github/workflows/deploy.yml   # GitHub Pages build & deploy pipeline
├── public/                        # Static favicons & assets
├── src/
│   ├── components/Chatbot.astro   # Floating assistant widget
│   ├── layouts/Layout.astro       # Shared page shell, nav & ambient canvas
│   ├── pages/
│   │   ├── index.astro            # Hero, featured strip & capabilities
│   │   ├── projects.astro         # Full project showcase cards
│   │   ├── services.astro         # Package offerings
│   │   ├── stack.astro            # Architecture & tooling stack
│   │   └── contact.astro          # Direct contact & inquiry form
│   └── styles/global.css          # Tailwind v4 entry & theme tokens
├── astro.config.mjs               # GitHub Pages site & base path config
└── package.json
```
