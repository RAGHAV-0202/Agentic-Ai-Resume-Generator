# Agentic AI Resume Generator 🚀

> **Treat your resume like a software engineering project** — An agentic AI-powered resume builder featuring real-time LaTeX PDF compilation, a conversational Groq AI Copilot, drag-and-drop section ordering, and a full admin analytics portal.

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb)
![Redis](https://img.shields.io/badge/Redis-Caching-DC382D?style=flat-square&logo=redis)
![LaTeX](https://img.shields.io/badge/PDF-pdflatex-008080?style=flat-square&logo=latex)
![Groq](https://img.shields.io/badge/AI-Groq_Agent-F55036?style=flat-square)

---

## System Workflow

```mermaid
flowchart LR
    U[User / Job Description] -->|Prompt & Sections| AI[Groq Agentic Copilot]
    AI -->|Enhanced Bullets & JSON| UI[React 19 Split-Screen Editor]
    UI -->|LaTeX Payload| API[Express + Redis Backend]
    API -->|pdflatex Compile| PDF[Live PDF Preview]
    API -->|Assets & Templates| CLD[(Cloudinary + MongoDB)]
```

---

## ✨ Key Features

- **🤖 Agentic AI Copilot**: Conversational Groq-powered agent that drafts, restructures, and tailors resume content to target roles in real time.
- **✨ AI Bullet Point Enhancer**: Automatically rewrites weak experience bullets into quantifiable, ATS-friendly impact statements.
- **📄 Real-Time LaTeX PDF Preview**: Compiles edits via `pdflatex` on the fly for pixel-perfect typesetting.
- **↕️ Drag-and-Drop Reordering**: Reorder resume sections and experience blocks seamlessly with dark mode support.
- **🎨 Dynamic Template Gallery**: Browse LaTeX templates with thumbnail previews; admins can upload custom `.tex` templates and assets.
- **🛡️ Admin Analytics Dashboard**: Track user requests, monitor AI token usage, and manage templates with role-based JWT auth.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19 (Vite), Tailwind CSS, GSAP, Framer Motion, Three.js, Lucide React |
| **Backend** | Node.js, Express, MongoDB (Mongoose), Redis, Multer, Cloudinary |
| **AI & PDF** | Groq SDK, `pdflatex` (TeX Live / MacTeX) |
| **Security** | Role-based JWT (User & Admin), Bcrypt, Google OAuth, HTTP-only cookies |

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18+)
- **MongoDB** (Local or Atlas) & **Redis**
- **TeX Live / MacTeX** (for `pdflatex`):
  - *macOS:* `brew install --cask mactex-no-gui`
  - *Linux:* `sudo apt-get install texlive-latex-base texlive-fonts-recommended texlive-latex-extra`
- **Groq API Key** & **Cloudinary Account**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/RAGHAV-0202/Agentic-Ai-Resume-Generator.git
   cd Agentic-Ai-Resume-Generator
   ```

2. **Backend Setup**
   ```bash
   cd Backend
   npm install
   ```
   Create `Backend/.env`:
   ```env
   PORT=8000
   MONGODB_URI=mongodb://localhost:27017/ai-resume
   ACCESS_TOKEN_SECRET=your_secret
   ACCESS_TOKEN_EXPIRY=1d
   REFRESH_TOKEN_SECRET=your_refresh_secret
   REFRESH_TOKEN_EXPIRY=10d
   ADMIN_ACCESS_TOKEN_SECRET=admin_secret
   ADMIN_ACCESS_TOKEN_EXPIRY=1d
   GROQ_API_KEY=gsk_...
   CLOUDINARY_CLOUD_NAME=...
   CLOUDINARY_API_KEY=...
   CLOUDINARY_API_SECRET=...
   CORS_ORIGIN=http://localhost:5173
   GOOGLE_CLIENT_ID=your_google_oauth_client_id
   ```
   Start backend:
   ```bash
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd ../ai-resume-frontend
   npm install
   ```
   Create `ai-resume-frontend/.env`:
   ```env
   VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
   ```
   Start frontend:
   ```bash
   npm run dev
   ```

---

## 🖥️ Portals

- **User Portal:** `http://localhost:5173` — Create resumes, chat with AI Copilot, export LaTeX PDFs.
- **Admin Portal:** `http://localhost:5173/admin/login` — Monitor token usage, manage users, and upload new LaTeX templates.
