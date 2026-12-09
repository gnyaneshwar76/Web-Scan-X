# Reel notes: everything you shared, in one place

> **Main rule (set by the owner, 9 Dec 2026): this file is ADD-ONLY.**
> Nobody may remove or change anything already written here: not people, not AI tools, not the owner's assistant.
> You may only add new reels at the end (a new row in the table and a new numbered section).

All the tips you sent me from Instagram reels and similar posts, in the order you sent them.
For each one: what it said, what we **used** in WebScanX, and what we **skipped** (with why).
Last updated 28 Nov 2026.
New reels added 9 Dec 2026.

| # | Date | Reel | Used? |
|---|---|---|---|
| 1 | Oct | 7 types of AI agents you can build in Claude (Joshua) | Partly: how our agent team works |
| 2 | 24 Oct | App and website file types (Android, iPhone, Mac, Windows, web) | Yes: what WebScanX scans |
| 3 | 30 Oct | 9 fixes that make an app look cheap (Modern Marketing Lab) | Yes: dashboard design rules |
| 4 | 30 Oct | One accent colour, 3 palettes (UXUI_COACH) | Rule yes, palettes no |
| 5 | 30 Oct | 15 prompt docs for vibe coding (Hitesh TECH AI) | 2 of 15 docs |
| 6 | 22 Nov | 20 tricks to "de-slop" an AI-made website (Aidan) | 6 applied, 14 already fine |
| 7 | 28 Nov | Vibe coder vs developer (Arpit) | Point 1 yes: crash traces; found and fixed a real bug |
| 8 | 9 Dec | Aurora Login: animated sign-in page (Dev3 Technologies) | No: WebScanX has no login; heavy motion breaks our calm rules |
| 9 | 9 Dec | 10 app navigations that don't feel like AI slop (Arshan Adili) | No for now: phone-app ideas; our dashboard is a web page |

---

## 1. Seven types of AI agents in Claude (Joshua)

**What it said**
1. **Tool agent**: does one action in another app (send an email, make a Notion page).
2. **Skills agent**: you teach it a process once; it repeats it the same way every time.
3. **Sequential agents**: a chain; one agent's output is the next one's input (design, then code, then marketing).
4. **Parallel agents**: several agents work at the same time, and the results are joined at the end.
5. **Router agent**: a front desk that sends each request to the right place.
6. **Human-in-the-loop agent**: does the work but stops and waits for your OK before anything risky (money, emails, publishing).
7. **Orchestrator agent**: a lead agent that hands tasks to specialist agents.

**Used**
- Orchestrator: our setup is one manager plus area agents (detect, api, report, ui, test, reviewer...). See `.claude/agents/` and `.claude/team/OWNERS.md`.
- Parallel: in big rounds several agents worked at once (for example the scanner, server and legal agents on 10 Nov), and I joined and tested their work.
- Human-in-the-loop: your owner rules. Nothing is pushed, deleted, installed or downloaded without your yes.

**Skipped**
- Router agent: not needed. Requests come only from you, so there is nothing to sort.

---

## 2. App and website file types

**What it said**
- Android: `.apk` (install file), `.aab` (Play Store bundle). iPhone: `.ipa`.
- Mac: `.app`, `.dmg` (disk image), `.pkg` (installer). Windows: `.exe`, `.msi`.
- Websites: `.html`, `.css`, `.js` (front end); `.php`, `.py`, `.jsp` / `.do` (server side).

**Used**
- WebScanX reads all the app types: `.apk .aab .ipa .app .dmg .pkg .exe .msi`, plus `.dll` and `.sys`. These are basic static checks only. `.aab` and `.msi` are limited, and a `.dmg` must be mounted first.
- Source-code folders: `.html .js .php .py .jsp` and more are checked by the code scanner.
- Websites are scanned live, by URL.

**Later decision**
- App scanners are now **frozen**. The review said to do web scanning well first. They still work, but get no new work.

---

## 3. Nine fixes that make an app look cheap (Modern Marketing Lab)

**What it said**
1. Emoji icons → plain text labels.
2. Neon gradients → calm neutrals plus one accent colour.
3. Random spacing → an 8 px grid: 4, 8, 16, 24, 32.
4. Many font sizes → 4 sizes: 12, 14, 20, 32, with real weights.
5. Glow and shadows → 1 px border and one corner radius.
6. Noisy badges and "!!" → real data ("+12% vs last week").
7. Rainbow bar charts → one simple line chart.
8. Emoji status pills → a small dot plus a word.
9. Three buttons → one clear main action.

**Used (dashboard, Phase 2)**
- Cut from 12 font sizes to 4 (12, 14, 20, 32); nothing under 12 px for reading.
- One calm teal accent and no neon. One spacing scale. A 1 px border and no glow.
- History status is now a dot plus a word (Running, Done, Failed, Stopped).
- One main button per screen; dead buttons removed.
- "Fix these first" box with real findings, not badges.

**Skipped**
- Their green accent `#1F5C4E` and the white theme: we kept our dark theme and teal.
- The line chart: the dashboard has no charts.

---

## 4. One accent colour changes everything (UXUI_COACH)

**What it said**
- The 60-30-10 rule: 60% base colour, 30% second colour, 10% accent.
- 3 example palettes: Futuristic Tech (black, blue, neon rose), Modern Floral (silver, aubergine, marigold), Dance Studio (mocha, platinum, lavender).

**Used**
- The 60-30-10 idea: a dark base, grey second colour, and teal used only for the main action and highlights.

**Skipped**
- All 3 palettes. Neon and floral colours don't suit a security tool that must look trustworthy.

---

## 5. Fifteen prompt docs for vibe coding (Hitesh TECH AI)

