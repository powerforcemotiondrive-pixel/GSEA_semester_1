> [!CAUTION]
> **LOCAL V2 SANDBOX ONLY — DO NOT PUSH TO GITHUB OR TOUCH PRODUCTION FOLDERS**
> This copy lives in `/Users/philparris/Documents/ENAC_V2/` with all `.git` metadata stripped.
> Never initialize Git, never push to GitHub, and never modify `/Users/philparris/Documents/GSEA_*` from this sandbox.

# ENAC GSEA English Semester 1 — AI Agent Guidelines & Architecture Rules

This repository houses the official **Semester 1 English Learning Portal and SCORM 1.2 Package** for ENAC (École Nationale de l'Aviation Civile). It serves as both the live learning interface for students and a reusable template platform for future cohorts and semesters.

---

## 1. System Architecture & Invariant Rules (Permanent)

These rules apply across all cohorts and must be strictly maintained during any modification or refactoring:

### A. SCORM 1.2 Strict Offline Self-Containment
- **Zero External Dependencies**: The package must run completely offline within LMS environments (ENAC Moodle / eCampus). Do not use external CDNs for scripts, fonts, icons, or stylesheets.
- **Asset Indexing**: All distributed assets (HTML, compiled CSS, local scripts, local images, audio, PDFs) must be tracked in `imsmanifest.xml`.
- **Packaging Integrity**: Every file listed in `imsmanifest.xml` must exist on disk. Use `npm run package` to automatically compile minified CSS, validate all manifest assets, and bundle `dist/GSEA_Semester_1_SCORM.zip`.

### B. Dual-File Admin Hub Synchronization
Course administration (student lists, teacher assignments, weekly schedules, and Formative Evaluation rotas) exists in **two interfaces**:
1. **Inline Admin Workspace**: Embedded in `index.html` (triggered via Card 07 inside `.content-panel`).
2. **Standalone Admin Portal**: Located in `admin.html`.

> **CRITICAL RULE**: Whenever changes are made to timetables, session dates, room allocations, student pairings, or teacher assignments, both `index.html` and `admin.html` **must** be updated simultaneously to maintain complete parity.

### C. Build & Deployment Runbook
- **Source Architecture**:
  - The human-editable code lives cleanly in modular source files under `src/`:
    - `src/template.html`: Base application HTML shell
    - `src/js/01-scorm-engine.js`: SCORM 1.2 runtime API
    - `src/js/02-config.js`: Course & program configuration
    - `src/js/03-core-deck.js`: Navigation, deck state, themes, and audio controllers
    - `src/js/04-templates-dispatcher.js`: Lesson content & activity instruction dispatcher
    - `src/js/05a-templates-at1.js`: Module 1 Aeronautical/Technical English lesson content (AT Sessions 1–4)
    - `src/js/05b-templates-ag1.js`: Module 1 General English lesson content (AG Sessions 1–4)
    - `src/js/06-templates-ag2.js`: Module 2 General English lesson content
    - `src/js/07-templates-ag3.js`: Module 3 General English lesson content
    - `src/js/08-templates-aas2.js`: Module 2 Aeronautical English lesson content
    - `src/js/08b-templates-aas3.js`: Module 3 Aeronautical English lesson content
    - `src/js/09-templates-materials-ddrs.js`: Vocabulary revision, study materials, TOEIC, and DDRS tabs
    - `src/js/10-fe-guidelines.js`: Formative evaluation guidelines, rubrics, and criteria
    - `src/js/11-admin-hub.js`: Promotion rosters, timetables, rota schedules, and immersion hub
    - `src/js/12-footer-init.js`: Interactive quiz handlers and DOMContentLoaded initialization
- **Build & Package (Mandatory SCORM + `.iso` + `.dmg` Rebuild)**:
  - **CRITICAL RULE**: Every time code, content, or assets are updated, the `.iso` (`GSEA_Semester_X_Offline.iso`) and `.dmg` (`GSEA_Semester_X_Mac.dmg`) offline disk images **must** be rebuilt alongside the SCORM `.zip` package.
  - `npm run build`: Compiles `src/` modules into `index.html` and builds minified CSS.
  - `npm run package`:
  ```bash
  npm run package
  ```
  *(Automatically runs `package-scorm.js` AND `package-iso.js`: compiles `src/` into `index.html`, compiles Tailwind CSS v4 minified, validates manifest integrity, outputs the SCORM `.zip`, and rebuilds both the `.iso` and `.dmg` offline installers).*
  - `npm run package:iso`: Rebuilds the `.iso` and `.dmg` offline installers standalone.
- **Release Versioning**:
  - Main production code lives on branch `main`.
  - Production releases are tagged with `v1.2.0-live` (or semantic version increments) and pushed with:
    ```bash
    git push origin main --force --tags
    ```

### D. Mandatory Pre-Implementation Response & Approval Gate
- **No Direct Changes Without Prior Response**: ALL questions, requests, or suggested modifications from the user require a thorough review, report, and recommendation from the AI assistant **BEFORE** implementing any changes.
- **Proceed / Ignore Prompt**: Every proposal or review must conclude with an explicit prompt asking the user whether to **proceed or ignore/adjust** (e.g. *"Please let me know if you would like me to proceed with these changes, or ignore/adjust."*).
- **Explicit Confirmation Required**: The assistant must wait for explicit approval (such as *"Proceed"*, *"Approved"*, the author shorthand code **`PX`**, or further instructions) before modifying any codebase files.
- **Tiered On-Demand Detail Protocol (Default Ultra-Concise)**:
  - **Level 1 (Default — Ultra-Concise)**: Default to brief, 1–3 line confirmations for routine actions, builds, backups, or approvals (e.g. *"Completed for S1, S2, and S3."* or *"Proposal ready for S1, S2, S3. Ready to proceed?"*). Omit large markdown tables, diff logs, and repetitive file lists unless requested.
  - **Level 2 ("More detail" / "Expand" / "Detail")**: When requested, expand with exact file paths, size metrics, key differences, and summary tables.
  - **Level 3 ("Full detail" / "Deep dive")**: Full technical breakdowns, line diffs, architectural analyses, and test logs.
  - **Explicit User Directives**: Strictly follow user directives requesting custom detail levels (e.g. *"brief"*, *"summary only"*, *"detailed"*).

### E. Automated Project Backups (`backup1`–`backup3`, `backupt`, `backupg`, `backupl`, `backups` & `backup all`)
- **`backup1` Trigger**: Whenever the user sends `backup1`, the assistant immediately runs `npm run backup1` (or `node scripts/backup.js semester1`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_semester_1/` and confirms the file path and archive size.
- **`backup2` Trigger**: Whenever the user sends `backup2`, the assistant immediately runs `npm run backup2` (or `node scripts/backup.js semester2`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_semester_2/` and confirms the file path and archive size.
- **`backup3` Trigger**: Whenever the user sends `backup3`, the assistant immediately runs `npm run backup3` (or `node scripts/backup.js semester3`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_semester_3/` and confirms the file path and archive size.
- **`backupt` / `backup teachers` Trigger**: Whenever the user sends `backupt` or `backup teachers`, the assistant immediately runs `npm run backupt` (or `node scripts/backup.js teachers`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_teachers/` and confirms the file path and archive size.
- **`backupg` / `backup global` Trigger**: Whenever the user sends `backupg` or `backup global`, the assistant immediately runs `npm run backupg` (or `node scripts/backup.js global`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_global/` and confirms the file path and archive size.
- **`backupl` / `backup lexis` Trigger**: Whenever the user sends `backupl` or `backup lexis`, the assistant immediately runs `npm run backupl` (or `node scripts/backup.js lexis`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_aero_lexis/` and confirms the file path and archive size.
- **`backups` / `backup studio` Trigger**: Whenever the user sends `backups` or `backup studio`, the assistant immediately runs `npm run backups` (or `node scripts/backup.js studio`) to bundle a full dated archive into `/Users/philparris/Documents/moodle_backups/GSEA_studio/` and confirms the file path and archive size.
- **`backup all` Trigger**: Whenever the user sends `backup all`, the assistant immediately runs `npm run backup:all` (or `node scripts/backup.js all`) to bundle dated archives across all seven active hubs (`GSEA_semester_1`, `GSEA_semester_2`, `GSEA_semester_3`, `GSEA_teachers`, `GSEA_Global`, `GSEA_aero_lexis`, and `GSEA_studio`) and confirms their file paths and sizes.
- **Archive Convention**: Archives are named `GSEA_<Project>_backup_YYYY-MM-DD_HHhMM.zip` (e.g. `GSEA_Semester_1_backup_YYYY-MM-DD_HHhMM.zip`, `GSEA_Teachers_backup_...`, `GSEA_Global_backup_...`, `GSEA_Aero_Lexis_backup_...`, `GSEA_Studio_backup_...`), containing the full project source and compiled assets while omitting `node_modules`, `.git`, `dist`, and binary disk images/archives.

### E2. Sandbox Safe-Testing Protocol (`sandbox` Trigger)
- **`sandbox <idea>` Trigger**: Exploratory visual, colour, layout, and cross-hub navigation experiments must NEVER modify live hub production files, `index.html`, or SCORM/ISO/DMG packages.
  - Visual, theme, and cross-hub navigation experiments are implemented strictly in `GSEA_Global/moodle-preview.html` (excluded from `imsmanifest.xml`) and pushed only to `GSEA_global` for safe live review at `https://powerforcemotiondrive-pixel.github.io/GSEA_global/moodle-preview.html`.
  - Deep single-hub content or logic experiments are staged on a standalone preview file or local Git branch, leaving `main` untouched.
- **Promotion Gate**: Only after explicit user review and approval (`PX` / *"apply to live"*) are approved changes ported into the real hub source files, rebuilt (`npm run package`), and pushed.

### F. Cross-Project Rule, Feature & Tooling Synchronization (Quad-Project Invariant)
- **Mandatory Quad-Project Propagation**: Whenever an architectural rule, governance guideline, operational command (e.g. `backup1`–`backup3`, `backupt`, `backup all`), utility script, **shared platform feature, portfolio enhancement, or UI workflow improvement** is created or updated in any semester or the Teachers Hub, the assistant MUST automatically evaluate and synchronize that improvement across all four repositories (`GSEA_semester_1`, `GSEA_semester_2`, `GSEA_semester_3`, and `GSEA_teachers`) within the same session (omitting only content that is strictly semester-specific, such as module lesson topics).

### G. Automatic Atomic Commit & Push Protocol
- **Single-Step Remote Synchronization**: Whenever the user instructs the assistant to `"Commit"` or `"Commit changes"`, the assistant MUST automatically execute **both** `git commit` AND `git push origin main` together in one seamless step, ensuring GitHub and GitHub Pages stay continuously synchronized with local progress.

### H. Student Privacy, Pseudonymization & Offline Moodle Packaging Protocol
- **Strict Codebase Anonymity**: The Git codebase (`src/`, `admin.html`, `index.html`) must NEVER contain real student names or PII. All student rosters and FE evaluation rotas must use anonymous identifiers (`GRPA001`–`GRPA010`, `GRPB001`–`GRPB009`).
- **Zero Student PII in AI Chat**: Real student names must NEVER be entered, printed, or output in the AI chat conversation or prompt history. All conversational responses, tables, summaries, logs, and examples must strictly and exclusively use anonymous student identifiers (`GRPA001`–`GRPB009`). Real student identities reside exclusively within local `students.private.json` files on the instructor's local machine for offline client-side package injection.
- **Private Mapping Security**: Real student names are stored exclusively in the local file `students.private.json`, which is permanently listed in `.gitignore` and must never be committed to Git. A placeholder template `students.private.example.json` is tracked by Git for onboarding.
- **Dual Packaging Pipelines**:
  1. `npm run package`: Generates `dist/GSEA_Semester_X_SCORM.zip` with 100% anonymous identifiers (safe for Git, GitHub Pages, and AI cloud pair-programming).
  2. `npm run package:moodle`: Automatically injects real student names from `students.private.json` strictly into the output zip `dist/GSEA_Semester_X_SCORM_MOODLE.zip` for direct upload to ENAC Moodle / eCampus, leaving working directory files completely anonymous.

### I. Plain English & Global B2 Accessibility (Zero Pedagogical or Academic Jargon)
- **Language Lessons, Not Technical Instruction**: All sessions are communicative, spoken English lessons designed to build confidence, practical fluency, and real-world conversation skills. They are NOT theoretical linguistics lectures, teacher-training courses, or technical instruction sessions.
- **Universal B2 Understandability**: All instructions—both student-facing worksheets and teacher notes—must use clear, simple, plain English easily understood by any B2 learner worldwide.
- **Strictly Forbidden Academic / Linguistic Jargon**:
  - Never use pedagogical meta-labels or academic jargon such as: `"scaffolding phrases"`, `"pedagogical scaffolding"`, `"discourse markers"`, `"syntactic complexity"`, `"prepositional dependency"`, `"distractor patterns"`, `"subject-auxiliary inversion"`, `"concessive signposts"`, or `"opinion signposts"`.
  - Always replace with direct, human-friendly terms: `"Useful phrases"`, `"Useful storytelling words"`, `"Example story"`, `"Key phrases for expressing opinions"`, `"Connecting words"`, `"Sentence patterns"`.
- **Simple, Actionable Steps**: Keep all task instructions concise, direct, and focused on spoken communication, peer interaction, and listening.
- **Strict Prohibition of the Term 'Faculty'**:
  - Never use the word `"faculty"` across any UI labels, headings, cards, badges, documentation, teacher portals, student worksheets, or prompt responses.
  - Always use clear, plain, human-friendly terms instead: `"Teachers"`, `"Teaching Team"`, `"Teaching Staff"`, `"Teacher Notes"`, `"Teaching Notes"`, or `"Course Administration"`.

### J. Invisible Copyright & Cryptographic Authorship Integrity
- **Moral Rights & Authorship**: All materials are protected under French Intellectual Property law (Articles L.111-1 & L.121-1 CPI) with author attribution to **Phil PARRIS**.
- **100% Invisible On Screen**: No visible copyright notices or disclaimers clutter student or faculty UI. All protections reside under the hood via `<meta>` tags, HTML comment blocks, frozen JavaScript tokens (`window.__GSEA_PROGRAMME_AUTH`), root `COPYRIGHT.md`, and cryptographic `CHECKSUMS.sha256`.
- **INPI e-Soleau Archival Tool**: Run `npm run package:esoleau` to bundle the complete human-editable source tree into `dist/GSEA_Semester_X_INPI_eSoleau_YYYY-MM-DD.zip` for instant certified timestamping (*date certaine*) on [inpi.fr](https://www.inpi.fr).

### K. `Promo Admin` & `Semester X Update` Rapid Cohort & Faculty Configuration Protocol
- **`Semester X Update` Trigger (`PROMO_SETUP.private.md` — Auto-Repackage + Auto-Commit & Push)**: Whenever the user edits `PROMO_SETUP.private.md` and sends `Semester 1 Update`, `Semester 2 Update`, or `Semester 3 Update`, the assistant immediately:
  1. Runs `npm run promo:update` (`node scripts/update-promo.js && npm run package && npm run package:moodle`), which reads `PROMO_SETUP.private.md`, pulls live session titles from `src/js/02-config.js`, updates `students.private.json`, updates the bounded `ADMIN_PROMO_CONFIG` blocks in `src/js/11-admin-hub.js` and `admin.html`, updates `portfolio.html`, and rebuilds all 4 packages (`SCORM.zip`, `SCORM_MOODLE.zip`, `.iso`, `.dmg`).
  2. Automatically executes `git commit` AND `git push origin main` in the same step so the anonymized updates are immediately synchronized to GitHub.
- **Inline Trigger Shorthand (`Promo Admin`)**: Whenever the user sends a `Promo Admin` instruction (e.g., `Promo Admin: Promotion GSEA25A, Semester 3, Groups 3, A - 10 B - 10 C - 10, Teachers AG 0 AT 3 [optional teacher names]`), the assistant automatically updates all cohort, group, student roster, and faculty structures across the entire project.
- **Permanent Semester Track Invariants (Never Changes)**:
  - **Semester 1**: Always **AG** + **AT** (`LV101E` & `LV121E`)
  - **Semester 2**: Always **AG** + **AAS** (`LV102E` & `LV122E`)
  - **Semester 3**: Always **AT** only (`LV125E`, `AG` disabled) — **CRITICAL TERMINOLOGY RULE**: Never use `"Aeronautical English"` in Semester 3; always use **`Technical English`** or **`AT`**.
  - **Semester 4**: Always **AP** only (`AG` disabled)
- **Group Scaling (1 to 4 Groups Max: `A`, `B`, `C`, `D`)**:
  - Supports up to 4 groups (`Group A`, `Group B`, `Group C`, `Group D`).
  - Automatically generates anonymous student IDs (`GRPA001`–`GRPA0XX`, `GRPB001`–`GRPB0XX`, `GRPC001`–`GRPC0XX`, `GRPD001`–`GRPD0XX`), calculates total promotion headcount, and computes the FE pair/trio slot mix per group.
- **Teacher Assignments (`Teachers`)**:
  - Parses teacher counts per track (e.g., `Teachers AG 0 AT 3` or `Teachers AG 2 AT 2`) and optional teacher names per group (`A`, `B`, `C`, `D`).
  - If teacher names are omitted, defaults to clean placeholders (`Teacher A (TBC)`, `Teacher B (TBC)`, `Teacher C (TBC)`, `Teacher D (TBC)`).
  - If a track has `0` teachers (e.g., `AG 0` in Semester 3 or 4), its faculty card is omitted from the Class Groups & Teachers page.
- **Files Synchronized Automatically**:
  1. `src/template.html` (Flight Deck HUD callsign badge)
  2. `src/js/02-config.js` & `src/js/03-core-deck.js` (Admin card tag, description, and dock title)
  3. `src/js/11-admin-hub.js` (In-Deck Admin Hub: overview, faculty cards, and student group tables)
  4. `admin.html` (Standalone Admin Portal: overview, faculty cards, and student group tables)
  5. `portfolio.html` & `students.private.example.json` (Student `<optgroup>` selectors and private mapping template)
  6. Runs `npm run package` to rebuild `index.html`, `output.css`, the SCORM `.zip`, `.iso`, and `.dmg`.

### L. Calendar & Deck Session Title Parity Invariant (Cross-Semester Permanent Rule)
- **1:1 Strict Title Parity**: The lesson titles displayed in the weekly course calendar (`ADMIN_CALENDAR_SCHEDULES` in both `src/js/11-admin-hub.js` and `admin.html`) must **strictly mirror and maintain 1:1 parity** with the session titles and class titles in each deck card (`src/js/02-config.js`, `data/course-data.js`, and the digital worksheets).
- **Mandatory Dual-File Synchronization**: Whenever a session title is modified, refined, or retitled in any deck card, the corresponding calendar entries in both `src/js/11-admin-hub.js` and `admin.html` **must** be updated concurrently to match exactly.

### M. `Semester X Portfolio Summary` & `Semester X Dual Portfolio Update` Automated Cohort Insights Protocol
- **Dual-Portal Update Trigger (`Semester 1 Dual Portfolio Update`)**: Whenever the user sends `Semester 1 Dual Portfolio Update` (or `Semester 1 Full Portfolio Update` / `Dual Portfolio Update S1`, with a CSV attached or pasted), the assistant:
  1. Writes the raw CSV into BOTH `GSEA_semester_1/data/portfolio-latest.csv` AND `GSEA_teachers/data/portfolio-s1-latest.csv` (both strictly git-ignored).
  2. In `GSEA_semester_1`: Runs `npm run portfolio:summary` (`node scripts/update-portfolio-summary.js && npm run package && npm run package:moodle`), updating Card 08/09, rebuilding all 4 packages (`SCORM.zip`, `SCORM_MOODLE.zip`, `.iso`, `.dmg`), and executing `git commit && git push origin main`.
  3. In `GSEA_teachers`: Runs `npm run portfolio:s1` (`node scripts/update-portfolio.js 1 && npm run package`), updating `index.html` reflection matrix, rebuilding all 3 packages (`SCORM.zip`, `.iso`, `.dmg`), and executing `git commit && git push origin main`.
  4. Confirms both repositories updated and synchronized live to GitHub in a single consolidated report.
- **Single Deck Trigger (`Semester 1 Portfolio Summary`)**: Whenever the user sends `Semester 1 Portfolio Summary` (with a CSV or spreadsheet attached or pasted), the assistant:
  1. Writes the raw CSV into `data/portfolio-latest.csv` (which is permanently listed in `.gitignore` to protect student security codes and PII).
  2. Runs `npm run portfolio:summary` (`node scripts/update-portfolio-summary.js && npm run package && npm run package:moodle`), which extracts top keywords, grammar pitfalls, student reflections, and FE readiness scores, updates `data/portfolio-summary-s1.json`, synchronizes `PORTFOLIO_SUMMARY_DATA` in `src/js/11-admin-hub.js`, and rebuilds all packages (`SCORM.zip`, `SCORM_MOODLE.zip`, `.iso`, `.dmg`).
  3. Automatically executes `git commit` AND `git push origin main` in the same step.
- **Cumulative Whole-Semester Insights & Authentic Peer Voices Protocol**:
  - The Portfolio Summary tab must **represent cumulative learning across the entire semester** (spanning Module 1, Module 2, and Module 3) rather than discarding earlier foundations when new sessions begin.
  - **Usability & Structure**: Rich, well-spaced modular digest that remains clear and skimmable across both mobile and desktop.
  - **Top Buzzwords**: Up to **12 to 16 top terms across the semester** (~4 to 5 core terms per module/topic across both tracks), prioritizing high-frequency consensus terms with clear, 1-sentence operational definitions.
  - **Grammar & Pronunciation Traps**: Up to **5 to 6 high-frequency spoken traps or golden rules**, covering pronunciation phonetics, countable/uncountable nouns, syntax, and operational distinctions, formatted with punchy ❌ Wrong vs ✅ Right comparisons.
  - **Cohort Reflections**: Up to **3 key strengths**, **3 growth areas**, and **1 actionable FE advice bullet point**.
  - **Authentic Cohort Voices (Verbatim Quotes)**: Include **2 to 4 authentic, anonymized verbatim student quotes** directly excerpted from student portfolio reflections, highlighting real classroom breakthroughs, speaking anxieties, or independent study strategies. Quotes must NEVER contain student names, real identifiers, or security codes.
  - **Track Tagging**: Every buzzword, grammar trap, and verbatim quote must carry a clean track tag (`track: "at"`, `track: "ag"`, or `track: "all"`) to power the mobile-optimized 3-way segmented filter bar (`🌐 All` • `✈️ AT` • `🗣️ AG`).

### N. Photography Visuals Integrity & Image Asset Protection Invariant
- **Protected Master Photography Assets**: All card visuals, especially `images/fe_progress_check.jpg` (Card 05 Formative Evaluation seminar photo) and `images/semester_objectives.jpg` (Card 08 Student Guide & Objectives classroom photo), are **permanent, high-resolution photography assets**.
- **Strictly Forbidden Optimization Downgrades**: Never delete, compress down to flat clipart, or swap `.jpg` photo assets with legacy flat `.png` icons (`fe_progress_check.png`, `semester_objectives.png`) under the guise of build size reduction or package optimization. The legacy `.png` clipart files are purged from the repository and must never be reintroduced.

### O. `Media Update` Automated Weekly Curation Protocol (Media Update)
- **Weekly Media Curation Trigger (`Media Update`)**: Whenever the user sends `Media Update` (with a CSV attached, pasted in chat, or written to `data/media-latest.csv`):
  1. Ingest `data/media-latest.csv` containing:
     - 1 Up Next notice/statement (headline, week tag, teaching note).
     - 2 BBC article links (Aviation Safety / AT and Tourism & Leisure / AG, with title, summary, link).
     - 3 IMDb film recommendations (General Culture & Cinema: title, country/genre tag, credits, synopsis, link).
  2. Parse and synchronize the dynamic media blocks bounded by `<!-- MEDIA_UPDATE_START -->` and `<!-- MEDIA_UPDATE_END -->` in `GSEA_teachers/index.html` (via `npm run media:update` or `node scripts/update-media.js`).
  3. Rebuild minified Tailwind CSS and all 3 distribution packages (`dist/GSEA_Teachers_SCORM.zip`, `.iso`, `.dmg`).
  4. Automatically execute `git commit` AND `git push origin main` in the same step.
- **General Culture Focus**: Film recommendations are curated for broad cultural perspective, creative storytelling, and critical reflection beyond language boundaries, and are not restricted to English-language cinema.
- **Privacy & Clean Code Invariants**: Raw `data/*.csv` files remain in `.gitignore`. Example template is tracked at `data/media-latest.example.csv`. Prohibited term `"faculty"` must never appear in generated copy or UI.

### P. Session Objectives & Lesson Plan Title Invariant (Quad-Project Permanent Invariant)
- **Objectives Title Syntax**: All session objectives titles must follow the strict format:
  `Session X Objectives - [Topic Title]`
  *(Never use trailing suffix `Session X - [Topic] Objectives`).*
- **Lesson Plan Title Syntax**: All session lesson plan titles must follow:
  `Session X Lesson Plan - [Topic Title] (2 Hours)` or `Session X Lesson Plan (2 Hours)`.
- **Tri-Project Consistency**: This rule applies permanently across `GSEA_semester_1`, `GSEA_semester_2`, and `GSEA_semester_3`.

### Q. Teacher Autonomy & Zero Classroom Timings Invariant (Quad-Project Permanent Invariant)
- **Zero Classroom Minute Breakdowns**: All lesson plans, student worksheets, activities, and teacher facilitation notes must strictly omit rigid minute breakdowns and timestamps (e.g., never include `00–25`, `25–50`, `(20 mins)`, `(30 mins)`, `(45 mins)`).
- **Pedagogical Stage Progression (`Part 1`–`Part 4` / `Step 1`–`Step 4`)**: All activities must be organized by clean, sequential pedagogical stages (e.g., `Part 1`, `Part 2`, `Part 3`, `Part 4` or `Step 1`, `Step 2`).
- **Complete Teacher Pacing Autonomy**: Pacing, dwell time, and discussion depth are determined entirely by the classroom teacher based on real-time classroom dynamics, student speaking confidence, and communicative flow.
- **Plain English Non-Technical Instructions**: All instructions for students and teachers must use clear, accessible, non-technical B2 English (e.g., `"Teacher Tips & Speaking Prompts"` instead of `"Timing Cues"` or pedagogical jargon per Rule 1.I).
- **Session Block Title Retention**: Per Rule 1.P, the top-level lesson plan title retains its standard university schedule block designation (e.g., `Session X Lesson Plan - [Topic Title] (2 Hours)`), while all internal activity timings are strictly omitted.


### S. Automated Link Verification & In-Deck Full-Text Article Reader Invariant (Quad-Project Permanent Invariant)
- **Zero Broken Links Guarantee (`npm run verify:links`)**: Every external link included in `data/course-data.js` (under `materials.articles` or `materials.resources` / `portals`) must be verified via the automated link checking script `scripts/verify-links.js` before release. Broken URLs, 404s, or endpoints triggering crawler blocks must be updated to verified canonical endpoints.
- **In-Deck Full-Text Article Reader (`window.openArticleReader`)**: To preserve SCORM 1.2 strict offline self-containment (Rule 1.A) and guarantee that students never encounter external 404s, login paywalls, or offline connection errors during class, clicking `Read Article →` on any technical article card opens an in-deck reading modal directly inside the portal. The modal displays the complete B1/B2 article text, operational takeaways, and spoken technical vocabulary in context, while providing a clean secondary link to the official external source.
- **Polymorphic Property Fallbacks**: All article renderers must safely handle both naming conventions (`heading || title`, `snippet || summary || desc`, `url || link`) to ensure zero `undefined` values appear on screen.
- **Automated Validation Invariant**: Running `npm run verify:links` is part of the standard pre-flight packaging checklist across all three semesters (`GSEA_semester_1`, `GSEA_semester_2`, and `GSEA_semester_3`).

### R. 100% Paperless Digital-First Architecture & Zero Printable Materials Invariant (Quad-Project Permanent Invariant)
- **Zero Physical Printouts**: No lesson plan, student worksheet, role-play activity, teacher facilitation note, or evaluation rubric may ever require, instruct, or rely on printed paper or physical photocopying.
- **100% Screen-Based Interactive Design**: All student handouts, role cards, barrier games, answer keys, teacher notes, and reflection tools must exist exclusively as responsive, interactive on-screen UI components (tab switchers, revealable answers, interactive barrier cards, and local auto-saving notes).
- **Zero 'Print to Teach' Dependencies**: Even when source training materials contain sections labeled *"Part 1: Student Handout"* or *"Part 2: Teacher Answer Keys"*, these must always be converted into fully interactive, on-screen browser experiences. Teachers arrive in the classroom with their laptop or tablet, students use their laptops or tablets, and all tasks are executed digitally on screen with zero paper waste.

### T. Automated Session Audit & A4 PDF Worksheet Setup Protocol (Audit S... / Audit Semester ...)
- **Universal Audit Command (`npm run audit -- "..."` or Natural Chat)**: Whenever the user sends an audit command (e.g., `Audit S1 AG M1 Ss 3`, `Audit Semester 1 Mod 1 AG Ss 3`, `Audit S3 AT M1 S5`), the assistant executes `node scripts/audit-session.js` across the target session.
- **Unified 3-Surface Audit Scope**: The audit engine evaluates the full pedagogical footprint of each session across all three instructional surfaces:
  1. *Overview & Structured Lesson Plan*: Analyzes `sessionObj.lessonPlan` (summary, 4-stage progression `Part 1`–`Part 4`, learning outcomes, teacher facilitation tips).
  2. *In-Deck Digital Worksheet*: Analyzes `sessionObj.lessonContent` (entry questions, interactive dossiers/exhibits, communicative drills, decision tables, active-listening checklists, consolidation quizzes).
  3. *Full 7-Page A4 PDF Lesson Document*: Extracts and scans the full text of `docs/GSEA_S[X]_M[X]_[TRACK]_S[X]_Lesson_Worksheet.pdf` via native macOS `PDFKit` (`doc.string.js`) covering vocabulary tables, reading texts, role-play cards, peer observer checklists, grammar clinic drills, and spoken self-assessment.
- **Mandatory Quality Checks**:
  1. *Thematic Relevance & Subject Drift*: Ensures 100% topical coherence between session key terms and classroom exercises.
  2. *2-Hour Classroom Sufficiency Gauge (Holistic Scope)*: Evaluates the pedagogical structure across 6 core communicative stages (`🟢 Optimal`, `🟡 Light`, or `🔴 Deficient`), pooling substance across the overview lesson plan, digital deck activities, and the 7-page PDF student handout.
  3. *1:1 Title Parity & Schema (Rules 1.L & 1.P)*: Verifies exact session title alignment across course data, admin hub, and standalone admin portal.
  4. *Zero Academic Jargon & Prohibited Lexicon (Rule 1.I)*: Scans unified corpus (deck, overview lesson plan, and 7-page PDF) for prohibited pedagogical meta-labels and enforces strict prohibition of the term `"faculty"`.
  5. *Classroom Timings & Teacher Autonomy (Rule 1.Q)*: Detects and removes rigid minute breakdowns and timer emojis across the unified corpus (deck, overview lesson plan, and 7-page PDF).
  6. *Pairwork Viability & Student B Peer Checklist*: Ensures active listening checklists exist for speaking simulations across both deck and PDF.
  7. *Digital Worksheet & Action Bar Button Invariant*: Confirms local storage textareas (`window.saveLessonNote`), and strictly enforces the canonical action bar PDF button styling:
     - Class: `inline-flex items-center justify-center gap-1.5 px-3 py-1.5 rounded-none text-xs font-semibold text-white bg-[#009FE3] hover:bg-[#0284c7] transition-colors cursor-pointer w-fit shrink-0`
     - Label: `<span>Lesson Worksheet (PDF)</span>`
     - Trailing arrow: `<span aria-hidden="true">&rarr;</span>`
     - Link targets: `target="_blank" rel="noopener noreferrer"` (without `download` attribute).
     - Strict Invariant: Any deviation in color, label text, or missing trailing arrow fails the audit automatically.
  8. *7-Page A4 PDF Lesson Worksheet Status*: Enforces the exact 7-page A4 PDF invariant (`docs/GSEA_S[X]_M[X]_[TRACK]_S[X]_Lesson_Worksheet.pdf`), verified via native macOS PDFKit (`doc.pageCount === 7`), extracts full page text for content analysis, and verifies tracking in `imsmanifest.xml`.
  9. *Active Student Worksheet & Visual Element Invariant*: Enforces that every visual referenced in exercise prompts (e.g. diagrams, blueprints, planforms) physically exists in the rendered HTML template as an `<svg>` or `<img>` element. Gap-fill exercises must provide numbered blank lines for active student write-in practice rather than pre-printed answers, prompt cards must use block display (`display: block`) to prevent line collisions, and PDF Part headings must strictly mirror the online deck sequence (Part 1 to Part 6).
- **Tri-Project Invariant Synchronization**: The audit engine and command runbook are synchronized permanently across `GSEA_semester_1`, `GSEA_semester_2`, and `GSEA_semester_3`.

### U. GSEA / TSEEAC Professional Identity & Non-Engineer Invariant (Quad-Project Permanent Invariant)
- **Strict Prohibition of the Term 'Engineer' for GSEA / TSEEAC**: GSEA students are preparing for careers as civil aviation technical officers (*Technicien Supérieur des Études et de l'Exploitation de l'Aviation Civile* • TSEEAC), aerodrome inspectors, safety officers, and operational specialists. Never refer to GSEA / TSEEAC students, graduates, cohorts, or role-play participants as "engineers" (which is the separate IENAC track).
- **Approved Professional Designations**: Always use accurate civil aviation operational terminology: `"as future GSEA graduates / TSEEAC professionals"`, `"civil aviation specialists"`, `"technical officers"`, `"aerodrome operations officers"`, `"aviation safety specialists"`, `"safety investigators"`, `"aviation professionals"`, or `"students"`. Never use `"as future graduates in aerodrome engineering"`, `"engineers"`, or `"future engineering career"`.
- **Engineering Works vs. People**: Technical airfield infrastructure (e.g., civil engineering works, concrete repairs, drainage culverts, runway resurfacing) may describe physical works or external contractors, but all aerodrome personnel, inspectors, and students must strictly use the approved non-engineer designations.

### V. Context-Anchored Reading & Spoken Language Framing Invariant (Quad-Project Permanent Invariant)
- **Zero Unanchored Technical Trivia**: All diagnostic questions, spot-checks, and reading tasks must draw 100% of their factual answers directly from the accompanying scenario briefing, text extract, or context box. Never ask students or English teachers to recall unanchored legal deadlines (e.g. EU 376/2014 72-hour MOR deadline), mechanical failure thresholds (e.g. 3 mm water depth, shear pin engineering limits), or theoretical models that are not explicitly provided in the reading text.
- **Communicative Spoken Language Formulation Framing**: Questions must not be framed as dry, isolated factual recall quizzes. Every question prompt must provide communicative speaking prompts and target sentence stems (e.g., using modal verbs *"Using 'must be submitted within...'..."*, causal linkers *"Explain using 'in order to protect...'..."*, or comparative markers *"Contrast using 'whereas...'..."*).
- **Self-Check Model Answers Welcomed**: Model answers (`✓ Model Answer: ...`) visible on worksheets or revealable on-screen are encouraged as positive self-assessment and self-check benchmarks and must not be flagged as errors.

### W. Interactive Component & DOM Switcher Integrity Invariant (Quad-Project Permanent Invariant)
- **100% Operational Interactive Components**: Every on-screen interactive control—tab switchers (`window.switchExhibitTab`, `window.switchDossierTab`, `window.switchCapTab`), answer reveals (`window.toggleDiagnosticAnswer`, `window.toggle*Answer`), audio pronunciation helpers (`window.speakWord`), notes clearers (`window.clearLessonNotes`), and PDF print handlers (`window.printLessonContent`)—must be fully implemented with matching DOM element IDs and CSS selectors.
- **Strict Tab Switcher ID & Class Parity**: All tab switcher pane containers must possess their corresponding discriminator class (`.exhibit-pane`, `.dossier-pane`, `.cap-pane`) and exact matching IDs (`exhibit-pane-[id]`, `dossier-pane-[id]`, `cap-pane-[id]`). Automated audits verify that every interactive button has a live, matching target in the rendered DOM.

### X. Global Code Bug Hunter (`Bug Check 1 / 2 / 3` — Tri-Project Invariant)
- **Automated Bug Engine (`scripts/bug-check.js`)**: Executes an automated 8-point deep static and simulated runtime audit across the target semester (or all 3 semesters):
  1. *JS Syntax & AST Validation*: Verifies that 100% of `.js` files in `src/js/`, `data/`, and `scripts/` parse with zero syntax errors.
  2. *Zero Undefined DOM Scan*: Scans rendered HTML outside script tags to guarantee zero literal `undefined`, `NaN`, `[object Object]`, or unreplaced `${...}` tags.
  3. *Onclick & DOM ID Integrity*: Validates all inline `onclick` handler signatures and checks `document.getElementById` targets.
  4. *SCORM Manifest & Asset Integrity*: Confirms that every asset declared in `imsmanifest.xml` physically exists on disk, and verifies critical master photography assets (`enac_logo_white.png`, `fe_progress_check.jpg`, `semester_objectives.jpg`).
  5. *SCORM 1.2 Suspend_Data Bounds*: Tests simulated maximum student progress state against the strict 4,096-character SCORM 1.2 boundary.
  6. *Dual-Admin & Title Parity*: Enforces character-for-character parity between `src/js/11-admin-hub.js` and `admin.html`.
  7. *Jargon, Timings & Privacy Invariants*: Scans for forbidden academic jargon (`Rule 1.I`), the term `"faculty"`, rigid classroom minute breakdowns (`Rule 1.Q`), and guarantees student PII remains strictly git-ignored (`Rule 1.H`).
  8. *LocalStorage Auto-Save Handlers*: Validates student note auto-saving bindings (`saveLessonNote`, `getLessonNote`, `clearLessonNotes`).
- **Trigger Shorthands**:
  - `Bug Check 1` (or `npm run bug1`): Scans `GSEA_semester_1`.
  - `Bug Check 2` (or `npm run bug2`): Scans `GSEA_semester_2`.
  - `Bug Check 3` (or `npm run bug3`): Scans `GSEA_semester_3`.
  - `Bug Check` (or `npm run bug:check`): Scans the active repository.

### Y. Comprehensive Pedagogical & Classroom Reality Audit Protocol (`P Audit ...` — Tri-Project Invariant)
- **Universal Pedagogical Audit Trigger (`P Audit ...`)**: Whenever the user sends an instruction matching `P Audit [Semester X] [Module Y] [Track] [Session Z]` (or shorthand variants like `P Audit S3 M1 Session 5`, `P Audit Semester 1 M1 AG Session 2`, `P Audit Session X`), the assistant executes an in-depth **7-Point Pedagogical & Classroom Reality Audit** focused on communicative language acquisition and cognitive load:
  1. *Core Language Target (The Takeaway English)*: Isolates the primary grammatical pattern, communicative functional phrase, or conversational structure taught. Verifies that the language target is high-yield, transferable, and clearly practiced.
  2. *Cognitive Load & Technical Density Check*: Evaluates the volume of engineering specifications, acronyms, and regulatory text. Flags any technical clutter (e.g., equipment calibration thresholds, complex technical formulas, or multi-page documents) that overwhelms students and hinders English acquisition.
  3. *The 70/30 Communicative Balance*: Ensures that at least 70% of classroom time is dedicated to active student spoken output (pair work, simulations, debates), and no more than 30% to passive reading or teacher presentation.
  4. *Real B1/B2 Spoken Accessibility*: Evaluates whether an average B1/B2 learner can express the ideas spontaneously in their own words using target sentence stems, rather than passively reciting dense pre-scripted model paragraphs.
  5. *Information Gap & Peerwork Viability*: Confirms that speaking activities establish genuine information gaps between partners and include active-listening peer evaluation checklists (e.g., Student B rubric).
  6. *Classroom Flow & 5-Stage Progression*: Verifies a clean communicative pedagogical arc: Warm-Up/Diagnostic → Contextual Hook → Language Clinic Drills → Simulation/Roleplay → Spoken Debrief & Peer Coaching.
  7. *Actionable Simplification & De-Cluttering Recommendations*: Provides concrete proposals to strip non-essential engineering trivia and replace it with accessible, human-scale operational scenarios that boost student speaking confidence.
- **Pre-Implementation Approval Gate (Rule 1.D)**: Concludes with the mandatory prompt asking whether to implement the proposed pedagogical simplifications (`Proceed`, `PX`, or `ignore/adjust`).
- **Tri-Project Consistency**: This protocol is permanently synchronized across `GSEA_semester_1`, `GSEA_semester_2`, and `GSEA_semester_3`.

---

### Z. "Cockpit Clarity" Visual Design & Icon Discipline Invariant (Quad-Project Permanent Invariant)
- **Aviation Cockpit Philosophy ("Quiet by Default, Urgent by Exception")**: The learning and teaching portals are professional aviation courseware interfaces. They must avoid visual fatigue, competing pastel palettes, and decorative clutter.
- **The 60–30–10 Palette Discipline**:
  - **60% Neutral Canvas**: Clean white (`bg-white`) and deep cockpit slate/navy (`bg-[#0f172a]` / `bg-[#1e293b]`).
  - **30% Structure**: Neutral slate grays for borders (`border-slate-200`), text hierarchy (`text-slate-900` / `text-slate-600`), and secondary cards (`bg-slate-50/80 border-slate-200/80`).
  - **10% Brand Accent**: **ENAC Sky Blue** (`#009FE3` / `#0284c7`) serves as the single authoritative brand highlight across all tracks and modules (see `../V2_DESIGN_SYSTEM_RULES.md`).
  - **Functional Semantic Exceptions**: Muted Rose/Red is strictly reserved for genuine emergency incidents or critical errors (e.g., active runway evacuations); Emerald is strictly reserved for live system connectivity/pass indicators. Never introduce arbitrary decorative pastels (random teals, purples, or loud background fills).
- **Icon & Emoji Discipline (Zero Decorative Emojis in Headings)**:
  - Do NOT clutter section titles, card headings, or buttons with decorative multi-color emojis (e.g., never use `📌`, `🎬`, `📁`, `💬`, `🔴`, `⚠️` in titles).
  - Use clean, authoritative typography (e.g., font-mono uppercase eyebrows: `CLASSROOM SPEAKING WARM-UPS`, `CASE 01 • ACTIVE RUNWAY EVACUATION`).
  - Where icons are functional (external link `↗`, video indicators, search), use subtle monochrome SVG icons matching the text color, never toy-like multi-color emojis.
- **Harmonized Card Archetypes (No Loud Pastel Fills)**:
  - Important notices, teaching notes, and discussion prompt boxes must NOT use full bright pastel fills (e.g., avoid full-bleed `bg-amber-50/90 border-amber-200`).
  - Standardize callouts to crisp flat white/slate cards (`bg-white border border-slate-200 rounded-none`, zero drop shadows) with ENAC Sky Blue (`#009FE3`) top/accent highlights where needed per `../V2_DESIGN_SYSTEM_RULES.md`.

---

### AA. Inline Workspace & Footer Fullscreen Standard (Quad-Project Permanent Invariant)
- **Inline Workspace Standard**: Resource and Portfolio workspaces render inline inside `.content-panel` (no slide-over drawers, no dimmed backdrops), exposing the simplified 3-tab lesson strip (`Lesson Content`, `Vocabulary`, `Additional Materials`).
- **Fullscreen Controller Standard**: All portals feature a compact fullscreen toggle button inside the bottom status footer with an automatic `Escape` key listener to exit fullscreen mode cleanly.

---

### AB. Live Runtime End-to-End Simulation & Dynamic Structural Diversity Invariant (Quad-Project Permanent Invariant)
- **Dynamic Structural & Pedagogical Diversity**: Curriculum sessions across Module 2 (and across the entire program) are **NOT** constrained to rigid, identical cookie-cutter templates. Sessions can and should vary dynamically in structure, activity progression, and pedagogical format to maximize classroom engagement and communicative impact (e.g. interactive gap-fills, technical error hunters, taboo word games, mastery quizzes, barrier games, video labs, audio listening clinics, diagnostic case studies, speaking roleplays).
- **True Application Modal Simulation (`scripts/test-session-e2e.js`)**:
  - Verification cannot rely solely on static string regexes or isolated manual function calls with mocked datasets.
  - Verification must execute through the true application runtime pipeline: initializing `COURSE_DATA`, setting `currentProgram`, triggering `openModalDrawer()`, resolving `getActiveModalCourseData()`, executing track aliasing (`at` ↔ `aas`), and rendering through the central dispatcher (`04-templates-dispatcher.js`).
- **Interactive Control Execution & Zero-Broken-Node Contract**:
  - Any interactive element rendered into the DOM (e.g. `<select>` dropdowns, radio option pills, answer reveal buttons, master toggles like `window.toggleAllErrorCorrections`, quiz scoring engines, audio buttons) must have matching registered window handlers, valid DOM IDs, and fully functioning state logic.
  - Inline handlers (`onclick`, `onchange`) must exist on `window` at the time of rendering; calling them with simulated user input must update DOM nodes, scores, and class lists without throwing runtime exceptions.
- **Continuous Integration Pre-Release Gate**:
  - Running `node scripts/test-session-e2e.js` guarantees 100% operational components and zero runtime exceptions before packaging and releasing any overhauled session.

---

### AC. Non-Destructive Data Merging & Curriculum Schema Protection (Zero Curriculum Erasure — Quad-Project Invariant)
- **Strict Non-Destructive Deep-Merge Requirement**: Scripts or tools modifying `data/course-data.js` must **NEVER** assign or replace session objects wholesale (e.g. `cd.ag['2'].sessions['1'] = { ... }`). They must strictly perform deep, non-destructive property merges that preserve all existing fields.
- **Mandatory Curriculum Schema Floors**: Every session across all modules (1–3) and tracks (AT & AG) must permanently maintain:
  - `materials.videos`: At least 1 (typically 3) verified video with an active 11-character YouTube video ID, watch URL, and operational caption.
  - `materials.toeicQuestions`: Exactly 5 (or more) complete TOEIC Part 5 practice questions with stems, 4 options (A–D), and validated correct answers with explanations.
  - `revision.keyTerms`: 10 vocabulary terms with phonetic IPA and concise definitions.
- **Automated Rejection Gate**: Enforced permanently by Check 9 in `scripts/bug-check.js`. Any update that erodes or drops curriculum schema floors immediately halts packaging.

---

### AD. Mandatory `image-generator` Subagent for Educational Visuals (Zero Web Scraping / Stock Guessing)
- **Strict Prohibition of Web Scraping & URL Guessing**: The assistant is strictly prohibited from guessing external image URLs, curling third-party stock photo websites (Unsplash, Wikimedia, etc.), or scraping live image endpoints. This prevents broken 400 errors, rate-limiting, copyright risks, and mismatched visuals (e.g., green canyons for drought, tornados for wildfire).
- **Mandatory Bespoke Generation via `image-generator`**: All bespoke pedagogical visual assets, 4-photo debate panels, and card artwork must be produced directly using the workspace's dedicated **`image-generator`** subagent with precise, photorealistic prompts tailored to the educational topic.
- **Image Asset Sanity Verification**: All generated visual assets must be valid binary images ($\ge 10\text{ KB}$, verified JPEG `FF D8 FF` or PNG `89 50 4E 47` magic bytes) as enforced by Check 12 of `bug-check.js`.

---

### AE. Universal Session Briefing & Roadmap Banner Invariant (Quad-Project Permanent Invariant)
- **Mandatory Briefing Banner on Every Worksheet**: Every single session template across all modules and tracks (AG & AT Sessions 1–4) must call `${renderSessionBriefingBanner(sessionData, theme)}` immediately below the session overview/hero banner in `src/js/` and `index.html`.
- **Zero Worksheet Omission**: No communicative digital worksheet may omit the Operational Context briefing, Core Spoken B2 Objectives, Spoken Focus & Teacher Pacing guidance, or Stage Progression badges.
- **Automated Verification**: Enforced permanently by Check 11 in `scripts/bug-check.js`. Any session template missing this component causes the build to fail immediately.

---

### AF. Mandatory 12-Point Automated Defense Scanner & Release Gate (`npm run bug1 / bug2 / bug3`)
- **Mandatory Pre-Release Simulation Gate**: No code, template, or data changes may be packaged, committed, or pushed without running the 12-point automated bug check (`npm run bug1` for Semester 1, `npm run bug2` for Semester 2, `npm run bug3` for Semester 3).
- **Full Headless E2E Tab & Session Simulation (Check 10)**:
  - Check 10 executes **all 1,248 live rendering paths** (all 26 modal tabs $\times$ 3 modules $\times$ 2 tracks $\times$ 8 sessions) in a headless Node environment.
  - Asserts that every single modal tab (`portfolio_summary`, `student_guide`, `content`, `materials`, `admin_refonte`, etc.) has an active rendering function, produces valid non-empty markup, and throws zero runtime exceptions.
- **Zero-Bypass Policy**: If any of the 12 checks fails, packaging and deployment are strictly blocked until all reported errors are resolved.

---

### AG. Inline Workspace Tab Typography & Zero Emoji Clutter Invariant (Quad-Project Permanent Invariant)
- **Zero Decorative Emojis or Flags in Workspace Tabs**: All inline workspace tab strips must strictly use clean, authoritative text labels without novelty emojis, flags, or icons (e.g. `Lesson Content`, `Vocabulary`, `Additional Materials`, `Student Guide`, `Objectives (EN)`, `Objectives (FR)`, `Portfolio Summary`, `FE1 Quick-Prep`, `GSEA 2027 Refonte`).
- **Cockpit Typography Standard**: Inline workspace tab navigation uses flat `#009FE3` underline tabs (`pb-2 border-b-2`, `text-xs font-medium` / `font-semibold` active), equal vertical rhythm, and compact horizontal density to prevent line wrapping across desktop and mobile devices.

---

### AH. Clean Content Architecture: Zero Decorative Icons & Protected Pastel Separation (Quad-Project Permanent Invariant)
- **Zero Decorative Icons & Emojis (Strict Permanent Invariant)**:
  - Decorative emojis and illustrative clipart SVGs (e.g., 🎧, 🗣️, ✈️, 📝, 💡, 🎯, 📌, 🎬, 💬) are strictly forbidden across all lesson worksheets, card heroes, eyebrows, activity pills, headers, modal dialogues, tabs, and noticeboards.
  - All section headings, activity mode pills, and category tags must rely exclusively on clean typography, neutral monospace badges, and clear text labels.
  - Only essential functional micro-controls are permitted (audio play/pause `▶`/`⏸`, modal close `✕`, deck/carousel navigation arrows `‹` `›`, print action buttons).
- **Protected Pastel Content Separation (Calm Classroom Tinting)**:
  - Subtle pastel background tints (e.g. `bg-amber-50/70`, `bg-sky-50/70`, `bg-emerald-50/70`, `bg-slate-50/80`) with soft matching borders (`border-amber-200/80`, `border-sky-200/80`, `border-emerald-200/80`, `border-slate-200/90`) are fully authorized, protected, and encouraged to provide clear visual separation between pedagogical stages, speaking roles, and activity zones.
  - Visual structure and hierarchy rely on clean border styling, soft pastel zoning, and generous whitespace rather than decorative icons or toy emojis.
- **Card Accent Rails & Badge Hierarchy**:
  - Dashboards, noticeboards, and multi-card feeds use flat `1px` `rounded-none` borders (`border border-slate-200`) with `border-t-2 border-t-[#009FE3]` focal highlights where needed.
  - Eyebrows, category headers, and day/topic tags must strictly use neutral monospace pill badges (`bg-slate-100 text-slate-700 border border-slate-200 font-mono text-[10px] uppercase tracking-wider`).

---

### AI. `Strip` Decorative Icon & Emoji Purge Protocol (Strip Semester X ...)
- **`Strip` Operational Trigger**: Whenever the user sends `Strip Semester [1|2|3] [AG|AT|AAS|all] [session X | module Y | all]` or `Strip all`:
  1. Runs `npm run strip -- <semester> <track> <session>` (or `node scripts/strip-icons.js ...`) to systematically purge decorative emojis and illustrative icons from titles, badges, activity labels, instructions, and worksheets while preserving essential interactive controls and protected pastel background styling.
  2. Runs `npm run build && npm run bug1 && npm run package` (or corresponding semester checks) to verify 12/12 defense checks.
  3. Automatically executes `git commit && git push origin main` in the same step.
- **Cockpit Clarity Invariant**: Decorative emojis must be replaced with crisp, adult typographic headings, monospace badges, or clean text labels to eliminate cognitive visual noise for B2 learners worldwide.

---

### AJ. Uniform Card Chassis & Badge-Driven Hierarchy Invariant (Quad-Project Permanent Invariant)
- **Zero Asymmetric Left Borders**: Never use `border-l-4` or heavy vertical left-stripe accents on cards, announcements, quick-jump tiles, or callout containers. This eliminates the "zebra bar" distortion and asymmetric corner taper across grids.
- **Uniform 1px Chassis**: All cards, announcements, and quick-navigation tiles must share a balanced, uniform 1px slate frame (`border border-slate-200 bg-white rounded-none`, zero drop shadows).
- **Badge-Driven Status**: Status hierarchy, activity states, and track tagging are indicated exclusively by structured micro-badges/pills (`bg-sky-50 text-[#0284c7] border border-sky-200 font-mono` for active items; `bg-slate-100 text-slate-700 border border-slate-200 font-mono` for standard items).

---

### AK. Portfolio Synthesis PDF Report Standard (Quad-Project Permanent Invariant)
- **Output Location & Naming**: Save every module portfolio report as a PDF inside the corresponding semester directory: `GSEA_semester_<X>/portfolio reports/GSEA_S<X>_M<Y>_Portfolio_Report.pdf`. Keep `portfolio reports/` strictly for final PDFs; store intermediate CSVs, Python analysis scripts, and HTML build files in the session scratch directory.
- **Data Hygiene & Privacy**:
  - **100% Anonymization**: Never print any student's 4-digit security code or real name. Attribute verbatims exclusively using anonymous identifiers (`GRPA001`–`GRPB009`).
  - **Deduplication & Filtering**: Exclude blank or placeholder/test rows, and merge duplicate re-submissions by keeping the **latest valid timestamp** per `(Student, Track, Session)` before computing statistics.
  - **Programmatic Accuracy**: Compute all counts, averages, Group A vs. B splits, and challenge frequencies via Python before generating HTML. Separate AG TOEIC ratings from `N/A (AT Track)` rows and flag any cross-track misfilings in the Dataset Hygiene note.
- **4-Section / 6-Page A4 Portrait Architecture**:
  - **Page 1 — Executive Summary & Cohort Dashboard**: Dark Slate hero banner (`#0f172a`), 4 KPI cards, 2 inline SVG charts (FE/TOEIC readiness progression `S1–S5` + top self-identified challenges), Dataset Hygiene note, and Top 5 Cohort-Wide Findings.
  - **Pages 2–3 — General English (AG) Deep Dive** (Emerald `#059669` accent): Session-by-session synthesis table, categorized vocabulary/idioms/student-flagged traps matrix, 8 attributed verbatim quote cards (2-column grid), and 2-column Advice & Suggestions (*For Students* and *For Teachers & Course Design*).
  - **Pages 4–5 — Technical English (AT / AAS) Deep Dive** (Sky/Navy `#0284c7` accent): Same 4 sub-blocks tailored to technical terminology, acronyms, operational distinctions, pronunciation traps, and any holiday/autonomous-study impacts.
  - **Page 6 — Cross-Track Synthesis & Action Roadmap** (Slate/Amber accent): Side-by-side AG vs. AT comparison table and prioritized `Owner | Action Item | Concrete Implementation` roadmap.
- **Visual, Typography & Pagination Standards**:
  - Use system sans-serif fonts, inline SVGs only, zero external CDNs, zero decorative emojis, and never use `"faculty"`.
  - `@page { size: A4 portrait; margin: 13mm 13mm 15mm 13mm; }` with running bottom-left title and bottom-right `Page X of Y`.
  - Never use `overflow: hidden; height: 100%` on flowing pages. Use `break-before: page` for Sections 2–4, `break-after: avoid` on `h3` headings, and `break-inside: avoid` on cards, tables, and charts.
- **Rendering & Verification Gate**: Render via headless Google Chrome (`--headless --disable-gpu --run-all-compositor-stages-before-draw --no-pdf-header-footer --print-to-pdf=...`), confirm exact page count via macOS PDFKit (`osascript -l JavaScript`), and visually inspect every page of the rendered PDF for zero clipping or orphaned headings before reporting completion.

### AL. V2.0.1 Plain-English Lesson Document & Session Variety Standard (Permanent Invariant)
All new or updated lesson worksheet PDFs (`scripts/*_worksheet_template.html` → `docs/GSEA_S*_Lesson_Worksheet.pdf`) must strictly follow these four interlocking pillars:
1. **Visual & Print Design Lock (V2.0.1):**
   - Local `IBM Plex Sans` and `IBM Plex Mono` fonts (`../fonts/`), `border-radius: 0 !important`, `#009FE3` ENAC Sky Blue accent, flat `1px` cards (`#cbd5e1`), ENAC RF logo header (`../images/enac_rf_logo.png`), continuous A4 flow (3–5 full pages, zero `.page { height: 100%; overflow: hidden }`, zero orphan spill pages), zero decorative emojis, zero rigid minute tags in PDFs (`Rule 1.Q`), and existing authentic photos preserved untouched (`Rule 1.N`).
   - Every generated PDF must be rendered to PNGs and visually inspected page-by-page before reporting completion.
2. **Hard Ban List (Zero-Tolerance Words & Headings):**
   - **Forbidden words in lesson documents:** `triage`, `clinic`, `taxonomy`, `calque`, `mandate`, `modal`, `jurisdiction`, `rubric`, `articulate`, `formative`, `scaffolding`, `discourse marker`, `faculty`, and `engineer` (for GSEA/TSEEAC roles).
   - **Forbidden gimmicky/buzzword headings:** Never use cutesy or textbook-gimmick titles (e.g. *"Pronunciation Pulse"*, *"Real-Talk"*, *"Brainstorm Blitz"*, *"Vocab Vortex"*, *"Grammar Gym"*). All headings must be plain, direct, adult B1/B2 English.
   - **Everyday Spoken Register:** Use natural contractions and weave at least **6 everyday phrasal verbs** into instructions, examples, and prompts (*sort out, hold up, hand over, step in, back up, watch out for, figure out, look into, run out of, call off, take off, touch down, check in, fill in, pick up, set up*).
3. **Two Permanent Anchors (Every Class):**
   - **Small-Group Research & Mini-Presentation + Live Q&A:** Bullet notes only (no reading scripts), anchored in class-site articles, videos, data, or short briefs.
   - **At Least One Movement / Whiteboard Activity** per 2-hour block.
4. **5-Slot Rotating Activity Menu & Mandatory Variety Registry (`docs/SESSION_VARIETY_LOG.json`):**
   - Before drafting any session `S(n)`, read `docs/SESSION_VARIETY_LOG.json` for `S(n-1)` in the same module and choose **different** mechanics across the 5 rotating slots so consecutive sessions never repeat the same format:
     - *Opener:* Photo Rapid Fire · News Reaction · 2-Truths-1-Lie Facts · Mystery Clip · Quick Board Sketch
     - *Class-Site Input:* Video Listening Teams · Jigsaw Article Reading · Chart/Diagram/Map Analysis · Short Transcript Spotter · Photo Evidence Comparison
     - *Language Focus:* "Fix My Sentence" Pair Game · Gap-Fill & Say Aloud · Card-Sort & Defend · Spot the Mistakes in a Report · Sentence-Upgrade Challenge
     - *Speaking Game / Movement:* Build-the-Chain on the Board · Hot-Seat Guess · Speed-Briefing Mingle · Four-Corner Debate · Barrier Info-Gap Map · Taboo Clue Swap
     - *Main Team Task:* Multi-Role Problem-Solving Meeting · Two-Side Operational Debate · Root-Cause Investigation Board · Press Briefing & Q&A · Shift Handover Simulation · Design-a-Solution Pitch
   - Update `docs/SESSION_VARIETY_LOG.json` whenever a session PDF is created or updated.

---


## 2. Active Cohort Configuration (GSEA26A • 2026–2027)

*This section defines the active variables for the current cohort. Update this section when rotating students or semesters.*

### Courses & Timetable
- **Technical English (AT • LV121E)**
  - **Schedule**: Wednesdays 13h15 – 15h15 (2 Hours)
  - **Group A Teacher**: Tracy NEILL
  - **Group B Teacher**: Ally HEWETT
  - **Evaluation Dates**:
    - FE1: Wednesday 25 November 2026 (Week 48)
    - FE2: Wednesday 20 January 2027 (Week 03)
    - FE3: Wednesday 24 February 2027 (Week 08)
- **General English (AG • LV101E)**
  - **Schedule**: Fridays 08h00 – 10h00 (2 Hours)
  - **Group A Teacher**: Geri MIDDLETON
  - **Group B Teacher**: Penny WRIGHT
  - **Evaluation Dates**:
    - FE1: Friday 27 November 2026 (Week 48)
    - FE2: Friday 22 January 2027 (Week 03)
    - FE3: Friday 26 February 2027 (Week 08)

### Evaluation Structure
- **Slot Length**: 30 minutes per evaluation slot.
- **Session Capacity**: 4 slots per 2-hour session:
  - AT Slots: `13h15–13h45`, `13h45–14h15`, `14h15–14h45`, `14h45–15h15`
  - AG Slots: `08h00–08h30`, `08h30–09h00`, `09h00–09h30`, `09h30–10h00`
- **Slot Formats**: Alternating student pairs and trios rotated dynamically across FE1, FE2, and FE3 to ensure diverse peer interactions.

---

## 3. Cohort Upgrade & Scaling Guide (e.g., April Cohort / 3 Groups)

When onboarding a new cohort or scaling up from 2 groups to 3 groups (Group A, Group B, Group C):

1. **Update `AGENTS.md`**:
   - Update Section 2 with new student names, group counts, faculty, and timetables.
2. **Update Data Structures in `index.html` & `admin.html`**:
   - Add `groupC` into `ADMIN_GROUPS_DATA` with the third teacher and student roster.
   - Add `groupC` slot schedules into `ADMIN_ROTA_SCHEDULES` for FE1, FE2, and FE3.
   - In both files, extend the rota rendering loop to include a third group row block:
     ```html
     <!-- Group C Rows -->
     <tr class="bg-slate-50/80 font-bold text-slate-800 text-[11px]">
       <td colspan="4" class="py-2 px-3 tracking-wide uppercase bg-slate-100">
         Group C (${...})
       </td>
     </tr>
     ```
3. **Validate & Build**:
   - Run `npm run package` to ensure Tailwind styles and asset manifests remain 100% verified.


---

## 4. Classroom Dynamism, Session Variation & Natural Register (V2 Pedagogical Standard)

*(Applies to Semester 1 Modules 2–3, and all modules in Semesters 2 & 3 — see `../V2_DESIGN_SYSTEM_RULES.md` Section 7.)*

- **Movement & Board Work:** Every 2-hour session must include at least one active movement or whiteboard task (board sketching & labeling, stand-up mingle/speed-briefings, rotating stations, corner debates, or live team simulations).
- **Discussion-First Energy:** Keep written drills compact and feeding directly into spoken discussion, negotiation, and peer challenge.
- **Session-to-Session Variation:** Do not repeat the same activity sequence or game mechanic in consecutive sessions within a module.
- **Natural, Non-Academic Register:** Write lesson plans, instructions, and PDFs in natural everyday B1/B2 English — contractions (*it's, don't, you'll*) and everyday phrasal verbs (*run through, set up, figure out, back up*) are encouraged, with essential aviation terms explained simply in context.
