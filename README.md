<p align="center">
  <img src="assets/hero-banner.svg" alt="Tushar Jadhav — Full-Stack Developer, Python Backend, Applied AI Engineer" width="100%" />
</p>

<h1 align="center">Hi, I'm Tushar Jadhav</h1>

<p align="center">
  <strong>Full-Stack Developer | Python Backend | Applied AI Engineer</strong><br/>
  B.Tech Computer Science &amp; Engineering (Expected 2027) · Pune, Maharashtra, India
</p>

<p align="center">
  I build full-stack web applications, Python backends, AI-powered products, and computer-vision systems focused on solving practical problems.
</p>

<p align="center">
  <a href="https://portfolio-xcqa.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-portfolio--xcqa.vercel.app-6366F1?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/Tusharjadhav2316-dev"><img src="https://img.shields.io/badge/GitHub-Tusharjadhav2316--dev-0F172A?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/tushar-jadhav-2316tj"><img src="https://img.shields.io/badge/LinkedIn-tushar--jadhav--2316tj-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:tushar.jadhav2316@gmail.com"><img src="https://img.shields.io/badge/Email-tushar.jadhav2316%40gmail.com-8B5CF6?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## About Me

- **Education:** B.Tech in Computer Science & Engineering (Graduating 2027), based in **Pune, Maharashtra, India**.
- **Engineering Focus:** Full-stack TypeScript & React/Next.js products paired with asynchronous Python/FastAPI backends, deterministic validation engines, RAG pipelines, and OpenCV vision workflows.
- **Collaboration Experience:** Active contributor via feature branches, pull requests, database migrations, and integration test suites on multi-contributor backend repositories.

---

## Technology Stack

| Domain | Verified Technologies |
| :--- | :--- |
| **Languages** | `Python` · `TypeScript` · `JavaScript` · `SQL` |
| **Frontend** | `React` · `Next.js` · `Vite` · `Tailwind CSS` · `React Flow` |
| **Backend** | `FastAPI` · `Node.js` · `FastMCP` · `WebSockets` |
| **Databases** | `PostgreSQL` · `SQLAlchemy` · `Firebase Firestore` · `SQLite` |
| **AI & Computer Vision** | `OpenCV` · `CrewAI` · `RAG` · `Groq` · `OpenRouter` · `Gemini` · `Sarvam AI` |
| **Tools** | `Git` · `GitHub` · `Docker` · `GitHub Actions` · `pytest` · `Vercel` |

---

## Featured Projects

### 01. [HireLens AI](https://github.com/Tusharjadhav2316-dev/Hirelens_AI) · [Live Demo](https://hirelens-ai-three.vercel.app/)
> Full-stack AI career platform combining an interactive A4 resume builder, deterministic ATS scoring, JD matching, and a multi-agent CrewAI microservice.

- **Stack:** `Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS` · `Firebase` · `FastAPI` · `CrewAI` · `OpenRouter` · `Sarvam AI`
- **Highlights:**
  - Separates rule-based ATS & keyword alignment scoring from LLM-generated resume insights and cover letters.
  - Connects the Next.js frontend to a Python FastAPI + CrewAI streaming microservice via short-lived HS256 internal JWTs, backed by 29 `pytest` modules.
  - Includes a multimodal Interview Trainer and DOCX/PDF client-side resume export.

---

### 02. [Swastik](https://github.com/Tusharjadhav2316-dev/swastik) · [Live Demo](https://swastik-green.vercel.app/)
> Personalized voice-first AI student assistant combining a Next.js 16 command interface with a Python FastMCP tool server.

- **Stack:** `Next.js 16` · `React` · `TypeScript` · `Tailwind CSS` · `Framer Motion` · `Python` · `FastMCP` · `FastAPI` · `Groq` · `Sarvam AI` · `Firebase`
- **Highlights:**
  - Integrates Sarvam STT/TTS (`saaras:v3` / `bulbul:v3`) and Groq LLM reasoning with a modular 11-domain FastMCP tool server.
  - Implements IndexedDB offline response caching and a client-side privacy mode that blocks outbound network requests.
  - Provides unified student workflows for DSA practice, tasks/reminders, market charts, and world briefings.

---

### 03. [AI Auto Inspection](https://github.com/Tusharjadhav2316-dev/ai-auto-inspection)
> Calibrated OpenCV industrial visual inspection system that validates manufactured part dimensions against engineering tolerances.

<table>
  <tr>
    <td width="55%" valign="top">
      <p><strong>Stack:</strong> <code>Python</code> · <code>OpenCV</code> · <code>NumPy</code> · <code>SciPy</code> · <code>scikit-image</code> · <code>PyTesseract</code> · <code>pdfplumber</code> · <code>Streamlit</code> · <code>pytest</code></p>
      <ul>
        <li>Parses engineering drawing PDFs and extracts dimensional tolerances with OCR.</li>
        <li>Performs edge/contour measurement and pixel-to-millimeter calibration to emit <code>PASS</code> / <code>FAIL</code> verdicts.</li>
        <li>Saves 5-stage visual audit traces and won <strong>3rd Place at TE Connectivity AI Cup 2026</strong> (Team AIvengers).</li>
      </ul>
    </td>
    <td width="45%" align="center">
      <img src="https://raw.githubusercontent.com/Tusharjadhav2316-dev/ai-auto-inspection/main/outputs/visuals/5_result.png" alt="AI Auto Inspection Visual Output" width="100%" />
      <sub>Sample annotated inspection output from <code>outputs/visuals/5_result.png</code></sub>
    </td>
  </tr>
