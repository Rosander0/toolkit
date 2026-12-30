<div align="center">
  <h1>Personal File Toolkit</h1>
  <p><strong>Privacy-first file converter and PDF workbench running 100% in your browser.</strong><br/>Convert images, merge/split/rotate PDFs, and convert between images &amp; PDFs locally via WebAssembly and Web Workers — plus an optional hardened Gotenberg gateway for Office documents.</p>

  <p>
    <a href="https://toolkit-red-seven.vercel.app"><img src="https://img.shields.io/badge/Live_App-toolkit--red--seven.vercel.app-0F766E?style=flat-square&logo=vercel&logoColor=white" alt="Live App on Vercel" /></a>
    <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.8" />
    <img src="https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6.2" />
    <img src="https://img.shields.io/badge/Initial_Load-~6.5_kB_gzip-15803D?style=flat-square" alt="Initial Load 6.5 kB gzip" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-525252?style=flat-square" alt="MIT License" /></a>
  </p>

  <p>
    <a href="https://toolkit-red-seven.vercel.app">Live App</a> ·
    <a href="#tools">Tools</a> ·
    <a href="#architecture--security-model">Architecture</a> ·
    <a href="#quick-start">Quick Start</a> ·
    <a href="#deployment">Deployment</a> ·
    <a href="#project-layout">Layout</a> ·
    <a href="#testing">Testing</a>
  </p>
</div>

---

## Tools

| Tool | Execution | Capabilities |
| :--- | :--- | :--- |
| **Image Converter** | 100% Client-Side | Converts `PNG`, `JPG`, `WEBP`, `BMP`, `GIF`, `TIFF`, and experimental `HEIC` → `PNG`, `JPG`, `WEBP`, or `BMP` (custom 32-bit BGRA encoder). Multi-file drag-and-drop, white background flattening for transparent-to-JPG with lossy warning, and instant ZIP download via `fflate`. |
| **PDF Tools** | 100% Client-Side | High-fidelity thumbnail grid (`pdfjs-dist`), drag-to-reorder pages, individual or bulk `+90°` rotation, page removal, checkbox extraction, strict range splitting (`1-3, 5, 8`), and multi-PDF merging (`pdf-lib`). |
| **Images → PDF** | 100% Client-Side | Combines an ordered sequence of images into a single multi-page PDF with drag-to-reorder. |
| **PDF → Images** | 100% Client-Side | Renders PDF pages to `PNG` or `JPG` at selectable DPI (`72`, `150`, `300`) with ZIP packaging. |
| **Office → PDF** | Optional Server (Gotenberg) | Converts `DOCX`, `DOC`, `PPTX`, `PPT`, `XLSX`, `XLS`, `ODT`, `ODS`, `ODP`, `RTF`, and `TXT` to PDF via a passphrase-gated FastAPI + Gotenberg container. |

> [!NOTE]
> **Zero tracking, zero cookies.** Image and PDF tools never upload files anywhere. The Office → PDF tab displays an upfront notice (*"Files are uploaded to a server for this tool only"*) and keeps the bearer passphrase strictly in JS memory — never in `localStorage`, `sessionStorage`, cookies, or build assets.

---

## Architecture & Security Model

```mermaid
flowchart LR
  subgraph Browser["Browser (Vite + Vanilla TypeScript)"]
    IMG["Image Converter<br/>Canvas · UTIF · heic2any · BMP"]
    PDF["PDF Tools &amp; Cross-Convert<br/>pdf-lib · pdfjs-dist · fflate"]
    OFF["Office -> PDF Tab<br/>In-memory Bearer passphrase"]
  end

  subgraph Container["Optional Office Container (office-service/)"]
    GW["FastAPI Gateway<br/>Rate limit · Constant-time auth<br/>25 MB cap · Max 2 concurrent<br/>Extension allowlist · Metadata-only logs"]
    GOT["Gotenberg v8.17.2<br/>127.0.0.1:3000 LibreOffice"]
  end

  OFF -->|"HTTPS Bearer Auth"| GW
  GW --> GOT
```

- **Strict CSP &amp; Headers (`vercel.json` / `netlify.toml`):** Enforces `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Permissions-Policy`, `object-src 'none'`, `frame-ancestors 'none'`, and `worker-src 'self' blob:`.
- **Lazy-Loaded Heavy Chunks:** Initial shell is **~6.45 kB gzipped** (`index.html` + CSS + entry JS); `pdfjs-dist`, `pdf-lib`, `heic2any`, `utif`, and `fflate` load on demand when their tool tab is opened.

---

## Quick Start

### Frontend (Image & PDF tools work standalone)

```bash
git clone https://github.com/Rosander0/toolkit.git
cd toolkit
npm install
npm run dev
```

Open **`http://127.0.0.1:5173/`**.

