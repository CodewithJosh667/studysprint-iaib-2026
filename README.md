<div align="center">

# ⚡ StudySprint — Smart Study Planner

**A zero-login, offline-first, keyboard-driven study cockpit built for the IAIB 2026 Buildathon.**  
**Author:** Aditya Agrahari

[![Live Demo](https://img.shields.io/badge/Live_App-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://studysprint-iaib-2026-app.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CodewithJosh667/studysprint-iaib-2026)
[![Build](https://img.shields.io/badge/Stack-React_•_Vite_•_Tailwind_v4-4f46e5?style=for-the-badge)](https://studysprint-iaib-2026-app.vercel.app/)
[![IAIB 2026](https://img.shields.io/badge/IAIB_2026-Buildathon_Submission-10b981?style=for-the-badge)](https://studysprint-iaib-2026-app.vercel.app/)

**[🚀 Open Live App](https://studysprint-iaib-2026-app.vercel.app/) • [📸 Screenshots](#-screenshots) • [🌟 All Features](#-what-you-can-do-with-studysprint) • [🏆 XP System](#-gamified-xp--leveling-system) • [🤖 AI Tools Used](#-ai-tools-app-builders--libraries-used)**

</div>

---

## 🎯 Why StudySprint?

Students rarely fall behind because they lack textbooks—they fall behind because they **study what they already like and neglect their weakest subjects**. StudySprint turns daily study logging, exam practice, and planning into one fast, zero-friction workspace with **zero login, zero backend, and zero API keys**.

> **Judge Quick-Start:** Open the [Live App](https://studysprint-iaib-2026-app.vercel.app/) in an **Incognito window** and click **`Load Demo Data (Riya's Week)`** in the top header to immediately populate 7-day charts, weakest-chapter diagnostics, and live smart alerts.

---

## 📸 Screenshots

<div align="center">
  <table width="100%">
    <thead>
      <tr>
        <th width="70%" align="center">💻 Desktop Dashboard</th>
        <th width="30%" align="center">📱 Mobile View (<code>360px</code>)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td align="center" valign="middle">
          <img src="Upload_img.jpeg" alt="StudySprint Desktop Dashboard" width="100%" />
        </td>
        <td align="center" valign="middle">
          <img src="Mobile%20Window.jpeg" alt="StudySprint Mobile View" width="220" />
        </td>
      </tr>
    </tbody>
  </table>
  <sub><i>Both desktop and mobile views render cleanly with zero login and no horizontal overflow on 360px screens.</i></sub>
</div>

---

## 🌟 What You Can Do with StudySprint

<table>
  <tr>
    <td width="50%" valign="top">

### ⏱️ Study Time & Day Tracking
- **Tracking Our Study Time:** Log every session by Date, Subject, Minutes, and Confidence (`1–5`).
- **Tracking Our Day:** Visual **7-Day Ring Accountability Strip** showing active days, missed days, and pre-start days.
- **Tracking Our Hours:** Live rolling 7-day hour totals and animated weekly goal progress bar.
- **Daily Focus:** Distraction-free **Focus Mode** timer (`15m / 25m / 45m`) that auto-fills elapsed minutes directly into your study log.

### 📝 Exam Prep & Backlog Control
- **PYQ Question Solving:** Dedicated Previous Year Questions (PYQ) practice section with instant tracking.
- **Mock Test Question Practice:** Practice and review mock test questions with score tracking.
- **Tracking of the Backlog:** Automatically surfaces overdue chapters and weak spots via the **Weakest Chapter Engine** so nothing piles up unnoticed.

    </td>
    <td width="50%" valign="top">

### 🧠 Personalized & Smart Experience
- **Personalized Learning:** Adapts coaching tips and weak-subject highlights based on your own logged confidence and time spent.
- **Alert System:** Interactive urgency-sorted alert center (**Critical**, **Pace**, **Mistakes**) with inactivity reminders and prorated weekly target gap alerts.
- **Planning Our Day:** Structured **30-minute time-block planner** that separates study blocks from rest/break blocks.

### 🎨 Motivation & Customization
- **Motivation Board:** Gamified **XP bar**, levels, daily streaks, and unlockable badges (`9` total badges) to keep momentum high.
- **User-Friendly Interface:** Clean high-contrast UI, keyboard shortcuts (`F1–F6`), and an optional guided mascot walkthrough (**Curious**).
- **Easy to Customize:** Edit your name, avatar, exam track, weekly hour goal, and light/dark theme in seconds.

    </td>
  </tr>
</table>

---

## 🏆 Gamified XP & Leveling System

StudySprint turns consistency into visible progress so studying feels rewarding every day:

- **Live XP Progress Bar:** Displayed in the top header and home dashboard—updates immediately as you complete sprints, log sessions, or solve practice questions.
- **Levels & Streaks:** Earn XP to level up (e.g., `Lv. 1` → `Lv. 2`+) and build daily study streaks tracked on the **7-Day Ring Accountability Strip**.
- **Unlockable Badges (`9` Total):** Hit study milestones to unlock achievement badges inside your Motivation Board / Badges tab.
- **Practice & Accuracy Rewards:** Solving **PYQs** and completing **Mock Tests** feed directly into your XP progression and weak-chapter diagnostics.

---

## ✨ Core Requirements (F1–F6)

| Shortcut | Feature | What It Does |
| :---: | :--- | :--- |
| **`F1`** | **Add Entry + Strict Validation** | Logs Date, Subject/Topic, Minutes Studied, and Confidence (`1–5`). Inline red errors block blank fields, `≤ 0` minutes, impossible/future dates, and out-of-range confidence. |
| **`F2`** | **Saved History (`localStorage`)** | Persists all sessions, weekly goals, planner blocks, and streaks strictly in the browser (newest-first). Survives page refresh and reopen with zero login. |
| **`F3`** | **Inline Edit & Delete** | Edit or delete any session inline with instant live recalculation across totals, progress bar, charts, weakest subject, and smart alerts (plus Undo toast on delete). |
| **`F4`** | **Filter & Search** | Real-time keyword search, subject filter dropdown, and start/end date range filters working seamlessly together. |
| **`F5`** | **Weekly Goal & Live Dashboard** | Editable weekly study-hours goal using **local-timezone-safe 7-day rolling math** (today + 6 prior days), Total Hours card, animated Progress Bar, Bar/Doughnut subject chart, and **Weakest Chapter Engine**. |
| **`F6`** | **Interactive Smart Alerts** | Urgency-sorted alert center (**Critical**, **Pace**, **Mistakes**) with a **3-day inactivity alert** (clears when a recent session is logged) and a sign-in-anchored **prorated weekly target gap alert**. |

---
<h2>🤖 AI Tools & Tech Stack Used</h2>
<p>
  <strong>StudySprint</strong> was built for the <strong>IAIB 2026 Buildathon</strong> with zero login,
  offline-first browser storage, and full responsiveness down to 360px mobile screens.
  All AI tools, app builders, and libraries used are transparently disclosed below:
</p>

<h3>AI Tools & App Builders</h3>
<ul>
  <li><strong>Anti Gravity</strong> — AI coding agent &amp; workflow acceleration</li>
  <li><strong>Google Gemini</strong> — Architecture planning, validation logic, documentation &amp; debugging</li>
  <li><strong>ChatGPT</strong> — Brainstorming UX copy, edge-case testing ideas &amp; code review</li>
</ul>

<h3>Core Technologies & Libraries</h3>
<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Tool / Library</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Frontend</strong></td>
      <td>HTML5, React, Vite</td>
      <td>Fast, client-side application structure &amp; bundling</td>
    </tr>
    <tr>
      <td><strong>Styling</strong></td>
      <td>Tailwind CSS</td>
      <td>Mobile-first, responsive UI (laptop &amp; 360px phones)</td>
    </tr>
    <tr>
      <td><strong>Charts</strong></td>
      <td>Recharts</td>
      <td>Interactive Bar &amp; Doughnut subject analytics</td>
    </tr>
    <tr>
      <td><strong>Icons</strong></td>
      <td>Lucide React</td>
      <td>Clean, accessible UI iconography</td>
    </tr>
    <tr>
      <td><strong>Storage</strong></td>
      <td>Browser <code>localStorage</code></td>
      <td>Persistent, offline-first study history &amp; weekly goal</td>
    </tr>
    <tr>
      <td><strong>Deployment</strong></td>
      <td>Vercel</td>
      <td>Live public hosting with zero login required</td>
    </tr>
  </tbody>
</table>

<h3>Security & Data Privacy</h3>
<ul>
  <li><strong>No backend or database:</strong> All data stays locally inside the user's browser.</li>
  <li><strong>No API keys or secrets:</strong> This public repository contains zero credentials.</li>
  <li><strong>Sample data only:</strong> Includes a 1-click <em>"Load Demo Data (Riya's Week)"</em> option with fictional entries.</li>
</ul>

---

## 🛠️ Run Locally in 2 Steps

```bash
git clone [https://github.com/CodewithJosh667/studysprint-iaib-2026.git](https://github.com/CodewithJosh667/studysprint-iaib-2026.git)
cd studysprint-iaib-2026
npm install && npm run dev
