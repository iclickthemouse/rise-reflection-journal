# Rise Reflection Journal

**A private, serverless cross-lesson and cross-course reflection journal for Articulate Rise 360 and Reach 360.**

A lot of real learning happens through reflection: taking in a new idea, connecting it to your own work, and writing down what you will do with it. In Articulate Rise 360, however, every lesson and embedded code block runs in an isolated sandbox. Learners answer reflection questions once and never see them again.

**Rise Reflection Journal** fixes that with tools L&D teams already own: no external servers, no databases, no third-party data collection. Learners answer Reflection Questions anywhere in a course (or across several courses), and at the end they publish every answer, in order, as one clean PDF they keep.

**[Open the Studio](https://iclickthemouse.github.io/rise-reflection-journal/)** · **[Try the Rise 360 Simulator](https://iclickthemouse.github.io/rise-reflection-journal/simulator.html)** · **[Watch the 33-second overview](assets/rise-reflection-journal-sizzle-720p.mp4)**

---

## Built For Any Reflective Curriculum

The same two code blocks work for any course or program where learners should see their own thinking add up over time, for example:

- **Manager and leadership onboarding** (the built-in example course)
- **New-hire onboarding** spread over 30, 60 or 90 days
- **Sales enablement and coaching** programs with weekly practice reflections
- **Compliance, ethics and safety** courses that ask learners to apply policy to their own role
- **Cohort academies and certificate programs** that span several Rise courses
- **Customer education** paths where learners plan how they will use what they learned

You write the Reflection Questions; the framework handles storage, ordering and the final PDF.

---

## Live Tools (GitHub Pages)

- **[Rise Reflection Journal Studio](https://iclickthemouse.github.io/rise-reflection-journal/) (`index.html`)**: Visual builder to author Reflection Questions, match your Rise 360 accent color, font, and corner radius, generate self-contained HTML embed code blocks, and test the live learner experience.
- **[Articulate Rise 360 Course Simulator](https://iclickthemouse.github.io/rise-reflection-journal/simulator.html) (`simulator.html`)**: Interactive 4-lesson Rise 360 example course (manager onboarding) with a live **LMS & Browser Storage Inspector** drawer (`SCORM 2004 cmi.suspend_data` + `localStorage` mirror) and an end-of-course Capstone PDF publisher.

---

## How It Works: Two-Part Architecture

Because Articulate Rise isolates embedded HTML snippets inside separate iframes, the framework uses two self-contained code blocks connected through shared storage:

### Part A: Repeatable Reflection Question Block
- Placed inside any Rise lesson via **Multimedia > Embed** (or Rise's Custom Code Block).
- Each question uses a sequential key (`Rise_q1`, `Rise_q2`, `Rise_q3`, ...).
- Auto-saves every keystroke in real time and displays an immediate **`Saved to LMS & browser`** confirmation.

### Part B: Capstone Collation & PDF Summary Block
- Placed once at the end of the course (or at the end of a multi-course program).
- Scans shared storage for every key matching your configured prefix (`Rise_q*`).
- Applies natural numeric sorting (`localeCompare` with `{ numeric: true }`) so reflections always appear in strict curriculum order (`q1, q2, ..., q10`) regardless of the order learners answered them.
- Opens a clean, print-ready Capstone Journal window via `window.open('', '_blank')` and `document.write()` to bypass iframe sandbox restrictions, with print-only CSS (`@media print`) that hides instructions and formats the document cleanly for **Save as PDF**.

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

1. Open **[Rise Reflection Journal Studio](https://iclickthemouse.github.io/rise-reflection-journal/)** (`index.html`).
2. In **1. Questions & Theme**, set your journal title, storage prefix (default `Rise_`), Rise accent color, font, and Reflection Questions across modules. The Studio starts with a manager onboarding example; replace it with your own content.
3. In **2. Code Blocks**, copy the generated HTML snippet for each **Part A** lesson block and paste it into Articulate Rise 360.
4. Copy the single **Part B (Capstone Publisher)** snippet and paste it into your final lesson.
5. When publishing to Reach 360 or your LMS, export as **SCORM 2004 (4th Edition)** to unlock the full 64,000-character `cmi.suspend_data` budget.

### Spanning Several Courses
Use the same storage prefix in every course of the program and place Part B only in the last one. The `localStorage` mirror is what carries reflections from one course to the next, as long as the courses are served from the same domain. SCORM `suspend_data` and xAPI state are saved per course (xAPI state is keyed to each course's launch activity ID), so on their own they keep reflections safe within a course but do not join several courses together.

### Learner Safeguards (When Using `localStorage`)
- Add a brief Rise **Note** block in Lesson 1 advising learners to use a standard browser window (not Incognito/Private mode) and avoid clearing browser cache until they export their final Capstone PDF.
- Remind learners to allow pop-ups for your LMS domain if the Capstone print window is blocked on first click.

---

## Repository Contents

```text
.
├── index.html          # Rise Reflection Journal Studio (admin & code block generator)
├── simulator.html      # Interactive Articulate Rise 360 Course Simulator (example course)
├── assets/
│   └── rise-reflection-journal-sizzle-720p.mp4   # 33-second product overview video
├── README.md           # Full documentation and implementation guide
├── LICENSE             # MIT License
└── .nojekyll           # Ensures clean GitHub Pages static serving
```

## License

MIT License. Free to adapt for your organization's onboarding, enablement, compliance and leadership programs.