**What it said**
Write 15 docs in order, each built on the last, so the AI doesn't lose track:
PRD, DESIGN, ARCHITECTURE, DATABASE, API, AGENTS, README, PLAN, SETUP, FEATURES, AUTH, MCP, INTEGRATIONS, TESTING, DEBUGGING.

**Used**
- `docs/ARCHITECTURE.md`: a one-page map of how WebScanX is built.
- `docs/TESTING.md`: what the tests cover, plus the real-use checklist you run before every release.
- We already had the same ideas under other names: `README.md`, `docs/PLAN.md`, `CLAUDE.md` (our "AGENTS" guardrails file).

**Skipped**
- DATABASE, AUTH and INTEGRATIONS: WebScanX has no database, no logins and no payments.
- MCP, FEATURES, SETUP, DEBUGGING and PRD: they would be extra files with little new content. Fewer, current docs are better than many stale ones.

---

## 6. Twenty tricks to "de-slop" an AI-made website (Aidan)

**What it said**
- **Visual:** no purple gradient background, no gradient text, no glow, no glossy 3D blob, no emoji in the menu.
- **Words:** no tag above the headline ("AI-Powered"), say what it actually does, cut hype words, no fake reviews.
- **Layout:** stop centring everything, one main button, a 4-point spacing grid, not every corner rounded.
- **Type and parts:** a font that isn't Inter, no stat banner ("10k+ users"), no tiny ALL-CAPS labels, no icon box on every card, every card says something real.
- **Motion and focus:** stop bouncing animations, give the page one focal point.

**Already fine (14)**
- No purple, no gradient or glowing text, no blob, no emoji.
- No hype words and no fake reviews; it says what it does.
- One main button, a spacing grid, no pill shapes.
- A system font (not Inter), no stat banner, no icon boxes, real card text.

**Applied on 22 Nov (6)**
- Removed the tag line above the headline.
- Removed the tiny ALL-CAPS section labels.
- Stopped the scrolling text strip and the blinking dot.
- Removed the glow and dot texture behind the headline.
- Flattened the tilted 3D picture and removed the big faded footer word.
- Left-aligned the headline and section titles.

**Kept on purpose**
- Capitals inside the sample report and the dashboard picture, because they copy the real app.

---

## 7. Vibe coder vs developer (Arpit)

**What it said**
AI can build an app that looks like it works. A developer keeps it alive in real use. Three tests:
1. **A crash with only "500 error"** and no stack trace: you need logs and the real cause, not a guess.
2. **Slow at 1 lakh users:** database indexes, fewer queries, load testing.
3. **A payment webhook arriving twice:** the order gets made twice; you need idempotency (doing the same thing twice has the same effect as once) and locking.

**Used (28 Nov)**
- Point 1 fitted us exactly. When a scanner crashed, WebScanX kept only one short line like "TypeError: ...". Now the full trace prints in the terminal. Reports and the dashboard still show only the short line, because they get shared.
- Testing this found a **real bug**: if the only check that ran crashed, WebScanX said "Could not reach the site" (the wrong cause). It now reports a crash (exit 4). New automated test added.

**Skipped for now**
- Point 2: WebScanX runs on one person's computer, so there are no lakh users to slow it down.
- Point 3: there are no payments yet. **Remember it if Razorpay is added** in Phase 4: the same payment message must never create two orders.

**For you personally**
The reel's real message suits your CV goal. Be able to explain WebScanX's own hard parts in an interview: why the safety guard blocks private addresses, why each scan has its own thread, and what happens when one scanner crashes.

---

## 8. Aurora Login: animated sign-in page (Dev3 Technologies)

**What it said**
A login page built with Three.js and GSAP. The sign-in card forms out of moving aurora light over mountains. Each key press sends a light pulse into the sky. A wrong password makes a red storm. The right one floods the sky and shows a welcome screen. The bottom half of the video shows the code. It is an advert for a paid template.

**Used**
- Nothing.

**Skipped (why)**
- WebScanX has no login or accounts: it runs on your own computer.
- Big animation goes against our design rules (calm colours, no neon, little motion, respect "reduce motion"). A security tool must look serious and trustworthy, not flashy.
- Three.js and GSAP would add heavy libraries for no user benefit.

**Keep in mind**
- One small idea is good: the screen reacts clearly to what you do (typing, wrong input, success). Our dashboard already does this in a quiet way: error messages, a Stop button, and status dots.
- If a login is ever added (for example a paid cloud version), a wrong password must never say whether the email exists.

---

## 9. Ten app navigations that don't feel like AI slop (Arshan Adili)

**What it said**
Most vibe-coded apps have the same boring bottom tab bar. Ten better options: 1. it shrinks when you scroll; 2. a floating pill; 3. it grows into a menu; 4. swipe between tabs; 5. animated icons; 6. search at the bottom; 7. a drawer that pushes the screen over; 8. hold for shortcuts; 9. the big title shrinks into the top bar; 10. swipe back from anywhere.

**Used**
- Nothing for now.

**Skipped (why)**
- These are for phone apps. WebScanX's dashboard is a web page with a sidebar and a phone layout. It has no bottom tab bar to fix.
- Swipe and hold gestures are hidden: people do not know they exist, and they are hard to use with a keyboard. Our rule is that everything must work with a keyboard.

**Keep in mind**
- If a WebScanX phone app is ever made, use 9 (big title that shrinks) and 6 (search at the bottom, easy for the thumb). They are the most useful and the least flashy.

---

## How I handle new reel notes
1. Check each tip against the real WebScanX code or page.
2. Use only what fits a security tool that must look trustworthy. Skip the rest and say why.
3. Add the result to this file, so everything stays in one place.
4. Only add. Never remove or change what is already written (owner's main rule).
