# BriefReady — Client Request to Scope & Brief Clarity Engine

**CodeAstra India 2026 (Round 2 Submission) — Team QUANTUMx**

BriefReady converts messy, informal client project requests (WhatsApp messages, emails, chat dumps) into an **evidence-locked Scope Audit, editable Project Brief, interactive Deliverables Checklist, and prioritized Client Questionnaire**—without silently inventing unstated assumptions.

---

## Key Features Built

1. **Dual-Mode Analysis Engine**
   - **Real-Time Client-Side NLP/Regex Extraction:** Dynamically parses any custom pasted request to detect page counts, named sitemap sections, concrete features, design systems/references, content/asset ownership, deadlines, budgets/currencies, hosting/handoff criteria, and 27+ vague buzzwords (`modern`, `simple`, `clean`, `ASAP`, `quickly`, `affordable`, etc.).
   - **1-Click Sample Scenarios:** Includes 4 instant test presets (*Problem Brief Example*, *Vague WhatsApp Message*, *Detailed Agency Email*, *Mid-Scope Redesign Request*).
2. **Side-by-Side Traceability Workspace**
   - **Left Panel:** Displays the original pasted request with interactive inline color-coded highlights (**Green** = Confirmed fact, **Amber** = Unclear/vague term). Clicking any highlight jumps to and spotlights the matching audit card.
   - **Right Panel (4 Live Tabs):**
     1. **Scope Audit Matrix:** Filterable by status (`All`, `Confirmed`, `Unclear`, `Missing`) and across 6 scope dimensions (`Pages & Structure`, `Core Features`, `Design & UX`, `Content & Assets`, `Timeline & Budget`, `Definition of Done & Tech`) with exact verbatim quote citations.
     2. **Editable Project Brief:** Inline-editable brief fields grounded in verbatim source quotes; unresolved fields stay visibly labeled **`To be confirmed`** until edited by the user.
     3. **Interactive Deliverables Checklist:** Separates **Confirmed Deliverables** from **Blocked / Pending Client Confirmation**, with inline editing, completion checkboxes, promotion from blocked to confirmed, and custom item creation.
     4. **Prioritized Client Questionnaire:** Ranked **P1 (Blocker)**, **P2 (High)**, and **P3 (Nice-to-have)** questions with toggle/edit support, **WhatsApp/Chat** vs. **Formal Email** tone switcher, live message preview, and 1-click Copy.
3. **Judge-Winning Polish & Privacy**
   - **Live Scope Clarity Score (0–100%)** radial gauge and **Risk Alert Banner**.
   - **1-Click Export:** Copy formatted Markdown brief, download `.md` or `.txt` reports, or print a clean PDF brief report.
   - **Built-in Anti-Hallucination Logic Modal** explaining verbatim character-offset grounding.
   - **Zero External Backend / 100% Browser-Side:** Draft edits persist locally via `localStorage` with instant Clear Workspace reset.

---

## Running & Deploying (Zero Build Step Required)

Because `index.html` is a self-contained React 18 + Tailwind CSS application with zero backend dependencies:

- **Run Locally:** Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
- **Deploy to Vercel / Netlify / GitHub Pages:** Push this folder to a public GitHub repository and connect it to Vercel, Netlify, or GitHub Pages as a static site (Output directory: `.`).

---

## Team QUANTUMx — Roles & Contributions

- **Vijay Aditya BC (Team Leader):** Overall product architecture, anti-hallucination verbatim grounding rules (`slice(start, end)`), Clarity Score model, deployment, and submission coordination.
- **J Hithaish Gowda:** Split-pane workspace UI/UX, interactive inline highlight-to-card syncing, inline editable Project Brief, Deliverables Checklist state, and `localStorage` / Print / Export flows.
- **Chris Ronak disilva:** Rule-based NLP/regex extraction patterns, vague-buzzword & 6-dimension scoping taxonomy, P1/P2/P3 client-question prioritization, realistic sample presets, and end-to-end testing.

---

## Submission Integrity & External Tool Disclosure

In accordance with CodeAstra India 2026 General Rules (Rules 5, 6, 7 & Submission Integrity):
- **Open-Source Libraries / CDNs Used:** React 18 & ReactDOM 18 (MIT), Babel Standalone (MIT), Tailwind CSS Play CDN (MIT), Inter font (Google Fonts).
- **AI Assistance:** AI coding assistance was used for productivity during development and UI structuring; all extraction rules, anti-hallucination constraints, and UI logic were reviewed and verified by the team.
