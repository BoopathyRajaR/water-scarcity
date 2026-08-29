# Day Zero 💧 — Urban Water Scarcity Response Site

A single-page website built for a hackathon on urban water scarcity: what happens when a city wakes up **70% short of its water supply**, and what residents/officials can do about it.

No backend, no build step — it's one static HTML file that runs anywhere, including GitHub Pages.

## Live demo
Once deployed with GitHub Pages (see below), your link will look like:
`https://<your-username>.github.io/<repo-name>/`

## Features

- **Situation dashboard** — reservoir level, days of supply left, per-zone rationing schedule. Clearly labeled as simulated demo data.
- **Solutions grid** — 8 practical responses to water scarcity, from immediate/cheap (fix leaks) to long-term/capital-heavy (desalination), tagged by impact and cost.
- **Rotating conservation tips** — a new water-saving tip on each click.
- **Emergency contacts** — placeholder numbers for water board, disaster management, leak reporting, and tanker requests. **Replace with your actual city's numbers before presenting or deploying for real use.**
- **Quick Help assistant** — a guided, button-based decision tree (not a freeform chatbot) so it never breaks live during a demo. Walks users to the right contact or section for their situation.
- **Scroll-linked water gauge** — a fixed side gauge that visually drains as you scroll down the page, tying the UI to the topic.

## Tech stack

Plain HTML, CSS, and vanilla JavaScript. No frameworks, no npm install, no build process.

## Project structure

```
.
├── index.html   # everything: markup, styles, and script in one file
└── README.md
```

## Run it locally

Just open `index.html` in a browser — double-click it, or:

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

No server required.

## Before you present or deploy

- [ ] Replace the emergency contact numbers in the **Emergency** section with your real city's water board / disaster management / leak-reporting lines.
- [ ] Swap the dashboard's simulated numbers for real figures if you have them, or keep the "simulated data" label if you don't — never present fake numbers as real ones.
- [ ] Optionally retheme the copy from the generic "Day Zero" framing to your specific city name.

## Customizing

- **Tips** — edit the `tips` array near the top of the `<script>` block in `index.html`.
- **Solutions** — each is a `.sol-card` block in the `#solutions` section; copy/paste one to add more.
- **Assistant flow** — edit the `flow` object in the script to add more guided questions/answers.

## License

MIT — free to use, modify, and submit for your hackathon.

---
Built for a hackathon on urban water scarcity.
