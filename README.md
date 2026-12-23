# InterviewHub
A static recruitment dashboard for a university project. No dependencies or paid hosting.

## Publish free on GitHub Pages
1. Create a public repository named InterviewHub on github.com.
2. Extract the ZIP and upload index.html, style.css, app.js and README.md to the repository root.
3. Open Settings > Pages. Select Deploy from a branch, main, / (root), then Save.
4. Open https://YOUR-USERNAME.github.io/InterviewHub/ after deployment.

## Features
Candidate creation, editing and deletion; interview formats; custom question library; answers and notes; five evaluation criteria; reports and CSV comparison; dark mode. For video, paste an existing meeting URL. Written answers are recorded locally by the interviewer.

## Limitations
LocalStorage is browser-specific and not secure storage. No authentication, shared database, remote submissions, or built-in video calling. Use fictional data only. Clearing browser storage removes records. Export reports before clearing. GitHub Pages requires no backend. For local testing use a local HTTP server (python -m http.server 8000) and open localhost:8000.

## AI interview studio (v2)
Open AI interview studio from the sidebar. Upload a text-based PDF, DOCX or TXT CV, review extracted text, choose interviewer or candidate practice, and enter the current question. PDF/DOCX parsing uses pinned CDN libraries and requires internet; manual paste is available. No OCR. Obtain consent before recording or transcribing. Recording captures the microphone, not remote meeting audio directly. Download audio and transcript before leaving; studio data is temporary. Speech recognition depends on browser support and may send audio to the browser vendor. On-device AI uses the experimental browser LanguageModel API where supported; it may require a model download and compatible hardware. Otherwise copy the generated prompt into an authorized AI assistant manually. No API keys or paid backend are included. AI output may be inaccurate; verify reference answers and make hiring decisions yourself. Use fictional data for the university demo. GitHub Pages HTTPS supports microphone access. Existing candidate records remain in localStorage; no shared database or authentication.

## v3
Generate a CV-based plan in AI interview studio. Chrome Prompt API is device-dependent; use Copy generation prompt and import JSON as a fallback. Plans are held in memory; export before refreshing. Reference answers require human verification. Recording and transcription require consent.
