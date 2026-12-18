<div align="center">

# ⚡ StudySprint — Smart Study Planner

**A zero-login, offline-first, keyboard-driven study cockpit built for the IAIB 2026 Buildathon.**

[![Live Demo](https://img.shields.io/badge/Live_App-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://studysprint-iaib-2026-app.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CodewithJosh667/studysprint-iaib-2026)
[![Build](https://img.shields.io/badge/Stack-React_•_Vite_•_Tailwind_v4-4f46e5?style=for-the-badge)](https://studysprint-iaib-2026-app.vercel.app/)
[![IAIB 2026](https://img.shields.io/badge/IAIB_2026-Buildathon_Submission-10b981?style=for-the-badge)](https://studysprint-iaib-2026-app.vercel.app/)

**[🚀 Open Live App](https://studysprint-iaib-2026-app.vercel.app/) • [✨ Features (F1–F6)](#-core-features-f1f6) • [🛠️ Run Locally](#️-run-locally-in-2-steps) • [🤖 AI Tools Used](#-ai-tools-app-builders--libraries-used)**

</div>

---

## 🎯 Why StudySprint?

Students don't fall behind because they lack textbooks—they fall behind because they **study what they already like and neglect their weakest subjects**. StudySprint turns daily study logging into a fast, zero-friction, psychologically motivating workspace with **zero login, zero backend, and zero API keys**.

> **Judge Quick-Start:** Open the [Live App](https://studysprint-iaib-2026-app.vercel.app/) in an **Incognito window** and click **`Load Demo Data (Riya's Week)`** in the top header to immediately populate 7-day charts, weakest-chapter diagnostics, and live smart alerts.

---

## ✨ Core Features (F1–F6)

| Shortcut / Module | Feature | What It Does |
| :---: | :--- | :--- |
| **`F1`** | **Add Entry + Strict Validation** | Logs Date, Subject/Topic, Minutes Studied, and Confidence (1–5). Inline red errors block blank fields, `≤ 0` minutes, impossible/future dates, and out-of-range confidence. |
| **`F2`** | **Saved History (`localStorage`)** | Persists all sessions, weekly goals, planner blocks, and streaks strictly in the browser (newest-first). Survives page refresh and reopen with zero login. |
| **`F3`** | **Inline Edit & Delete** | Edit or delete any session inline with instant live recalculation across totals, progress bar, charts, weakest subject, and smart alerts (plus Undo toast on delete). |
| **`F4`** | **Filter & Search** | Real-time keyword search, subject filter dropdown, and start/end date range filters working seamlessly together. |
| **`F5`** | **Weekly Goal & Live Dashboard** | Editable weekly study-hours goal using **local-timezone-safe 7-day rolling math** (today + 6 prior days), Total Hours card, animated Progress Bar, Bar/Doughnut subject chart, and **Weakest Chapter Engine**. |
| **`F6`** | **Interactive Smart Alerts** | Urgency-sorted alert center (**Critical**, **Pace**, **Mistakes**) with a **3-day inactivity alert** (clears the instant a recent session is logged) and a sign-in-anchored **prorated weekly target gap alert**. |

### 🌟 Standout Extras
- **Guided Onboarding (`STUDYSPRINT/OS 1.0`):** Interactive mascot (**Curious**) walkthrough on first launch with a one-click *Skip & Explore* option.
- **Built-in Focus Timer:** Distraction-free sprints (15m / 25m / 45m) with tab-switch detection that auto-fills elapsed minutes into the F1 log form.
- **30-Minute Time-Block Planner:** Distinguishes between study-related blocks and subjective rest blocks (*Sleep / Break / Music*).
- **Gamification:** XP bar, levels, streaks, badges, PYQ practice, and Mock test tracking with strict score validation.

---

## 📸 Screenshots

| Desktop Dashboard | Mobile View (`360px`) |
| :---: | :---: |
| ![Desktop Dashboard](screenshots/desktop.png) | ![Mobile View](screenshots/mobile.png) |

*(Add `desktop.png` and `mobile.png` inside a `screenshots/` folder in this repo to render them automatically.)*

---

## 🎥 2–3 Minute Explanation Video

> **[▶️ Watch the Demo Video (Unlisted YouTube / Google Drive)](YOUR_VIDEO_LINK_HERE)**  
> *(Replace `YOUR_VIDEO_LINK_HERE` with your uploaded video link before final submission.)*

---

## 🛠️ Run Locally in 2 Steps

```bash
git clone [https://github.com/CodewithJosh667/studysprint-iaib-2026.git](https://github.com/CodewithJosh667/studysprint-iaib-2026.git)
cd studysprint-iaib-2026
npm install && npm run dev