</table>

---

### 04. [Diagravix AI](https://github.com/Tusharjadhav2316-dev/diagravix-ai) · [Live Demo](https://diagravix-ai.vercel.app/)
> Natural-language-to-diagram generation platform with an interactive React Flow editor and multi-format exports.

<table>
  <tr>
    <td width="55%" valign="top">
      <p><strong>Stack:</strong> <code>Next.js 16</code> · <code>React 19</code> · <code>TypeScript</code> · <code>React Flow</code> · <code>Zustand</code> · <code>Zod</code> · <code>Groq</code> · <code>Gemini</code> · <code>Firebase</code> · <code>FastAPI</code></p>
      <ul>
        <li>Generates Zod-validated diagram graphs using Groq primary with Gemini 2.5 Flash fallback and IP rate limiting.</li>
        <li>Supports interactive editing across Flowchart, UML Class, ER, Sequence, and Mind Map diagrams.</li>
        <li>Exports diagrams to PNG, SVG, PDF, Mermaid, PlantUML, and JSON with Firebase public share links.</li>
      </ul>
    </td>
    <td width="45%" align="center">
      <img src="https://raw.githubusercontent.com/Tusharjadhav2316-dev/diagravix-ai/main/public/og-image.png" alt="Diagravix AI Preview" width="100%" />
      <sub>Diagravix AI product preview (<code>public/og-image.png</code>)</sub>
    </td>
  </tr>
</table>

---

### 05. [AirSense](https://github.com/Tusharjadhav2316-dev/AirSense) · [Live Demo](https://frontend-bice-xi-29.vercel.app/)
> AI air-quality health reasoning assistant transforming live Open-Meteo telemetry into personalized, WHO/EPA-grounded action plans.

- **Stack:** `React 19` · `TypeScript` · `Vite` · `Tailwind CSS` · `TanStack React Query` · `FastAPI` · `SQLAlchemy` · `Open-Meteo` · `OpenRouter`
- **Highlights:**
  - Ingests live coordinate-first air-quality and weather data from Open-Meteo across independent dashboard, alert, and home locations.
  - Grounds health guidance in WHO/EPA RAG sources with deterministic fallback across 5 canonical sensitivity profiles (`none`, `asthma`, `elderly`, `child`, `outdoor_worker`).
  - Secures accounts with JWT + Google OAuth, SQLAlchemy persistence, and 115 backend tests across 15 `pytest` modules.

---

## Achievements

- **3rd Place — TE Connectivity AI Cup 2026 (Team AIvengers):** Co-engineered [AI Auto Inspection](https://github.com/Tusharjadhav2316-dev/ai-auto-inspection), an automated engineering-drawing parser and calibrated OpenCV tolerance inspection pipeline built by a 6-member student team with 3 industry mentors.

---

## Engineering Experience & Team Contributions

### [AlgoTrade-Pro](https://github.com/Santan-kumar01/AlgoTrade-Pro) · Team Backend Project *(Maintained by [@Santan-kumar01](https://github.com/Santan-kumar01))*
Asynchronous algorithmic trading simulator backend (`FastAPI`, `PostgreSQL`, `SQLAlchemy 2.x`, `Alembic`, `pytest`).
- **Verified Merged Pull Requests:** [`#4`](https://github.com/Santan-kumar01/AlgoTrade-Pro/pull/4) · [`#7`](https://github.com/Santan-kumar01/AlgoTrade-Pro/pull/7) · [`#12`](https://github.com/Santan-kumar01/AlgoTrade-Pro/pull/12) · [`#14`](https://github.com/Santan-kumar01/AlgoTrade-Pro/pull/14) · [`#16`](https://github.com/Santan-kumar01/AlgoTrade-Pro/pull/16) · [`#20`](https://github.com/Santan-kumar01/AlgoTrade-Pro/pull/20)
- **Contributions:** Implemented atomic BUY and SELL execution services, row-locking concurrency protection and rollback handling, transaction history and holdings endpoints, async external asset pricing, WebSocket simulated price streaming, and regression/benchmark test suites.

---

## Current Focus

- Deepening asynchronous backend reliability, concurrency testing, and cryptographic transaction verification workflows on **AlgoTrade-Pro**.
- Expanding automated test coverage and clean production documentation across full-stack TypeScript and FastAPI projects.

---

## Connect

- **Portfolio:** [https://portfolio-xcqa.vercel.app/](https://portfolio-xcqa.vercel.app/)
- **GitHub:** [https://github.com/Tusharjadhav2316-dev](https://github.com/Tusharjadhav2316-dev)
- **LinkedIn:** [https://www.linkedin.com/in/tushar-jadhav-2316tj](https://www.linkedin.com/in/tushar-jadhav-2316tj)
- **Email:** [tushar.jadhav2316@gmail.com](mailto:tushar.jadhav2316@gmail.com)
