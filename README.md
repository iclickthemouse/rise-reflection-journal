# Rise Manager Journal

**A private, serverless cross-lesson reflection journal framework for Articulate Rise 360 and Reach 360.**

Most leadership and manager onboarding happens through reflection: taking in a new concept, connecting it to your real team, and writing down what you will do differently. In Articulate Rise 360, however, every lesson and embedded code block runs in an isolated sandbox. Learners answer reflection questions once and never see them again.

**Rise Manager Journal** solves that using the tools L&D teams already own, with zero external servers, zero databases, and zero third-party data collection.

**[Open the Studio](https://iclickthemouse.github.io/rise-manager-journal/)** · **[Try the Rise 360 Simulator](https://iclickthemouse.github.io/rise-manager-journal/simulator.html)** · **[Watch the 33-second overview](assets/rise-journal-sizzle-720p-v2.mp4)**

---

## Live Tools (GitHub Pages)

- **[Rise Manager Journal Studio](https://iclickthemouse.github.io/rise-manager-journal/) (`index.html`)**: Visual builder to author reflection questions, match your Rise 360 accent color, font, and corner radius, generate self-contained HTML embed code blocks, and test the live learner experience.
- **[Articulate Rise 360 Course Simulator](https://iclickthemouse.github.io/rise-manager-journal/simulator.html) (`simulator.html`)**: Interactive 4-lesson Rise 360 course demo with a live **LMS & Browser Storage Inspector** drawer (`SCORM 2004 cmi.suspend_data` + `localStorage` mirror) and an end-of-course Capstone PDF publisher.

---

## How It Works: Two-Part Architecture

Because Articulate Rise isolates embedded HTML snippets inside separate iframes, the framework uses two self-contained code blocks connected through shared storage:

### Part A: Repeatable Reflection Question Block
- Placed inside any Rise lesson via **Multimedia > Embed** (or Rise's Custom Code Block).
- Each question uses a sequential key (`Rise_q1`, `Rise_q2`, `Rise_q3`, ...).
- Auto-saves every keystroke in real time and displays an immediate **`Saved to LMS & browser`** confirmation.

### Part B: Capstone Collation & PDF Summary Block
- Placed once at the end of the course (or at the end of a multi-course 30-to-60-day onboarding curriculum).
- Scans shared storage for every key matching your configured prefix (`Rise_q*`).
- Applies natural numeric sorting (`localeCompare` with `{ numeric: true }`) so reflections always appear in strict curriculum order (`q1, q2, ..., q10`) regardless of the order learners answered them.
- Opens a clean, print-ready Capstone Manager Journal window via `window.open('', '_blank')` and `document.write()` to bypass iframe sandbox restrictions, with print-only CSS (`@media print`) that hides instructions and formats the document cleanly for **Save as PDF**.

---

## Universal LMS Auto-Detect & Privacy

Every generated code block includes an automatic storage adapter that detects the active LMS runtime at load time and falls back cleanly without requiring external servers:

| Storage Layer | How It Works | Persistence & Limits | Best Use Case |
| :--- | :--- | :--- | :--- |
| **SCORM 2004 (3rd / 4th Ed.)** | Writes JSON to `cmi.suspend_data` via `API_1484_11` | Survives device switches and cache clears; **64,000-character** limit | Recommended default for Reach 360 and enterprise LMS deployments |
| **SCORM 1.2** | Writes JSON to `cmi.suspend_data` via `API` | Survives device switches; **4,096-character** limit | Short courses on legacy SCORM 1.2 LMS platforms |
| **xAPI / cmi5** | Persists state document via LRS `/activities/state` endpoint | Full server-backed state across sessions and devices | Modern LRS / xAPI-enabled curricula |
| **Browser `localStorage` Mirror** | Stores JSON locally under the host domain | No expiration; works across multiple courses on the same domain; cleared if Incognito or cache wipe is used | Instant zero-config fallback and cross-course standalone deployments |

All learner reflections stay strictly inside the learner's browser or your private LMS profile. Nothing is ever sent to an external API or third-party server.

---

## Quick Start for Instructional Designers

1. Open **Rise Manager Journal Studio** (`index.html`).
2. In **1. Questions & Theme**, configure your curriculum title, storage prefix (default `Rise_`), Rise accent color, font, and reflection questions across modules.
3. In **2. Code Blocks**, copy the generated HTML snippet for each **Part A** lesson block and paste it into Articulate Rise 360.
4. Copy the single **Part B (Capstone Publisher)** snippet and paste it into your final lesson.
5. When publishing to Reach 360 or your LMS, export as **SCORM 2004 (4th Edition)** to unlock the full 64,000-character `cmi.suspend_data` budget.

### Learner Safeguards (When Using `localStorage`)
- Add a brief Rise **Note** block in Lesson 1 advising learners to use a standard browser window (not Incognito/Private mode) and avoid clearing browser cache until they export their final Capstone PDF.
- Remind learners to allow pop-ups for your LMS domain if the Capstone print window is blocked on first click.

---

## Repository Contents

```text
.
├── index.html          # Rise Manager Journal Studio (admin & code block generator)
├── simulator.html      # Interactive Articulate Rise 360 Course Simulator
├── README.md           # Full documentation and implementation guide
├── assets/
│   └── rise-journal-sizzle-720p-v2.mp4   # 33-second product overview video
├── LICENSE             # MIT License
└── .nojekyll           # Ensures clean GitHub Pages static serving
```

## License

MIT License. Free to adapt for your organization's onboarding and leadership programs.