### Optional: Local Office Gateway (`office-service/`)

```bash
cd office-service
docker build -t toolkit-office .
docker run -p 8000:8000 \
  -e SERVICE_PASSPHRASE="your-strong-passphrase" \
  -e ALLOWED_ORIGIN="http://127.0.0.1:5173,http://localhost:5173" \
  toolkit-office
```

Set `VITE_OFFICE_SERVICE_URL=http://127.0.0.1:8000` in your frontend environment to connect the **Office → PDF** tab.

---

## Testing

```bash
npm run build        # TypeScript check (tsc) + production Vite build
npm test             # Unit tests (Vitest: batch, BMP encoder, PDF ops, registry)
npm run test:e2e     # End-to-end browser tests (Playwright across e2e/phase*.spec.ts)
```

For the FastAPI gateway:

```bash
cd office-service
pip install -r requirements.txt
pytest test_gateway.py
```

---

## Project Layout

| Path | Responsibility |
| :--- | :--- |
| `src/main.ts`, `src/registry.ts`, `src/style.css` | App shell, tab routing, and lazy tool registry |
| `src/tools/` | UI views for `imageConverter`, `pdfTools`, `imagesToPdf`, `pdfToImages`, `officeToPdf` |
| `src/services/` | Core client-side engines (`imageService`, `pdfService`, `crossService`) |
| `src/utils/bmpEncoder.ts` | Zero-dependency 32-bit BGRA BMP encoder |
| `office-service/` | Hardened FastAPI proxy + Gotenberg `Dockerfile` + `test_gateway.py` |
| `tests/`, `e2e/` | Vitest unit tests and Playwright E2E specs |
| `vercel.json`, `netlify.toml` | Security headers (CSP) and SPA rewrite rules |

---

## Deployment

### Frontend (Vercel or Netlify)
Import **`Rosander0/toolkit`** in Vercel or Netlify — both pick up `npm run build` / `dist` and the security headers in [`vercel.json`](vercel.json) / [`netlify.toml`](netlify.toml) automatically. Add `VITE_OFFICE_SERVICE_URL` if deploying the Office gateway.

<details>
<summary><strong>Office Service Hosting Comparison &amp; Hugging Face Spaces Steps</strong></summary>

Gotenberg runs headless LibreOffice, which needs >512 MB RAM for large spreadsheets or decks:

| Platform | Free Tier | Fit for Gotenberg |
| :--- | :--- | :--- |
| **Hugging Face Spaces (Docker SDK)** | **16 GB RAM**, 2 vCPUs ($0/mo, sleeps after 48h idle) | **Recommended** — eliminates LibreOffice OOM kills |
| **Render** | 512 MB RAM ($0/mo, sleeps after 15m) | Marginal — 512 MB can OOM on complex decks |
| **Fly.io** | Paid (~$6.70/mo for 1 GB RAM) | Good paid option |

To deploy to Hugging Face Spaces: create a blank **Docker** Space, set Secret `SERVICE_PASSPHRASE` and Variables `ALLOWED_ORIGIN`, `MAX_CONCURRENT_CONVERSIONS=2`, `MAX_UPLOAD_SIZE_MB=25`, and push `office-service/` to the Space Git remote.

</details>

<details>
<summary><strong>Production Bundle Breakdown &amp; Dependency Licenses</strong></summary>

| Asset | Raw | Gzip | Loading |
| :--- | ---: | ---: | :--- |
| Initial shell (`index.html` + CSS + entry JS) | ~18.9 kB | ~6.45 kB | Initial load |
| Tool views (`imageConverter`, `pdfTools`, cross, office) | ~44.7 kB | ~14.9 kB | Lazy per tab |
| `fflate` / `utif` / `pdfjs` / `pdflib` / `heic` / worker | ~3.54 MB | ~1.03 MB | Lazy on demand |
| **Total `dist/`** | **3.60 MB** | **~1.05 MB** | Well under 10 MB per-file limits |

Dependencies: `pdf-lib` (MIT), `pdfjs-dist` (Apache-2.0), `fflate` (MIT), `utif` (MIT), `heic2any` (MIT), `vite` (MIT), `typescript` (Apache-2.0), `vitest` (MIT), `@playwright/test` (Apache-2.0), `gotenberg` (MIT), `fastapi` (MIT), `uvicorn` (BSD-3-Clause), `httpx` (BSD-3-Clause).

</details>

### Known Limitations
- **200 MB per-file client cap** on image/PDF tools to prevent browser tab OOM on mobile devices.
- **HEIC decoding** runs client-side in WASM (~2–5s for 48MP mobile photos).
- **Office cold starts** on free container tiers can take 30–60s after idle; the UI displays progress and a cancel button.

## License

[MIT](LICENSE)
