# Plan — GitHub Portfolio for Khadija Kord (Data & AI Engineer)

## Problem & approach
Build a personal GitHub portfolio for **Khadija Kord, Data & AI Engineer** that is professional, lightly funny, goal‑oriented, and **starts with WHY** (Simon Sinek Golden Circle: Why → How → What).
Deliver two ready‑to‑push repos in the workspace folder:
1. `khadija-kord.github.io/` — GitHub Pages website (plain HTML/CSS/vanilla JS, no build step, no framework).
2. `khadija-kord/` — GitHub profile README that links to the site.

`khadija-kord` is a **placeholder username** (matches LinkedIn `/in/khadija-kord`); it's centralized so it's easy to rename once the account exists.

## Source of truth (all content grounded in the uploaded files)
- Power BI Developer CV (latest), Business Analyst CV, older resume → experience, dates, education, skills, languages, certificates with credential IDs.
- `Khadija_Kord_Project_Portfolio.docx` → Microsoft/Apeiron project work.
- `Projects/` PDFs → Master's projects (USM). Certificates folder → certificate PDFs.
- PBIX + Arabic sales/inventory/finance reports → BI case study (description only).
Anything I draft that isn't in the sources (WHY statement, goals, jokes) is marked as **draft for Khadija to edit**.

## Decisions (confirmed with user)
| Topic | Decision |
|---|---|
| Format | GitHub Pages site + profile README |
| Microsoft work | Show internal project names (Atlas, Altra/Dr. Migrate), **no internal metrics** (QA scores, case counts, page counts) and **no colleague names**. I'll also omit security/compliance specifics (S360 findings, TRIP threat‑model) as they're security‑sensitive. |
| Client BI data | Case study + screenshot placeholders; **raw PBIX/XLSX/PDF not published** |
| Contact | Email, LinkedIn, GitHub, phone |
| WHY | I draft from her story; she edits |
| Goal | Job opportunities + freelance → include "Work with me" services CTA |
| Look | Modern dark theme, data/AI accent color, light/dark toggle |
| Photo | Initials "KK" placeholder avatar; swap later |

## Site structure (single page, anchored nav)
1. **Hero** — name, title, one‑line humorous tagline, CTAs: "Hire me", "Download CV", "See my work".
2. **Start with WHY** — Golden Circle: WHY (draft), HOW (test → find → understand → fix → retest → validate; grounded, no hallucinations), WHAT (BI, data pipelines, AI agents).
3. **Impact in numbers** (public‑safe, from CV): 400+ Power BI reports · 96%+ on‑time · 4 regions (WE, CEMA, LATAM, US) · 10+ enablement sessions · reporting 2 days → 4 hours · ~70% monthly reporting automated.
4. **Journey timeline** — Sohag University (Accounting, 85.86% honors) → Accountant, El‑Toqa → Master of Business Analytics, USM Malaysia (GPA 3.35) → Business Analyst, El‑Toqa (first BI system, 6 functions) → Power BI Developer, Microsoft via Apeiron (2024–) → Data & AI Engineer (AI agents, knowledge bases).
5. **Featured AI & Data projects** (cards): Atlas Support Agent · Altra (Dr. Migrate) Knowledge Base + Word→JSON→Dataverse ingestion pipeline · Escalation lifecycle redesign · Case management & saved cases · Agent QA framework · Requests Tracker & Feedback Portal · Atlas Insights Agent (design) · Power BI assessment reporting. Each: problem → what I did → stack.
6. **BI case study** — Sales, inventory, receiving & financial monthly/annual dashboards (Power BI + Excel) with screenshot placeholders.
7. **Academic & research projects** — Sentiment analysis Uber vs Lyft (RapidMiner, Twitter data) · ML models comparison (Decision Tree, KNN) + paper on supervised ML · Blockchain in supply chain (team leader) · Corporate environmental impact (Tableau) · Exchange‑rate insurance in Egypt (FinTech) · Python password generator · Commuting safety hazard mapping. Group PDFs are **not uploaded** because they contain classmates' emails/phone numbers — summaries only.
8. **Toolbox** — Power BI (DAX, Power Query, Service), SQL, Python, R, Power Automate, Dataverse, Copilot Studio, SharePoint, Tableau, RapidMiner, IBM SPSS/Cognos, Excel.
9. **Certifications** — IBM BI Analyst & Predictive Analytics Modeler mastery awards, USM Power BI in Finance, 365 Data Science (Data Strategy, Data Literacy, Intro to Data Science, Power BI reports, Data Viz, Statistics), DataCamp Python, Coursera Data Everywhere, Database Fundamentals. Certificate PDFs copied into `assets/certificates/` (her own documents). Bachelor's certificate/transcript and Master's certificate photos **not published** (personal documents).
10. **Where I'm heading (goals)** — draft: agentic AI systems, PMI‑PBA, next certifications, freelance launch. Marked for her to edit.
11. **Fun side** — "bugs I've survived", 4 languages (Arabic, English, Malay, French‑beginner), volunteering (YLY HR, official speaker), Canva 50‑design badge.
12. **Work with me** — services: Power BI dashboards, AI agents (Copilot Studio), data/knowledge pipelines, reporting automation.
13. **Contact** — email, LinkedIn, GitHub, phone.

## Technical notes
- Files: `index.html`, `css/style.css`, `js/main.js`, `assets/` (cv, certificates, img placeholders), `README.md` (with step‑by‑step: create GitHub account, create repos, upload, enable Pages, where to swap photo/screenshots/username).
- Responsive, accessible (semantic HTML, alt text, contrast, keyboard nav, `prefers-reduced-motion`), SEO + Open Graph meta, theme saved in `localStorage`, no external JS dependencies.
- CV download: interim = Power BI Developer CV PDF; replace with a "Data & AI Engineer" CV later.
- Verify by previewing `index.html` in the in‑app Browser canvas (file://), both themes and narrow width.

## Open items for Khadija (listed in README)
GitHub username, profile photo, anonymized dashboard screenshots, updated CV, edit WHY & goals, confirm AI‑role start date (CV says 2025, project files start mid‑2026).
