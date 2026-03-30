# 🎓 Rótalo — University Super-App

> The Colombian university survival platform. Upload your schedule, find free slots with friends, share rides, and stay connected with your campus community.

**Live**: [rotalo.xyz](https://www.rotalo.xyz) · **Role**: Founder & Full Stack Developer · **Status**: Active · **Access**: `.edu.co` emails only 🇨🇴

---

## 🧭 What It Solves

University students waste time coordinating schedules manually, struggle to find shared transport options, and lack a safe space for anonymous campus discussion. Rótalo solves all three with a single platform, anchored by AI-powered schedule parsing.

---

## 📸 Product Screenshots

### 🏠 Landing & Schedule Upload
![Landing Page](./assets/01-landing.png)
> Students upload a photo or PDF of their university schedule. AI extracts the data instantly and unlocks the platform's core features.

### 🔀 Cruza Huecos — Free Slot Matching
![Slot Matching](./assets/02-cruza-huecos.png)
> Generate a unique shareable link. Friends who open it automatically cross-reference their schedules — showing only shared free slots, never class details.

### 🚗 La Ruta — Shared Ride Matching
![Route Matching](./assets/03-ruta-matching.png)
> The system matches students with identical entry or exit times for carpooling. 100% validated by schedule data — only verified students, only matching hours.

### 💬 El Muro — Anonymous Campus Wall
![Anonymous Wall](./assets/04-muro-anonimo.png)
> University-specific anonymous boards for confessions, questions, and campus life. Filter by your university or browse nationwide.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Frontend (Next.js)                 │
│                  Vercel · Edge CDN                   │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS / REST
┌──────────────────────▼──────────────────────────────┐
│                Backend API (FastAPI)                 │
│           AWS EC2 · Docker · Nginx · SSL             │
├──────────────┬───────────────┬──────────────────────┤
│  PostgreSQL  │  Redis        │  AI Schedule Parser  │
│  (core data) │  (cache/sessions) │  (PDF + Image)  │
└──────────────┴───────────────┴──────────────────────┘
```

---

## ⚙️ Technical Highlights

### AI-Powered Schedule Parsing
Students upload a PDF or photo of their university schedule. The system uses AI to extract classes, times, and days — storing the result in a structured model that powers all downstream features.

### Privacy-First Slot Matching
Shareable links enable schedule cross-referencing between peers, but the system never exposes class names, course details, or full timetables to other users — only the computed free-slot intersections are revealed.

### Ride Matching by Schedule Validation
Carpooling matches are generated exclusively from schedule data: a student's entry/exit time determines who they can match with. No self-reported times, no gaming the system.

### Anonymous Community Walls
University-verified anonymous posts (`.edu.co` email required), scoped per institution with a national feed. Designed for mobile-first use without native app installation.

### `.edu.co` Access Control
Registration is restricted to verified Colombian university email addresses, ensuring the community stays authentic and campus-specific.

---

## 🛠️ Stack

| Layer | Technology |
|---|---|
| Backend | Python · FastAPI |
| Frontend | Next.js · React |
| Database | PostgreSQL |
| Cache | Redis |
| AI Parsing | LLM-based schedule extraction (PDF + image) |
| Infra | AWS EC2 · Docker · Nginx · SSL · Vercel |
| Auth | `.edu.co` email verification |

---

## 🌍 Universities Supported

UniAndes · Uninorte · Javeriana · UIS · UNAL · EAFIT · and growing.

---

*Private repository — source code not publicly available.*