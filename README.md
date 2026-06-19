# 🐿️ The Grove Planner

A free, Grove-themed time-management planner for University of Mississippi (Ole Miss) students. Schedule assignments, tests, meetings, and scaffolded work; build custom notecards; and set reminders — all in one bold, Ole Miss–colored page.

**It's a single self-contained `index.html` file.** No build step, no server, no dependencies, no tracking. Everything a student saves stays in their own browser (localStorage). Works offline once loaded.

---

## ✨ Features

- **Typed items with 3D icons** — Assignment, Test/Exam, Meeting, Scaffold Work, Class, Study Session, Personal, each with its own icon and color.
- **Scaffold work** — break a big assignment into milestone steps with a live progress bar.
- **Custom notecards** — make decks and study them with a flip-to-reveal study mode.
- **Reminders, three honest ways:**
  - Browser pop-up notifications (while a tab is open)
  - "Add to Google Calendar" links per item
  - A full **`.ics` calendar export** (with alarms) for Google / Apple / Outlook — these alert even when the page is closed
  - One-tap **Email / Text / Copy-for-DM** buttons that pre-write the reminder
- **Customize** — your name, your Grove Squirrel's name, accent color (Ole Miss palette), plus JSON **backup export/import** and reset.
- **Bold, layered Ole Miss styling** — navy + crimson + powder blue, extruded display type and stacked-shadow cards.

---

## 🚀 Deploy to GitHub Pages

### Option A — drag & drop (no command line)
1. Create a new repository on GitHub (e.g. `grove-planner`).
2. Click **Add file → Upload files** and drag in everything from this folder (`index.html`, `.nojekyll`, `README.md`, `LICENSE`).
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
5. Wait ~1 minute. Your site will be live at:
   `https://<your-username>.github.io/grove-planner/`

### Option B — command line
```bash
cd grove-planner
git init
git add .
git commit -m "Add The Grove Planner"
git branch -M main
git remote add origin https://github.com/<your-username>/grove-planner.git
git push -u origin main
```
Then enable Pages under **Settings → Pages** as in Option A.

> The included `.nojekyll` file tells GitHub Pages to serve the files as-is.

---

## 🛠️ Editing it

Everything lives in `index.html`:
- **Colors / theme** — the CSS `:root` variables near the top.
- **Item types & icons** — the `TYPES` and `ICONS` objects in the `<script>`.
- **Mascot** — the `SQUIRREL()` SVG function and the "Grove Squirrel says…" messages in `squirrelMessage()`.

It's meant to be an editable starting point — fork it and make it yours.

---

## 🔒 Privacy

No accounts, no analytics, no network calls. All data is stored only in the visitor's browser via `localStorage`. Clearing browser data (or using the in-app **Reset**) erases it. Students can back up their data from the **Customize** tab.

## 🤖 AI disclosure

This planner was created with the assistance of an AI coding assistant (Claude) and is intended as an editable, adaptable resource.

## 📄 License & attribution

Released under the [MIT License](LICENSE) — free to use, adapt, and share with attribution. Not affiliated with or endorsed by the University of Mississippi; "Ole Miss," "Rebels," and "The Grove" are referenced affectionately for the campus community.
