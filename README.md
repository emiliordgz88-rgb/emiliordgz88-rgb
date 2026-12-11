# Emilio Rodriguez

**AI Systems & Product Builder** · Greater Phoenix Area (Remote)  
[PropsPal](https://propspal.com) · [touch-qa-mcp](https://github.com/emiliordgz88-rgb/touch-qa-mcp) · [LinkedIn](https://www.linkedin.com/in/emiliorodriguez-ai)

I build and ship production web, mobile, and automated data systems using AI coding agents (`Claude Code`, `Codex`, `Antigravity`)—owning product direction, system architecture, quality guardrails, automated testing, CI/CD, and live operations.

> **2026 Snapshot:** **4,812 commits** (Top 1%) · **123-day streak** · **220+ PRs** · **8 private production repositories**  
> *Product repositories are private IP; open-source tooling ([`touch-qa-mcp`](https://github.com/emiliordgz88-rgb/touch-qa-mcp)) is public below—happy to walk through architecture, test harnesses, and live demos.*

---

### Flagship Project — [PropsPal](https://propspal.com)
*TradingView-style player-prop trading terminal for NBA, NFL, NHL, and MLB (Oct 2026 – Present · 1,000+ commits)*

![PropsPal Full Chart Terminal — Clear Rate, Indicators & Live Books](./propspal-full-chart.png)
*Full Chart terminal: historical Clear Rate against nightly sportsbook lines, amber prop line, SMA overlays, Minutes pane, Game Log, and 17-book live odds ladder.*

![PropsPal Games Slate & Prop Preview](./propspal-games-preview.png)
*Desktop Games Slate & Prop Preview: live price-move tape, multi-game slate, signal cards, and in-place Prop Preview with Clear Rate bar chart and amber prop line.*

![PropsPal iOS App — Games, Interactive Chart & Signals](./propspal-ios-showcase.png)
*Native iOS app (Capacitor / TestFlight): multi-game slate with live Price Moves tape, touch-gesture trading chart with amber Clear Rate line and Book RSI, and Signals board.*

- **Product & Stack:** Full-stack SaaS platform built with `React`, `TypeScript`, `Tailwind`, `TradingView Lightweight Charts`, `Python / FastAPI`, `Capacitor iOS (TestFlight CI)`, `Stripe`, and `Linux / systemd`.
- **Custom MCP QA Server:** Built a browser and mobile QA tool (`Chrome` + `WebKit`) speaking Model Context Protocol (MCP) so coding agents visually inspect and interact with the live UI across desktop and 3 iPhone sizes — generalized and open-sourced as [`touch-qa-mcp`](https://github.com/emiliordgz88-rgb/touch-qa-mcp).
- **Automated Quality & Self-Healing CI/CD:** Enforced strict design, API, and data-truth rules backed by automated tests (`Pytest`, `Vitest`) plus a production incident pipeline where live alerts trigger safe retries or hand off to headless Claude Code in GitHub Actions to open tested PRs—shipping only when speed and data gates pass.

---

### Open Source — [`touch-qa-mcp`](https://github.com/emiliordgz88-rgb/touch-qa-mcp)
*Zero-dependency MCP server for real multi-touch mobile gestures, changed-frame motion contact sheets, and Chrome / Safari WebKit QA*

- **Real Multi-Touch Over Raw CDP:** Dispatches native 60 Hz eased `tap`, `hold`, `drag`, `swipe`, and two-finger `pinch` gestures with visible finger rings and fading motion trails — no Mac, Xcode simulator, or physical phone required.
- **Vision-First Motion Contact Sheets:** Records screencast frames during gestures and stitches only changed frames into one timestamped contact sheet PNG so AI coding agents can verify animations and touch physics in a single image call.
- **Dual Engine + Automated Tests:** Zero runtime npm dependencies (`Node 22+` built-in `WebSocket`), optional `Playwright WebKit` for Safari checks, custom `window.__touchQARegister` state diffs, and a self-contained gesture playground with passing E2E tests.

---

### QuantEdge — 4-League Automated Data & Scoring Engine
*Mar – Nov 2026 · 3,400+ commits · 170+ PRs*

- Built and operated a 24/7 Linux VPS pipeline across MLB, NFL, NBA, and NHL (`Python`, `systemd timers`, `REST APIs`, `Pillow`, `Discord`).
- Engineered slate-driven wave scheduling, calibrated probability scoring, multi-book median pricing, live mid-game result grading, closing-line (CLV) tracking, and nightly compressed DB archival.
- Enforced strict per-sport release gates: unseen-season zero-hindsight replays, no-send live slate audits, deploy guards, and Codex code review before every deploy.

---

### Additional Builds

| Project | What It Does | Stack |
|---|---|---|
| **MLO Study Lab** | Full-stack SAFE mortgage-licensing exam prep SaaS with spaced repetition, practice exams, and a RAG-grounded AI tutor using deterministic server-side math & grading guardrails | `FastAPI`, `SQLAlchemy`, `React`, `TypeScript`, `OpenAI / Gemini APIs` |
| **Prediction Market Lab** | Live orderbook collectors, no-vig fair-value models, fill/queue simulator, and 10+ preregistered out-of-sample pass/fail tests across Polymarket US & Kalshi | `Python`, `WebSockets`, `SQLite` |
| **Thumbnail Lab** | Creator-likeness-locked YouTube thumbnail pipeline with automated video frame scoring, face detection, and a crash-safe hard API spend cap | `Python`, `FFmpeg`, `MediaPipe`, `OpenCV`, `OpenAI Images API` |
| **Backyard Configurator** | Interactive 3D backyard design studio turning editable spatial concepts into live planning budgets and structured contractor leads | `React`, `TypeScript`, `Three.js / React Three Fiber`, `Playwright` |

---

### How I Build With AI
- **Specs & Guardrails First:** Clear contracts, shared multi-agent rules, and automated tests that prevent regressions across every PR.
- **Right Tool for the Job:** Strict boundaries between what AI handles (building, triage, retrieval, explanations) vs. deterministic code (math, grading, data accuracy, spend limits, ship gates).
- **Verified in Production:** Live latency budgets, data-integrity monitors, and out-of-sample testing before trusting any output.

### Stack
`Python` · `FastAPI` · `TypeScript` · `React` · `Tailwind` · `SQLAlchemy` · `SQLite` · `Linux / systemd` · `GitHub Actions (CI/CD)` · `Playwright` · `Pytest` · `Vitest` · `Capacitor iOS` · `Stripe` · `MCP` · `RAG` · `WebSockets` · `Three.js` · `Claude Code` · `Codex` · `Antigravity`
