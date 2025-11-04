# AI Resume Analyzer — Project Report

## Abstract
This report summarizes the AI Resume Analyzer ("AI Resume Builder") project. The application helps users build, export, and optimize resumes, evaluates compatibility with Applicant Tracking Systems (ATS), and provides a voice-enabled mock interview experience. The project is a full-stack web app with a React + TypeScript frontend and a Node.js + Express backend that uses heuristic NLP techniques (keyword matching, regex-based extraction, and templates) to generate interview questions and ATS feedback. Voice is implemented using the browser Web Speech API for both TTS and speech-to-text.

## Introduction
The modern hiring process relies heavily on automated tools such as ATS and virtual interviews. Job seekers face difficulty ensuring their resumes are discoverable by these systems and preparing for interviews tailored to their experience. This project addresses two primary problems:

- Problem 1: Many resumes are poorly optimized for ATS parsing (missing keywords, poor structure), causing qualified candidates to be filtered out.
- Problem 2: Candidates need realistic, personalized interview practice, including voice interaction and tailored technical/behavioral questions.

The AI Resume Analyzer provides an integrated solution: a resume builder, ATS analyzer, PDF export, and a mock-interview module that uses resume content to generate questions and evaluate spoken answers.

## Background and Technologies
This section lists the core frontend and backend technologies, rationale, and relevant libraries used in the project.

### Frontend Technologies
- React (TypeScript) — component-based UI and app logic.
- Vite — development/build tool (fast dev server and HMR).
- Tailwind CSS — utility-first styling; configured with `darkMode: 'class'` in `tailwind.config.js`.
- framer-motion — UI animations for polished interactions.
- lucide-react — iconography.
- html2canvas + jsPDF — client-side PDF export (alternative to server-side PDF generation).
- Web Speech API (browser) — SpeechSynthesis (TTS) and SpeechRecognition (voice-to-text) used in mock interviews.
- @supabase/supabase-js — included dependency (project primarily uses JWT backend auth, but Supabase client is present in frontend dependencies).

Key frontend files:
- `frontend/src/main.tsx` — React entry.
- `frontend/src/App.tsx` — main application component.
- `frontend/src/pages/MockInterviewPage.tsx` — TTS & SpeechRecognition, evaluation heuristics, session management.
- `frontend/src/components/AIInterviewerAvatar.tsx` — avatar visuals during TTS.

### Backend Technologies
- Node.js + Express — REST API server.
- MongoDB + Mongoose — persistence for resumes, users, interview sessions.
- multer — file uploads for resumes.
- pdf-parse & mammoth — extract text from PDF and DOCX files respectively.
- pdfkit — server-side PDF generation/export.
- jsonwebtoken (JWT) & bcryptjs — authentication and password hashing.
- cors, dotenv, morgan, uuid — misc. middleware/utilities.

Key backend files:
- `backend/server.js` — app entry, mongoose connection, route mounting.
- `backend/routes/ats.js` — resume upload, text extraction, heuristic NLP analysis, question generation endpoint (`/api/ats/analyze`).
- `backend/routes/resume.js` — resume CRUD and export endpoints.
- `backend/models/*.js` — Mongoose models for `Resume`, `User`, `InterviewSession`.

### NLP and Voice (Details)
- NLP approach: rule-based and heuristic. No LLM or cloud NLP service is used in the codebase.
  - Text extraction: PDFs parsed with `pdf-parse`, DOCX parsed with `mammoth`.
  - Keyword matching: `SKILLS_DATABASE` in `backend/routes/ats.js` categorizes known skills (programming, frontend, backend, database, cloud, devops, tools, methodologies, soft skills).
  - Regex and heuristics: extract names, years of experience, bullets, project or achievement lines, metrics (percentages, currency), section headers.
  - Scoring & analysis: `analyzeTextQuality` computes word/sentence counts, bullets, section counts; `extractSkills` finds skills and total skill count.
  - Question generation: `generateQuestionsFromText` synthesizes HR, technical, project, internship, certification, and skills-based questions based on parsed content and job description.
- Voice/TTS: The frontend uses the Web Speech API for TTS (SpeechSynthesis) and speech recognition (SpeechRecognition). This enables low-latency, client-side voice interaction but has cross-browser support limitations (best in Chromium-based browsers).
- gTTS / cloud TTS: The project does not integrate server-side gTTS or cloud TTS services. The repository contains an Instructions doc that discusses Web Speech API vs cloud TTS alternatives but the implementation uses browser-native TTS.

## Methodology
This section outlines how the project processes input (resume + optional JD), produces outputs (questions, ATS insights, PDF), and how voice interaction is handled.

1. Input capture
   - Users build or upload a resume (PDF, DOCX, or plain text) via the frontend.
   - Optionally, users supply a job description (JD) for targeted question generation.

2. Server-side extraction & analysis
   - The frontend posts the resume file (multipart/form-data) and JD to `POST /api/ats/analyze`.
   - Server extracts raw text using `pdf-parse` for PDFs and `mammoth` for DOCX.
   - The text is analyzed:
     - `extractSkills` matches tokens from `SKILLS_DATABASE`.
     - `analyzeTextQuality` computes structural metrics (word count, sentences, bullets).
     - Regex patterns detect years of experience and key projects/achievements.
     - `generateQuestionsFromText` produces categorized question arrays and picks candidateName if detected.

