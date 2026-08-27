# RetroIQ — AI Sprint Retrospective Platform
## BlueBolt Hackathon 2026 · Cognizant Innovation

### What is RetroIQ?
An in-house, zero-licence AI sprint retrospective platform that auto-loads sprint data from Jira and Zephyr, surfaces patterns before the meeting, and guides teams through a structured 7-step retro. Built for Cognizant delivery teams on agile programmes.

### How to run the prototype
1. Open `RetroIQ-App.html` in any modern browser (Chrome, Edge, Firefox)
2. Click **Sign in with Cognizant SSO** — logs in as Prachi Joshi (Scrum Master)
3. Sprint 2.0 (Avengers Squad) loads automatically with stub data
4. Click **🚀 Let's Begin Retro** on the Dashboard to start the 7-step flow

### Features (v0.2 prototype)
- 📊 Dashboard — sprint data from Jira/Zephyr stub layer + live AI insights
- 🎮 Ice Breaker — multiplayer quiz with room codes (BroadcastChannel cross-tab sync)
- 🔄 Commitments — review previous sprint, roll forward or mark done
- 🎯 Sprint Goals — live team poll, one vote per person
- 📌 Retro Board — mood check-in, health radar, anonymous confessions, drag-and-drop stickies
- ✅ Actions — assign owners, roll to next sprint, unroll if needed
- 🏆 Recognition — quick wins wall, Star of Sprint voting, shoutouts, confetti completion

### Login (demo)
- **Cognizant SSO** → Prachi Joshi (SM) — sees all SM controls, settings, access approvals
- **Manual login** → enter any name, select QA/DEV/CLOUD/PO/BA role
- **Register** → request access, SM approves in Settings tab

### Technology
- Frontend: HTML5 / vanilla JS — single self-contained file, no build step
- AI: Anthropic API (claude-sonnet-4-6) — live sprint analysis
- Sync: BroadcastChannel API — cross-tab quiz sync
- Persistence: localStorage (v0.2) → Azure DB (v1.0 roadmap)
- Auth: Cognizant SSO simulation → real Azure AD (v1.0 roadmap)

### Hackathon submission files
- `RetroIQ-App.html` — working prototype
- `208942_RetroIQ-AI Sprint Retrospective Platform.pdf` — full project brief with cost analysis
- `Architecture-Technical.svg` — component + integration architecture diagram
- `Architecture-UserFlow.svg` — 7-step retro session flow diagram

### Team
Built by Prachi Joshi Lead Quality Engineer at Cognizant working for Virgin Money Client for the BlueBolt Hackathon 2026.

### Cost saving
£179,800/year across 20 Cognizant delivery teams
(£142,740 hours saved + £36,800 licence costs avoided)
