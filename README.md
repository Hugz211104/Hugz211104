# Hi, I'm Hưng (`Hugz211104`)

**AI Engineer & Full-Stack Developer** based in Ho Chi Minh City, Vietnam.

I build production-hardened **Applied AI / RAG / NLP & Computer Vision systems** (multi-tenant document intelligence, Hybrid Vector + BM25 RAG, ABSA, real-time local OCR) and **Full-Stack web & edge applications** (React, TypeScript, Cloudflare Workers/D1/Vectorize, PostgreSQL/Supabase).

- **Flagship Live AI SaaS:** [veridoc-ai.vhug.workers.dev](https://veridoc-ai.vhug.workers.dev)
- **Live POS / ERP SaaS:** [plastistock.pages.dev](https://plastistock.pages.dev)
- **Website / Blog:** [myblogs.vhug.workers.dev](https://myblogs.vhug.workers.dev)
- **Focus:** Applied AI Engineering, LLM Evaluation, Multi-Tenant Security, Full-Stack TypeScript

---

## Featured Projects

| Project | Domain | Stack | Engineering Highlights |
| --- | --- | --- | --- |
| **[VeriDoc AI](https://github.com/Hugz211104/VeriDocAI)** ([Live](https://veridoc-ai.vhug.workers.dev)) | Applied AI SaaS & Full-Stack | Cloudflare Workers, Workers AI (Llama 3.3, BGE-M3), Vectorize v2, D1, Supabase Auth, React 18, TypeScript | *Flagship Multi-Tenant Document Intelligence* — Server-side `toMarkdown` + LLM extraction, deterministic math & `(Tax ID, Invoice #)` dedup gate, `APPROVED` lock + audited `OWNER` reopen, tenant-isolated Hybrid RAG (Vectorize + RRF) with abstention, SSRF-safe HMAC-SHA256 webhooks, 8/8 security suite & 100-invoice CI eval gate (100% pass). |
| **[VietTrust-Ecom](https://github.com/Hugz211104/VietTrust-Ecom)** ([Live](https://viettrust-ecom.vhug.workers.dev)) | AI / NLP & Full-Stack | Python, FastAPI, PhoBERT, Scikit-learn, Cloudflare Workers | *Graduation Thesis* — Vietnamese e-commerce trust & review intelligence: 22-feature hybrid seeding/coin-spam detection + XAI, 6-aspect contrastive ABSA (`+7.6%` F1), Bayesian Trust Score & interactive OpenAPI edge dashboard. |
| **[PlastiStock](https://github.com/Hugz211104/plasticstock)** ([Live](https://plastistock.pages.dev)) | Full-Stack POS & ERP | React 19, TypeScript, Supabase PostgreSQL, Tailwind v4 | Atomic PL/pgSQL RPCs, deterministic row locking (`ORDER BY sku_id FOR UPDATE`), idempotency keys, Weighted Average Cost (WAC), 3-role RLS, multi-tab POS, dynamic VietQR & 80mm thermal receipts. |
| **[VH-trans-screen](https://github.com/Hugz211104/VH-trans-screen)** ([v1.2.0](https://github.com/Hugz211104/VH-trans-screen/releases/latest)) | Computer Vision / Desktop | Python, Local OCR, Win32 Overlay | Real-time Windows game screen translator with click-through transparent Vietnamese overlay, deduplication & native Windows release. |
| **[MyBlogs](https://github.com/Hugz211104/MyBlogs)** ([Live](https://myblogs.vhug.workers.dev)) | Edge Web & API | Astro, TypeScript, Cloudflare Workers & D1 | Personal tech blog & serverless edge API platform with zero-cost global edge deployment and D1 SQL database. |
| **[WEB-XR](https://github.com/Hugz211104/WEB-XR)** | 3D / WebXR | JavaScript, A-Frame (Three.js), Draco, Web Speech API | Interactive 3D Virtual Zoo with 10 `.glb` species, raycast inspection, spatial layout & offline Vietnamese voice narration. |
| **[gennews-flutter](https://github.com/Hugz211104/gennews-flutter)** | Mobile Full-Stack | Flutter, Dart, Firebase Auth, Cloud Firestore | Cross-platform social news app with user authentication, profiles, feed, search & Firestore security rules. |

### More Projects
- **[CIFAR-10-Image-Classification](https://github.com/Hugz211104/CIFAR-10-Image-Classification)** — Modular CNN image classification pipeline with Docker & evaluation reports.
- **[m25-prediction-project](https://github.com/Hugz211104/m25-prediction-project)** — PM2.5 air quality forecasting in Ho Chi Minh City using ML & PCA.
- **[codeloader_exe](https://github.com/Hugz211104/codeloader_exe)** & **[codeloader_apk](https://github.com/Hugz211104/codeloader_apk)** — Lightweight native Windows (C#, ~60 KB) & Android (Kotlin) utilities synced with a Cloudflare Workers API.

---

## Core Tech Stack

- **AI / ML & RAG:** Cloudflare Workers AI (Llama 3.3, BGE-M3), Vectorize, Hybrid RAG (RRF), LLM Evaluation, Python, NLP (ABSA, Spam Detection), Computer Vision (CNN, OCR), Scikit-learn
- **Frontend & Mobile:** React 18/19, TypeScript, Vite, Tailwind CSS, Astro, Flutter (Dart), Three.js / WebXR
- **Backend, DB & Edge:** Cloudflare Workers & D1, PostgreSQL, Supabase (Auth/JWKS, PL/pgSQL RPC, RLS), HMAC Webhooks, Firebase / Firestore
- **Other Languages & Tooling:** C#, Kotlin, SQL, Node Test Runner, Vitest, Docker, Git, GitHub Actions

---

## Open To
**AI Engineer**, **Full-Stack Developer**, and **Applied ML / Software Engineer** opportunities (full-time or freelance product delivery).
