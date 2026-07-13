# ✦ Life OS — build the life you want

A personal life operating system in **one HTML file**. No accounts, no servers, no tracking — everything lives privately in your browser.

## What it does

- 🗂️ **Windows, like browser tabs** — every part of the app is optional. Open what serves you, close the rest.
- 🔬 **Research** — a vault for links, notes and questions to explore.
- 🧭 **Life Design** — 10 guided questions (The Dream, The Dark Timeline, Steal Their Fire…) plus a 5-angle deep dive for every goal: The Fuel, The Ripple, The Battle Plan, Walls and Hammers, The Scoreboard.
- 🎯 **Areas & goals** — custom life areas with visions, goals, milestones and tasks.
- 🔁 **Habits** — daily check-ins, streaks optional.
- 📓 **Journal & wins** — daily reflections; achieved goals log themselves as wins.
- 🖼️ **Vision Board** — images of the life you're building (compressed, stored locally).
- 🤖 **AI Coach** — optional: connect your own Claude API key or free local AI (Ollama). It reads your goals and coaches you.
- 📎 **Files on every window** — attach PDFs, notes, screenshots (IndexedDB, up to 80 MB per file).
- 🎨 **14 themes** — hard colors that take over the page, plus living animated worlds: Cyberpunk ⚡, Matrix 💻, Galaxy 🌌.
- 💾 **Backup/restore** — one-click JSON export/import.

## Run it

Open `index.html` in any modern browser. That's it.

Host it anywhere static (GitHub Pages, Netlify, Cloudflare) — every visitor's data stays in their own browser.

## AI Coach setup (optional)

**Free local AI** (needs a decent GPU):

    # install from ollama.com, then:
    ollama pull llama3.1
    OLLAMA_ORIGINS=* ollama serve

**Or Claude API:** get a key at console.anthropic.com and paste it in the Coach window. Keys never leave your browser.

## Tech

Vanilla HTML/CSS/JS — zero dependencies, zero build step. State in `localStorage`, file attachments in IndexedDB, canvas-based theme animations and confetti.

---
*Built with Claude.*
