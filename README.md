<h1 align="center">Hi, I'm Abdelrahman El Sayed 👋</h1>
<h3 align="center">AI Engineer · LLMs · Clinical AI · Speech-to-Text · Backend Systems</h3>
 
<p align="center">
  <a href="mailto:abdelrahmanelsayed877@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/abdelrahman-elsayed-6054b923b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Giza,_Egypt-555555?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location"/>
</p>
 
---
 
## 🧠 About Me
2 YOE AI Engineer.
I design, build and deploy **production AI systems**, from LLM integration and speech-to-text pipelines to the backend services that run them.
 
- 🔭 **AI Engineer at [Thotron](#)** (Aug 2025 – present): Python AI services in FastAPI and Flask-RESTX, run from an ASP.NET Core backend on Azure and DigitalOcean
- 🏆 **Lead developer of AI FrienDoc**, an AI clinical assistant for Egyptian Arabic consultations that won **1st place and a 100,000 EGP prize at CU-AI Nexus 2026** (Cairo University)
- 👨‍🏫 I mentor an intern team: reviewing PRs, merging features and coaching on code quality
- 🎓 B.Sc. in Computers & AI (AI major), **Cairo University**, GPA 3.69 / 4.0
- ⚡ I like owning AI pipelines end to end and fixing hard production problems
 
---
 
## 🚀 Featured Projects
 
### 🩺 AI FrienDoc (Yashfii): AI Clinical Assistant · 🥇 1st Place, CU-AI Nexus 2026
A FastAPI + React assistant that listens to doctor–patient consultations in Egyptian Arabic and turns them into clinical documentation.
 
- Live and uploaded **speech-to-text**, AI **doctor/patient speaker labeling**, real-time suggested follow-up questions
- Generates **SOAP notes, differential diagnoses and prescriptions**, with PDF export for prescriptions, labs and radiology
- **WhatsApp Web import** with Playwright: isolated per-user browser sessions, LRU eviction, idle cleanup and timeouts
- Visible AI failures: retries on unparseable model JSON, honest `502`s on failed drug-safety checks, and per-session token usage logged to Supabase
- Split a monolithic API into modular routers; **GitHub Actions CI/CD** to Azure App Service and Static Web Apps with staging and production branches
 
🔗 [Live demo](https://doctor.yashfii.com/)
 
<details>
<summary><b>Two more AI FrienDoc editions</b></summary>
 
#### 🎓 KACRII: Resident-Training Edition
- 5-step teaching workflow: house officers interview patients with AI transcription, residents give a **blind diagnosis**, then the full AI analysis is revealed
- An **AI judge** compares human and AI diagnoses; JSON session export, step locking, auth and a dashboard
 
🔗 [Live demo](https://doctor.yashfii.com/from/thursday)
 
#### 🏥 Alameda: Multi-Portal Clinic Edition
- Doctor, patient, researcher and admin portals
- **Per-account model switching**: admins assign each clinician a diagnosis LLM (Gemma 4 31B, local Ollama, Gemini 3.1 Pro on Vertex AI) and a speech-to-text provider (Gemini Live, Web Speech, faster-whisper), with automatic Whisper fallback
- Supabase Auth with admin approval, token refresh, role-based FastAPI guards and a SQLAlchemy layer on Postgres
- AI-generated patient-history infographics with Gemini image generation
 
🔗 [Live demo](https://doctor.yashfii.com/from/ashy)
</details>
 
### 🎬 Thotron AI-NVC: AI Video Generation Platform
End-to-end system that generates videos from **text prompts, PDFs and structured scenes**, including avatar-based video.
- Production APIs for prompt-to-scenes, PDF-to-scenes and avatar video generation
- **Celery + Redis** for long-running jobs, Dockerized on DigitalOcean
- Handled third-party API failures, bot detection and infrastructure limits in production
 
🔗 [Live demo](https://ai-nvc-fgdgfhggangsa6fq.canadacentral-01.azurewebsites.net/landing)
 
### 🗺️ Thotron Maps: AI-Powered Collaborative Mind-Mapping
- Similarity-based node search, AI node grouping and voice-recorded node creation
- "Ask Audience" Q&A rooms linked to map nodes; deployed on Azure App Service
 
### 🎙️ YouTube Transcription Pipeline
- Transcription with **OpenAI Whisper**, with fallbacks for API failures and bot detection
- Extended with **Azure AI Speech batch transcription and speaker diarization**: yt-dlp + FFmpeg extraction, staged in Azure Blob via SAS URLs, run from a C# backend
 
### 🧍 AI Avatar Video & Timeline Sync
- Keeps AI avatar videos in step with YouTube playback using master–slave timeline logic; supports TTS and custom audio
 
---
 
## 🛠️ Tech Stack
 
**AI & ML**
<p>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vertex_AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
  <img src="https://img.shields.io/badge/Whisper-74AA9C?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Azure_AI_Speech-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/LLMs-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/Prompt_Engineering-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/NLP-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/RAG-FF6F00?style=flat-square"/>
</p>
 
**Backend & APIs**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white"/>
</p>
 
**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white"/>
</p>
 
**Frontend**
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
</p>
 
**Databases**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
</p>
 
**Cloud, DevOps & Tools**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/DigitalOcean-0080FF?style=flat-square&logo=digitalocean&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white"/>
</p>
 
---
 
## 🏆 Achievements
 
- 🥇 **1st place + 100,000 EGP prize, CU-AI Nexus 2026** (Cairo University's AI conference and competition) with AI FrienDoc, mentoring team *Dengineers*
 
## 📚 Training & Internships
 
DEPI Mobile App Development (Kotlin, Flutter) · AAIB (CRM / Backend Intern) · National Bank of Egypt (DevOps Intern) · Huawei HCIA-AI · Codsoft (Java Intern)
 
---
 
## 📊 GitHub Stats
 
<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=boody500&layout=compact&hide_border=true"/>
</p>
 
<p align="center"><i>Open to conversations about AI engineering, clinical AI and production LLM systems. Feel free to reach out!</i></p>
 
