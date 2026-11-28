<h1 align="center">🐜 TaskAnt</h1>
<p align="center">
  <b>Community-Driven Local Task & Delivery Assistance Marketplace with Bilingual AI Support</b>
</p>
<p align="center">
  <a href="https://taskant.vercel.app" target="_blank"><b>🌐 Live Demo</b></a> •
  <a href="https://github.com/shalfaz/taskant" target="_blank"><b>💻 Source Code</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Firebase_Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Gemini_2.5_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini API" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
</p>

<img src="[https://shohanalfaz.vercel.app/taskant_web.png](https://shohanalfaz.vercel.app/taskant_web.png)" alt="TaskAnt Preview" width="80%" />

---

### 📌 Overview
**TaskAnt** connects everyday users with trusted nearby helpers across **8 local service categories**—replacing rigid traditional delivery dependencies with fast peer-to-peer task posting, competitive bidding, and real-time communication.

### ✨ Key Architecture & Features
- **Peer-to-Peer Task Bidding:** Users post tasks with custom budgets across 8 categories; verified helpers submit competitive offers with transparent ratings and status tracking.
- **Hybrid Authentication & Session Security:** Bridges **Firebase Google OAuth** with custom **HTTP-only JWT** backend sessions to secure API endpoints and enforce strict role separation between Clients and Helpers.
- **Bilingual AI Support Assistant (`EN / BN`):** Integrated the **Google Gemini 2.5 Flash SDK (`@google/genai`)** to power a context-aware live chat assistant capable of answering onboarding and booking queries in both English and Bengali.
- **Real-Time Messaging & Media Uploads:** Built-in task communication threads and Cloudinary media attachments for task verification.

### 🔑 Recruiter Demo Access
- **One-Click Login:** Use Google OAuth directly on the login screen, or
- **Demo Email:** `demouser@gmail.com` | **Password:** `taskant`

### 🛠️ Tech Stack
- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS
- **Backend & Database:** Node.js, Next.js REST APIs, MongoDB, Mongoose
- **Auth & AI:** Firebase Authentication, HTTP-Only JWT, Google Gemini 2.5 Flash API
- **Media & Hosting:** Cloudinary, Vercel

### 🚀 Local Setup
```bash
git clone https://github.com/shalfaz/taskant.git
cd taskant
npm install