3. Frontend interview flow
   - The returned question set is stored in `sessionStorage` and used to drive the mock interview.
   - The frontend uses the Web Speech API to read questions aloud (TTS) and to capture spoken responses (speech recognition).
   - After each answer, client-side heuristics (`evaluateAnswer`) compute a score from 1–10 by checking length, metrics, STAR keywords, action verbs, and numbers.
   - The session accumulates per-question feedback: score, strengths, and suggested improvements.

4. PDF export & persistence
   - Resumes can be saved to MongoDB (via resume routes) and exported to PDF server-side using `pdfkit` (served from `public/exports`).
   - Frontend also offers client-side export via html2canvas + jsPDF.

5. Results & reporting
   - After the mock interview, the frontend compiles an Interview Report with average score, duration, per-question analyses, and recommendations. Sessions can be saved to the user's history when authenticated.

## Results
The system produces several tangible outputs useful for users and evaluators:

- ATS Analysis Report (server returns):
  - Detected skills categorized by domain (frontend/backend/database/cloud/etc.) and total skill count.
  - Text quality metrics: word count, sentence count, bullets, detected sections.
  - Candidate experience estimate (entry/intermediate/senior) based on detected years of experience.
  - Suggested improvements and highlights (e.g., missing keywords vs. JD).

- Interview Question Set (frontend):
  - Categorized questions (HR, technical, project, internships, certifications, skills).
  - Personalized phrasing (includes candidate first name if detected).
  - Mode selection: HR-only, Technical-only, or Full (combined) interview lists.

- Mock Interview Evaluation (frontend):
  - Per-question score (1–10) computed heuristically.
  - Auto-generated strengths and improvement suggestions (STAR usage, metrics, action verbs).
  - Final report with average score and grade (A/B/C/D) and session duration.

- Resume export: PDF URL for downloaded resume (server-side `pdfkit` export), and client-side PDF via html2canvas + jsPDF.

## Limitations
- NLP is rule-based: the heuristic approach is fast and deterministic but less flexible than LLM-based approaches for nuanced understanding or paraphrase handling.
- No LLM integration: The codebase does not use OpenAI, Anthropic, or other LLM SDKs (though docs mention possible future integration). For more advanced suggestions or generated content, integrating an LLM would be necessary.
- TTS/browser support: Web Speech API is not uniformly supported across all browsers (notably limited support in Firefox and older Safari). For consistent TTS across clients, a server-side or cloud TTS fallback is recommended.
- Secrets in repo: `backend/.env` contains a MongoDB URI and JWT secret. This is a security risk and should be remediated.

## Security & Recommendations
- Immediately rotate and remove credentials found in `backend/.env`.
- Add `backend/.env` to `.gitignore` and replace the file in the repo with `backend/.env.example` containing placeholders:
  - PORT=
  - MONGODB_URI=
  - JWT_SECRET=
- Use environment secret storage (CI secrets, hosting env variables) for production.
- Validate and sanitize uploaded files and inputs; add size limits and filetype checks (multer options are present but review limits).

## Suggested Next Steps
- Integrate an LLM (OpenAI or similar) for improved question generation, answer evaluation, and personalized suggestions. Keep LLM calls server-side and rate-limited.
- Add an optional cloud TTS fallback (e.g., Google Cloud TTS, Amazon Polly) for browsers without Web Speech API.
- Add unit/integration tests for parsing, `extractSkills`, and question generation logic.
- Create `backend/.env.example` and update `.gitignore` to exclude `.env` from commits.
- Add a short automated smoke test (npm script) to validate server start and a minimal API response.

## How to run (PowerShell)
Open two PowerShell windows.

Backend:

```powershell
cd "c:\Users\sivak\Downloads\AI-Resume-Analyzer-main\AI-Resume-Analyzer-main\backend"
npm install
# create .env (do not commit real secrets)
# Example .env contents (use environment secrets in production):
# PORT=5001
# MONGODB_URI=your_mongodb_uri
# JWT_SECRET=your_jwt_secret
npm run dev
```

Frontend:

```powershell
cd "c:\Users\sivak\Downloads\AI-Resume-Analyzer-main\AI-Resume-Analyzer-main\frontend"
npm install
npm run dev
```

Visit the Vite dev URL (commonly http://localhost:5173) and the backend on the configured PORT (default 5001).

## Appendix: Key implementation pointers
- ATS logic: `backend/routes/ats.js` — responsible for file upload, text extraction (pdf-parse/mammoth), skill extraction, quality analysis, and question generation.
- Mock interview & voice: `frontend/src/pages/MockInterviewPage.tsx` — uses TTS (SpeechSynthesis), SpeechRecognition, `evaluateAnswer` heuristic, session storage and report generation.
- Resume export: `backend/routes/resume.js` (server-side `pdfkit`) and client-side html2canvas + jsPDF.

---

Report generated from the project codebase on 2025-11-01.
