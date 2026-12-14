# Karan Kansal — Portfolio

Personal portfolio site.

Software Engineer. Agentic AI and retrieval on top of Java and Python backends — LangChain,
LangGraph, Qdrant, Spring Boot, FastAPI. Previously Yamaha Motor Solutions, building backend
modules and REST APIs across a layered full-stack architecture.

## Built with

Plain HTML, CSS and JavaScript in a single file — no framework, no build step, no dependencies.
Project cover art is generated in-page as SVG, so the site ships with one photo and a PDF and
nothing else.

**Dark and light themes.** Dark is near-black with ivory type and an orange accent; light is warm
paper with deep orange. The toggle sits in the nav. A first visit follows the OS setting; after
that the visitor's choice is remembered in `localStorage`, and an inline `<head>` script applies it
before paint so there's no flash.

The hero portrait is drawn as a halftone on canvas from `assets/profile.jpeg` — dot size follows
brightness, the white studio backdrop is cut away, and dots near the pointer swell. The About
section has a dot-field canvas with three states (Schema, Contracts, Inference) switched by the
Data / API / AI buttons. Both respect `prefers-reduced-motion`.

- Responsive down to 360px, no horizontal overflow
- Keyboard accessible — project cards are buttons, `Esc` closes the expanded view
- Scroll progress bar; native scrolling untouched
- Fonts: Instrument Serif, DM Sans, JetBrains Mono, with system fallbacks

## Projects featured

| Project | What it is |
|---|---|
| [Accountable.ai](https://accountableai.in) | AI study planner for exam aspirants with daily mentor reports — React Native, Supabase, OpenAI (live on Android) |
| [PeaceCore](https://peacecore.in) | Platform connecting clients with vetted remote developers — Spring Boot, Spring Security, React, AWS EC2 (live) |
| [VoiceRAG Studio](https://github.com/iamkarankansal/voicerag-studio) | Real-time voice agent answering from knowledge bases with citations — LiveKit, OpenAI Realtime, Gemini Live, Qdrant |
| [TripSync](https://github.com/iamkarankansal/trypsync-app) | Group trip planner with expense splitting and an AI trip-plan agent — Spring Boot, React, MySQL, Redis, FastAPI, LangGraph, Gemini ([live demo](https://tripsync-web-v2nz.onrender.com/)) |
| [PaperMind](https://github.com/iamkarankansal/Papermind) | Multi-tenant RAG application with citations — Java, Spring Boot, Spring AI, Gemini, pgvector, React ([live demo](https://papermind-theta.vercel.app/)) |
| [PDF RAG](https://github.com/iamkarankansal/PDF_RAG) | Semantic search and grounded Q&A over PDFs — Python, LangChain, OpenAI, Qdrant, FastAPI |
| [Vibe Coding Agent](https://github.com/iamkarankansal/Vibe_Coding_Agent) | Terminal AI coding agent on LangGraph — ReAct reasoning, resumable sessions |

## Contact

[Email](mailto:kkansal171@gmail.com) · [LinkedIn](https://www.linkedin.com/in/karan-kansal-866353252/) · [LeetCode](https://leetcode.com/u/kkansal171/) · [GitHub](https://github.com/iamkarankansal)

---

<details>
<summary><b>Maintenance notes</b></summary>

### Structure

```
index.html    everything — markup, styles, scripts, generated cover art
assets/       profile photo + résumé PDF
```

### Editing

- **Page text** — edit the HTML. Sections are commented and numbered.
- **Projects** — edit the `PROJECTS` array in the `<script>` block. The work list and the
  write-ups both build from it. The first `FEATURED` (4) render as large rows, the rest as
  compact rows.
- **Live demo buttons** — set `demo: 'https://...'` on a project; `''` hides the button.
- **Cover art** — `ART_SETS.dark` and `ART_SETS.light` hold two gradient stops, an accent and
  a motif per project. Motifs available: `chat` (a grounded answer with its citation), `phone` (a locked daily plan, streak and mentor email), `voice` (a mic, waveform and cited answer), `network` (a client linked to vetted developers),
  `vectors` (a document embedded into a searched point cloud) and `terminal` (a terminal
  window above a reasoning loop) and `route` (a numbered trip route beside a split bill).
- **Colors** — CSS variables in the `:root` block at the top; `:root[data-theme="light"]`
  right below overrides the same names. Translucent accents read from `--accent-rgb` /
  `--glow-rgb` / `--blue-rgb`, so changing the brand hue is a one-line edit.
- **Animation** — `DENSITY` (how busy) and `SPEED_MS` (how fast) in the hero animation block.

### Media

The hero photo is `assets/profile.*` — `.jpeg`, `.jpg`, `.png` and `.webp` all work, tried in
order, falling back to a drawn `KK` monogram if none is found. The frame is circular, so a
square headshot works best.

To use a real image for a project instead of the generated art, set `cover: 'assets/x.png'`
on that project; `video: 'assets/x.mp4'` overrides both.

### Deploying (GitHub Pages)

Create a **public** repo named exactly `iamkarankansal.github.io`, then:

```bash
cd <this folder>
git init -b main
git add -A
git commit -m "Portfolio site"
git remote add origin https://github.com/iamkarankansal/iamkarankansal.github.io.git
git push -u origin main
```

Repo → **Settings → Pages**, source `main` / `/ (root)`. Live at
`https://iamkarankansal.github.io` in a minute or two.

Later edits: `git add -A && git commit -m "update" && git push`.

</details>
