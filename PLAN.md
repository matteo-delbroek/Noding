# FocusNest: One-Screen Focus Dashboard

### Project plan for Cosmo Hacks 2026

> **Working name:** FocusNest. Rename it if you like, and check the name isn't already used by a popular app.
> **Team:** 4 members
> **Theme:** Tech for Student & Community Life
> **Final deadline:** Jan 18, 2027, 4:00 PM CST (**Jan 19, 3:45 AM Nepal time**)
> **Our own deadline:** **Jan 17, 2027** (submit one day early)

---

## Table of contents

1. [Project summary](#1-project-summary)
2. [The problem](#2-the-problem)
3. [Who it is for](#3-who-it-is-for)
4. [Honest look at competitors](#4-honest-look-at-competitors)
5. [What makes FocusNest different](#5-what-makes-focusnest-different)
6. [Feature list (Must / Should / Nice)](#6-feature-list)
7. [Screens and user flow](#7-screens-and-user-flow)
8. [Tech stack](#8-tech-stack)
9. [Architecture and data](#9-architecture-and-data)
10. [Folder structure](#10-folder-structure)
11. [Team roles](#11-team-roles)
12. [Schedule (Dec 23 to Jan 17)](#12-schedule)
13. [Git workflow](#13-git-workflow)
14. [Testing and impact evidence](#14-testing-and-impact-evidence)
15. [How we score on the judging rubric](#15-how-we-score-on-the-judging-rubric)
16. [Demo video script](#16-demo-video-script)
17. [Devpost write-up template](#17-devpost-write-up-template)
18. [Risks and how we handle them](#18-risks-and-how-we-handle-them)
19. [Credits, licenses and AI disclosure](#19-credits-licenses-and-ai-disclosure)
20. [Final submission checklist](#20-final-submission-checklist)

---

## 1. Project summary

**FocusNest** is a free, clean, dark-mode study screen that keeps everything a student needs for a focus session in one place:

<<<<<<< HEAD
- a **focus timer** (Pomodoro-style)
- a **mini to-do list** for this session only
- **background sounds** (rain, lo-fi, white noise)
- a **"Parking Lot" scratchpad** to dump distracting thoughts for later

**Our twist:** FocusNest doesn't just time you. It **learns why you get distracted.** It notices when you leave the tab, sorts the thoughts you parked, and shows a simple weekly **"Focus Story"**: when you focus best, and what pulls you away.

**One-line pitch:**
> "Most focus apps just count minutes. FocusNest shows you *why* you lose focus, and helps you fix it, free and without an account."

---

## 2. The problem

- Students study surrounded by distractions: phones, tabs, notifications and their own wandering thoughts.
- Research supports this. The OECD's PISA 2022 survey found that about **30% of students** across OECD countries say they get distracted by digital devices in most or every maths lesson.
- Students often switch between 4-5 separate tools: a timer site, a music app, a notes app and a to-do app. **Every switch is another chance to get distracted.**
- Most timer apps **don't tell students anything** about their own focus habits, so nothing improves over time.

> 📌 Before quoting statistics in the final Devpost page, re-check them and add the source link.

---

## 3. Who it is for

**Main users:** secondary school and college students (ages 13+) who study at home or in the library on a laptop or phone.

**Especially helpful for:**
- students who get distracted easily or procrastinate
- students preparing for exams
- students with slow internet or older devices (FocusNest is light and works offline)
- students who can't pay for apps (free, no account)

**Pilot group (for testing):** 15-30 students from our school or nearby schools.

---

## 4. Honest look at competitors

Basic focus tools **already exist**, and judges know them. We must be honest and show what we add.

| App / site | What it does | What it lacks |
|---|---|---|
| Pomofocus and other Pomodoro sites | Timer + simple tasks | No sounds, no insight into distractions |
| Forest | Grow a tree while you stay off your phone | Paid features; doesn't help you understand distractions |
| Noisli / Brain.fm | Background sounds | No timer/tasks in the same place; paid plans |
| Notion / Google Keep | Notes and to-dos | Not built for focus sessions |
| Tiimo, Structured | Visual planners | Paid; planners, not focus sessions |

> ⚠️ This table is from earlier general research. **Member D must re-check these apps** (features and prices) before the final write-up, and search for any app that already offers "distraction insights."

**Our honest claim (to use in Devpost):**
> "Timers, sounds and to-do lists already exist separately. FocusNest combines them on one calm screen, and adds what we didn't find in the tools we checked: it tracks *why* you get distracted (tab-switch counts plus parked-thought categories) and turns that into a simple weekly Focus Story."

---

## 5. What makes FocusNest different

These are our **creativity features**, the reason judges will remember us:

### ⭐ 5.1 Distraction Tracker ("Drift Check")
- Uses the browser's **Page Visibility API** to count how many times you leave the FocusNest tab during a session.
- No spying: it only knows *that* you left, not *where* you went.
- A gentle message when you come back: *"Welcome back! That's 2 drifts this session."*

### ⭐ 5.2 Smart Parking Lot
- During a session, any distracting thought ("reply to Sita," "what's for dinner?") goes into the Parking Lot with one keystroke.
- At the end of the session, thoughts are **sorted automatically** into:
  - ✅ **To-do** ("reply to Sita")
  - 💭 **Worry** ("am I ready for the exam?")
  - 💡 **Idea** ("science project idea")
- Version 1 sorts with simple keyword rules. **Optional:** use an AI (Gemini free tier) for better sorting.

### ⭐ 5.3 Weekly Focus Story
- A simple report built from your own sessions:
  - total focus time this week
  - **best focus time of day** ("You focus best between 7 and 9 PM")
  - **average drifts per session**, and whether it's improving
  - **most common distraction type** (to-dos, worries, ideas)
  - one gentle tip ("Try putting your phone in another room for your evening session")
- All calculated **on the device**. No account, no server, private.

### ⭐ 5.4 "Zero Motivation" Mode
- One button: **"I can't start."**
- Starts a tiny **5-minute** session with just one small task. Most of the time, starting is the hardest part.

### ⭐ 5.5 Session goal + 1-tap reflection
- Before: *"What's your one goal for this session?"*
- After: *"Did you finish it?"* ✅ Yes / 🟡 Partly / ❌ No
- This feeds the Focus Story ("You finish your goal 70% of the time in morning sessions").

---

## 6. Feature list

**Rule:** finish and polish all **Must** features before starting **Should** features. Feature freeze is **Jan 10**.

### 🔴 Must-have (the core, done by about Jan 5)

| # | Feature | Details |
|---|---|---|
| M1 | Focus timer | 25/5 default, custom times (e.g. 50/10), start/pause/reset, visual countdown ring, sound when time is up |
| M2 | Session to-do list | Add, check off and delete tasks; cleared or kept after the session (user's choice) |
| M3 | Background sounds | Rain, lo-fi, white noise; play/pause; volume slider; loops smoothly |
| M4 | Parking Lot scratchpad | Quick text box; keyboard shortcut (e.g. `P`); saved list |
| M5 | Dark mode, one screen | Calm design, everything visible without scrolling on a laptop |
| M6 | Save on device | All data in `localStorage`; nothing lost on refresh |
| M7 | Drift Check | Count tab switches during a session with the Page Visibility API |
| M8 | Session summary | After each session: time focused, tasks done, drifts, parked thoughts |

### 🟡 Should-have (Jan 5 to Jan 10)

| # | Feature | Details |
|---|---|---|
| S1 | Smart Parking Lot sorting | Keyword rules first; optional AI sorting |
| S2 | Weekly Focus Story | Charts and insights from saved sessions |
| S3 | Zero Motivation mode | 5-minute starter session |
| S4 | Goal + reflection | 1 goal before, 1-tap reflection after |
| S5 | Mobile layout | Works well on phone screens |
| S6 | Works offline (PWA) | Installable; sounds cached so they play without internet |

### 🟢 Nice-to-have (only if everything else is perfect)

| # | Feature | Details |
|---|---|---|
| N1 | Light mode / themes | Extra color themes |
| N2 | Keyboard shortcuts panel | Space = start/pause, P = park thought, etc. |
| N3 | Study-together link | Friends join the same timer (needs a backend such as Supabase, so do it last) |
| N4 | Export data | Download your sessions as a CSV file |
| N5 | Language option | e.g. Nepali interface text |

### ♿ Accessibility (part of every feature)
- High contrast and large, readable text
- Every button works with the keyboard
- Screen-reader labels on buttons (`aria-label`)
- No flashing animations
- Sounds never autoplay

---

## 7. Screens and user flow

### 7.1 Main screen (one screen)

```
+--------------------------------------------------------------+
|  FocusNest                         [Focus Story]  [Settings] |
+--------------------------------------------------------------+
|                                                              |
|  Goal: "Finish maths exercise 3"                             |
|                                                              |
|            (  24:59  )     <- countdown ring                 |
|        [ Start ] [ Pause ] [ Reset ]                         |
|        [ I can't start (5 min) ]                             |
|                                                              |
+---------------------------+----------------------------------+
|  SESSION TASKS            |  PARKING LOT                     |
|  [ ] Read page 40         |  > reply to Sita                 |
|  [x] Solve Q1-Q3          |  > buy notebook                  |
|  [+ add task]             |  [type a thought + Enter]        |
+---------------------------+----------------------------------+
|  SOUNDS: [Rain] [Lo-fi] [White noise]   Volume ----o----     |
|  Drifts this session: 1                                      |
+--------------------------------------------------------------+
```

### 7.2 User flow

```
Open FocusNest
   -> (optional) write one goal
   -> add 1-3 session tasks
   -> pick a sound
   -> Start timer
        -> distracting thought? -> press P -> Parking Lot
        -> left the tab? -> drift counted -> "Welcome back" message
   -> Timer ends -> break
   -> Session summary + 1-tap reflection
   -> Parked thoughts sorted (To-do / Worry / Idea)
   -> Data saved -> Weekly Focus Story updates
```

### 7.3 Screens to build
1. **Main focus screen**
2. **Session summary** (pop-up after a session)
3. **Weekly Focus Story** (charts and tips)
4. **Settings** (timer lengths, sounds, keep/clear tasks, reset data)
5. **About / Privacy** (no account, data stays on the device, credits)

---

## 8. Tech stack

All free, simple, and beginner-friendly.

| Part | Choice | Why |
|---|---|---|
| Frontend | **React + Vite** (or plain HTML/CSS/JavaScript if the team prefers) | Fast, popular, easy to deploy |
| Styling | **Tailwind CSS** or plain CSS | Quick clean dark-mode design |
| Charts (Focus Story) | **Chart.js** or **Recharts** | Simple bar and line charts |
| Storage | **localStorage** | No server, no account, private |
| Tab-switch detection | **Page Visibility API** (built into browsers) | Free, no permission needed |
| Sounds | **HTML5 Audio** with looping royalty-free files | Simple, works offline when cached |
| Offline / install | **vite-plugin-pwa** | Makes it an installable app |
| Optional AI sorting | **Google Gemini API free tier** via one serverless function | Better Parking Lot sorting; key kept secret |
| Hosting | **Vercel** or **Netlify** (free) | Live link for judges |
| Code | **GitHub (public repo)** | Required by the hackathon |
| Design | **Figma** (free) | Wireframes and colors |

> 💡 FocusNest **works fully without AI.** AI sorting is an optional upgrade. If you add it, keep the API key in a serverless function, never in the frontend code, because the repo is public.

---

## 9. Architecture and data

### 9.1 Simple architecture

```
Browser (React app)
 |-- Timer, Tasks, Sounds, Parking Lot (UI components)
 |-- Page Visibility API -> drift counter
 |-- localStorage -> sessions, settings, parked thoughts
 |-- Focus Story -> reads saved sessions, calculates insights
 |
 +-- (optional) /api/sort-thoughts -> Vercel serverless function -> Gemini API
```

### 9.2 Data saved in localStorage

```json
{
  "settings": {
    "focusMinutes": 25,
    "breakMinutes": 5,
    "keepTasks": true,
    "lastSound": "rain",
    "volume": 0.5
  },
  "sessions": [
    {
      "id": "s_1735000000",
      "start": "2026-12-28T19:05:00",
      "end": "2026-12-28T19:30:00",
      "focusMinutes": 25,
      "goal": "Finish maths exercise 3",
      "goalResult": "partly",
      "tasksDone": 2,
      "tasksTotal": 3,
      "drifts": 1,
      "parked": [
        { "text": "reply to Sita", "type": "todo" },
        { "text": "am I ready for exam?", "type": "worry" }
      ],
      "sound": "rain"
    }
  ],
  "parkingLot": [
    { "text": "buy notebook", "type": "todo", "created": "2026-12-28T19:12:00" }
  ]
}
```

### 9.3 How the Focus Story is calculated (no AI needed)
- **Best time of day:** group sessions by hour, then find the hours with the most minutes and the fewest drifts.
- **Drift trend:** average drifts this week vs. last week.
- **Top distraction type:** count parked thoughts by type.
- **Goal success:** % of sessions marked "yes."
- **Tip:** pick from a small list of tips based on the results (e.g. many drifts → "Try putting your phone in another room").

### 9.4 Parking Lot sorting rules (version 1, no AI)
- Words like *reply, buy, call, send, finish, email* → **To-do**
- Words like *worried, scared, nervous, ready?, what if* → **Worry**
- Words like *idea, maybe, could, project, what about* → **Idea**
- Anything else → **To-do** (the user can change it with one tap)

---

## 10. Folder structure

```
focusnest/
|-- public/
|   |-- sounds/            <- rain.mp3, lofi.mp3, whitenoise.mp3 (licensed!)
|   +-- icons/
|-- src/
|   |-- components/
|   |   |-- Timer.jsx          <- Member B
|   |   |-- TaskList.jsx       <- Member B
|   |   |-- SoundPlayer.jsx    <- Member C
|   |   |-- ParkingLot.jsx     <- Member C
|   |   |-- SessionSummary.jsx <- Member B
|   |   +-- FocusStory.jsx     <- Member A
|   |-- logic/
|   |   |-- storage.js         <- Member A (localStorage helpers)
|   |   |-- drift.js           <- Member A (Page Visibility API)
|   |   |-- insights.js        <- Member A (Focus Story calculations)
|   |   +-- sortThoughts.js    <- Member C (keyword rules)
|   |-- data/
|   |   |-- tips.js            <- Member D (focus tips)
|   |   +-- messages.js        <- Member D (friendly UI text)
|   |-- App.jsx
|   +-- main.jsx
|-- api/
|   +-- sort-thoughts.js       <- optional AI (Member A)
|-- docs/
|   |-- research.md            <- Member D
|   +-- test-results.md        <- Member D
|-- README.md                  <- Member C
|-- CREDITS.md                 <- Member D
+-- .gitignore                 <- includes .env
```

---

## 11. Team roles

Everyone writes code, everyone commits to GitHub, and **everyone must be able to explain their part** (judges may ask).

### 👤 Member A: Team Lead + Logic & Data
- Sets up the GitHub repo, the Vite project and Vercel hosting
- Builds `storage.js` (save/load everything in localStorage)
- Builds the **Drift Check** (Page Visibility API)
- Builds **Focus Story calculations** and the charts
- Optional: the AI sorting serverless function
- Reviews and merges pull requests, and makes final decisions

### 👤 Member B: Frontend (Timer & Layout)
- Main one-screen layout and dark-mode design
- **Timer** with the countdown ring and end sound
- **Session to-do list**
- **Session summary** pop-up and reflection buttons
- Mobile layout and accessibility (keyboard, labels, contrast)

### 👤 Member C: Features & Testing
- **Sound player** (looping, volume, offline caching)
- **Parking Lot** with keyboard shortcut and keyword sorting
- **Zero Motivation** mode
- PWA / offline setup
- Testing: different browsers, phones, slow internet, refresh, tab switching
- Writes the **README** (setup steps, features, how to run)

### 👤 Member D: Design, Research & Pitch
- Figma wireframes, color palette, logo, icons
- Re-checks competitors and writes the competitor table
- Finds **royalty-free sounds** and records their licenses in `CREDITS.md`
- Writes focus tips and friendly UI messages (commits these as code)
- Runs **user testing** (15-30 students) and collects results and quotes
- Writes the **Devpost page** and makes the **demo video**
- Tracks the **workshop bonus forms** for the team

### 🤝 Everyone
- Daily 10-minute check-in on Discord (done / doing / blocked)
- Watch 1-2 workshop recordings each and submit the takeaway (7 workshops × 3 points = **+21 bonus**)
- Commit small and often, on your own branch

---

## 12. Schedule

| Dates | Goal | A (Lead/Logic) | B (Frontend) | C (Features/Testing) | D (Design/Pitch) |
|---|---|---|---|---|---|
| **Dec 23-24** | Setup | Repo, Vite, Vercel, branches | Learn the layout plan | Find sound sources | Wireframes, colors, interview 5 students |
| **Dec 25-29** | Core v1 | localStorage helpers, Drift Check | Layout + Timer | Sound player + Parking Lot | Logo, UI text, competitor check |
| **Dec 30-Jan 5** | All Must features | Session saving, start of Focus Story | Task list, session summary | Keyword sorting, Zero Motivation | Tips list, CREDITS.md, test plan |
| **Jan 6-10** | Should features, **freeze Jan 10** | Focus Story charts + insights (optional AI) | Mobile + accessibility polish | PWA offline, full testing | Run testing with 15-30 students |
| **Jan 11-13** | Fix and polish | Fix bugs from testing | UI polish | Final testing, README | Collect results, draft Devpost page |
| **Jan 14-15** | Video | Help record the demo | Help record the demo | Final deploy check | Record and edit the video |
| **Jan 16** | Final check | Check the repo is public | Check the live link | Check the README | Finish Devpost, check all forms |
| **Jan 17** | **SUBMIT** | ✅ | ✅ | ✅ | ✅ |

> 🛑 **Feature freeze on Jan 10:** after this date, only fix bugs. No new features.

---

## 13. Git workflow

```bash
# Once
git clone https://github.com/<team>/focusnest.git
cd focusnest
npm install

# Every time you start working
git checkout main
git pull origin main
git checkout -b feature/timer        # one branch per task

# While working (commit often)
git add .
git commit -m "add countdown ring to timer"
git push origin feature/timer

# Then open a Pull Request on GitHub -> a teammate reviews -> merge
```

**Rules:**
- Never push broken code to `main`.
- One task per branch. Talk first if two people need to edit the same file.
- Never commit secrets: put API keys in `.env`, and make sure `.env` is in `.gitignore`.
- Clear commit messages ("add parking lot shortcut", not "stuff").

---

## 14. Testing and impact evidence

The **Impact** score (and the first tie-breaker) needs **real evidence**, not claims.

### 14.1 Before building (Dec 23-26)
Short survey (Google Form) for 15-30 students:
1. What distracts you most while studying?
2. How many apps/sites do you use during one study session?
3. Do you know when in the day you focus best? (Yes / No)
4. Would you use a free focus screen? (Yes / Maybe / No)

### 14.2 Pilot test (Jan 6-12)
- 15-30 students use FocusNest for **at least 3 sessions over 3-5 days**.
- With permission, they share their (anonymous) session summaries, or answer a short form:
  - Did FocusNest help you focus? (1-5)
  - Was the Parking Lot useful? (1-5)
  - Did the Focus Story teach you something about yourself? (Yes / No / What?)
  - Did your drifts go down from session 1 to session 3?
- Collect **2-3 short quotes**, using first names only, or anonymous.

### 14.3 Results to show (example format)
> "We tested FocusNest with 22 students for 4 days. 18 of 22 said it helped them focus (4 or 5 out of 5). Average drifts dropped from 4.1 in the first session to 2.3 by the third. 15 students discovered their best focus time."

*(These numbers are just an example. Use your real results only.)*

### 14.4 Privacy and consent
- No names or personal data in the app.
- For students under 18, get permission from a teacher or parent before testing.
- Explain that all data stays on their own device.

---

## 15. How we score on the judging rubric

| Criterion (20 each) | How FocusNest earns 16-20 |
|---|---|
| **Creativity** | Name existing apps honestly, then show what we add: Drift Check, Smart Parking Lot and the Weekly Focus Story ("we show *why* you lose focus") |
| **Functionality** | Every Must feature works smoothly in the demo: timer, sounds, tasks, parking lot, drift count, summary. Live link works |
| **Technical implementation** | Clean code, Page Visibility API, on-device analytics, PWA offline mode, optional AI sorting with a hidden key. Everyone can explain their part |
| **Impact & theme fit** | Helps students study better; real pilot results with numbers and quotes; free and works on low-end devices |
| **Presentation** | Clear 2-3 minute video: division first, problem, live demo, how it's built, results |
| **Bonus** | All 7 workshop takeaways submitted (**+21**) |

**Honest expectation:** focus dashboards are a common idea, so Creativity depends on how clearly we show the Drift Check and Focus Story. With strong execution and real test results, an estimated **70-85**, plus the bonus.

---

## 16. Demo video script

**Length: 2:30-2:50** (the limit is 2-3 minutes)

| Time | What to show / say |
|---|---|
| **0:00-0:08** | **"We are [team name], competing in the [Middle/High School or College+] division."** (Must be first!) |
| 0:08-0:30 | The problem: "Students juggle 4-5 apps to study, and every switch is a distraction. And no app tells you *why* you lose focus." Show a quick survey result |
| 0:30-1:40 | **Live demo:** set a goal → add tasks → pick rain sounds → start the timer → park a thought with `P` → switch tabs → come back ("Welcome back, 1 drift") → session ends → summary → thoughts sorted → open the **Weekly Focus Story** ("You focus best 7-9 PM") → press "I can't start" |
| 1:40-2:05 | How we built it: React, localStorage, Page Visibility API, on-device insights, offline PWA (optional AI sorting). Show the architecture diagram |
| 2:05-2:35 | Impact: real test numbers + 1-2 student quotes |
| 2:35-2:50 | What's next (study-together rooms, more languages) + "Free, no account, try it at [link]" |

**Tips:** clear audio, large text on screen, captions, practise 3 times, record a backup.

---

## 17. Devpost write-up template

**Inspiration**
> We noticed that when we study, we keep switching between a timer site, a music app, notes and our phone, and every switch breaks our focus. Existing apps count minutes, but none of the ones we tried told us *why* we lose focus. So we built FocusNest.

**What it does**
> FocusNest is a free one-screen study dashboard with a timer, session tasks, background sounds and a Parking Lot for distracting thoughts. It counts "drifts" when you leave the tab, sorts your parked thoughts into to-dos, worries and ideas, and builds a weekly Focus Story showing when you focus best and what distracts you. Everything stays on your device, with no account needed.

**How we built it**
> React + Vite, Tailwind CSS, localStorage, the Page Visibility API, Chart.js, a PWA for offline use, hosted on Vercel. *(Optional: Gemini API free tier through a serverless function for thought sorting.)*

**Challenges we ran into**
> *(Fill in honestly, e.g. making sounds loop smoothly, detecting tab switches reliably, designing insights that are helpful and not judgemental.)*

**Accomplishments we're proud of**
> *(e.g. real test results, a clean design, works offline.)*

**What we learned**
> *(Fill in.)*

**What's next**
> Study-together rooms with friends, more languages, teacher-friendly class focus challenges.

**Who it's for / Impact**
> *(Add your real test results here.)*

**Use of AI** *(required disclosure)*
> *(Be specific: e.g. "We used ChatGPT/Claude to help plan the project and debug some code. We used the Gemini API in the app to sort parked thoughts. All code was reviewed and understood by our team.")*

**Team members**
> *(Names + roles.)*

---

## 18. Risks and how we handle them

| Risk | What could happen | What we do |
|---|---|---|
| "Just another Pomodoro app" | Low Creativity score | Lead the pitch and video with Drift Check + Focus Story; show the competitor table |
| Sounds not licensed | Rule violation | Use only royalty-free or CC0 sounds; record every source in `CREDITS.md` |
| Browser differences | Sounds or tab detection fail on some browsers | Test on Chrome, Edge, Firefox and mobile Chrome; show a fallback message |
| Browser blocks autoplay | Sound doesn't start | Only play sound after the user clicks |
| Data lost | localStorage cleared by the user | Explain in About; optional CSV export |
| Scope too big | Unfinished features | Feature freeze Jan 10; Must features first |
| AI key leaked | Key abuse | Key only in a Vercel environment variable; `.env` in `.gitignore`; AI is optional |
| Weak impact evidence | Low Impact score | Start the survey on day 1; pilot from Jan 6 |
| Internet/power cut near deadline | Missed submission | Submit on **Jan 17**; keep the video and repo ready early |
| Team member unavailable | Work stops | Each role has a backup person; commit daily so others can continue |

---

## 19. Credits, licenses and AI disclosure

Create a `CREDITS.md` file and list:
- **Sounds:** name, source link, license (only CC0 or royalty-free licenses that allow this use)
- **Icons and fonts:** source + license (e.g. Google Fonts, Lucide icons)
- **Libraries:** React, Vite, Tailwind, Chart.js, vite-plugin-pwa (open-source licenses)
- **Research/statistics** quoted in Devpost, with links
- **Inspiration:** the Pomodoro Technique (Francesco Cirillo) and existing apps we studied

**AI disclosure (required by Cosmo Hacks):**
- Say which AI tools the team used (for planning, coding help, debugging, writing).
- Say whether the app itself uses AI (e.g. Gemini for sorting thoughts).
- Make sure every member understands and can explain the code.

---

## 20. Final submission checklist

**Registration**
- [ ] All 4 members registered on Devpost
- [ ] Division and country set in Devpost registration questions
- [ ] All members in the Cosmo Hacks Discord

**Project**
- [ ] Public GitHub repo with commits from all 4 members
- [ ] README: what it does, how to run it, features that work, live link
- [ ] CREDITS.md with all sounds, icons, fonts and libraries
- [ ] No API keys in the code
- [ ] Live demo link works (test on a phone and laptop)

**Submission**
- [ ] Devpost page complete: problem, users, what it does, how it's built, team
- [ ] AI-use disclosure included
- [ ] 2-3 minute video, **division stated at the start**, link opens for anyone
- [ ] Real test results included
- [ ] Prior work disclosed (if any code existed before Dec 19)

**Bonus**
- [ ] All 7 workshop forms/takeaways submitted (+21 points)

**Timing**
- [ ] Submitted by **Jan 17, 2027** (final deadline: Jan 19, 3:45 AM Nepal time)

---

*Built by [Team Name] for Cosmo Hacks 2026. Good luck, team! 🚀*
=======
No idea if all of this works smoothly with admin rights and the browser, so we'll test it separately first before putting too much time into it. For demos we'll put in an easy off switch anyway. 
>>>>>>> fbc5714a2a825bd46145893a088be2e8f33315e7
