# Education Minisite — "המדענית הראשית מממנת פדגוגיה מאואיסטית"

## Universal Latest-State Gate (Mandatory)

Before creating, editing, regenerating, deploying, or sending any user-visible artifact, first establish the latest human-visible state. This applies to pages, documents, decks, images, editors, exports, datasets, apps, and any deliverable with versions or parallel pipelines.

Required pre-flight:
1. Search recent Telegram/project history for the latest URLs, build tokens, file names, deployed links, screenshots, and user corrections. Use `tg_messages.db` when the state may have been discussed in chat.
2. Read the project status/handoff files if present: `SUBPROJECTS_STATUS.md`, `CURRENT_TASK.md`, `README.md`, `work_log.md`, and domain-specific indexes.
3. Inspect the live/deployed/user-visible artifact itself when a URL or editor exists. Do not rely only on local generators, cached files, `*_overrides.json`, or worker assumptions.
4. State the source of truth and latest version in your plan or worker brief before starting implementation. If workers are used, the worker task must include that source of truth and explicitly forbid stale forks.
5. If the latest version is unclear, stop and ask. Do not fork from a guessed or convenient version.

Conflict rule: the artifact the human can currently see or edit wins over local derivative pipelines unless the human explicitly says otherwise. Every hourly consolidation for an active workstream must update the relevant status/handoff file with the current latest version, source of truth, and next step.

Predecessor responsibility: the session that did the work must leave the handoff. This is a downtime duty, not urgent user delivery work: the old session already has the full context and can write the handoff calmly after the visible task is done, before refresh, shutdown, or context switch. It must write whether the workstream is finished, blocked, or in progress; the exact latest version/build/URL/file; the source of truth; what was sent to humans; what remains; and whether workers are still running. Closeout must include maintenance/order work: update indexes/status files, sort version history, mark the canonical/latest artifact, mark superseded/deprecated artifacts, note bad/failed versions that must not be reused, and remove ambiguity about the next version number or build token. A new session must first classify the inherited state as either `clean handoff` or `crash/unclear handoff`. If it is crash/unclear, assume nothing: inspect status files, recent chat history, git status, worker state, and live artifacts before touching work. The new session should not have to reconstruct normal state from scratch; if it must, treat that as recovery from a failed predecessor handoff and repair the handoff immediately.

## Terminology: Chron

When Zvi says `Chron`, he means the one-minute Python scheduler/checker process for reminders and scheduled deliveries: the loop that checks due `pending_actions`, daily digests, and reminder jobs once per minute, then fires Telegram/email actions. Timing is minute-granular: an item scheduled for `HH:MM:SS` is expected to fire on the next Chron tick after that time, usually around the next minute, not exactly on the second. Treat `Chron` as the agreed name for that per-minute reminders scheduler; do not confuse it with general chronology or calendar events.

## Content Abstract
**Thesis:** Israel's Ministry of Education (Chief Scientist's office) is publicly funding ideologically-driven "activist pedagogy" — a rebranding chain from "radical pedagogy" → "critical pedagogy" → "activist pedagogy" → "critical thinking" → "active citizenship" — that treats Zionism as structural oppression and positions crises as opportunities for political mobilization.
**Key findings:**
- Three researchers (Michaeli, Katko-Ayali, Cohen) developed the REACT model, positioning post-October 7 pedagogical intervention as an opportunity to cultivate political activism
- Giroux himself documented the rebranding strategy: "critical" was chosen because teachers couldn't identify with "radical"
- REACT research explicitly frames national crises as "opportunities to leverage" for ideological change
- Real-world case study: grading used as ideological compliance tool in classroom
- All claims traced to primary sources (YouTube lectures with timestamps, academic papers, funding documents)
**Evidence strength:** Primary source citations (their own words), institutional funding tracing, documented rebranding strategy
**Role in cluster:** Proves the pedagogy penetration layer — traces how ideology enters teacher training via UNESCO/critical pedagogy. Without this, the pipeline from international frameworks to Israeli classrooms is speculation.
**Key artifacts:**
- `index.html` — Full research presentation (deployed at GitHub Pages)
- Source PDFs in `docs/` — Primary documents for citation verification

## Architecture
- Single self-contained `index.html` (~25KB), RTL Hebrew
- Same pattern as SEL + SHEFI minisites (/Users/zvishalem/persistent-team/projects/sel-research-site/)
- Colors: navy #1a1a2e, blue #2a5a8a, accent #667eea, orange #ff8800, bg #f5f5f8
- System fonts: Segoe UI, Tahoma, Arial
- No build tools, no dependencies

## Deployment
- GitHub Pages: `zvi-shalem/education-minisite`
- Serve from `docs/` folder
- `docs/index.html` = copy of root `index.html`
- `docs/*.pdf` = source documents for linking

## Content Rules
- All quotes are primary source citations with attribution
- External links: YouTube lectures, Google Doc transcripts, HUJI profiles
- Internal PDF links: relative paths within `docs/`
- Hebrew RTL default; English blocks use `class="english"` or `<bdo dir="ltr">`

## File Structure
```
education-minisite/
  index.html          ← working copy
  CLAUDE.md           ← this file
  docs/
    index.html        ← GitHub Pages copy
    *.pdf             ← source documents
```

## Related
- Source draft: `Downloads/unesco_draft.txt`
- Team memory: `teams/education/team.json`
- Session state: `Downloads/education_minisite_session_state.md`

## Cross-Project Interfaces

### Produces
- Site: https://zvi-shalem.github.io/education-minisite/ — Maoist pedagogy / activist pedagogy research
- Primary source citations (UNESCO, critical pedagogy) reusable by other research projects

### Consumes
- research-tools MCP servers for web research
- core_lens pathology detection patterns (analytical framework)
- Linked FROM דירוג_ערים research tab (inbound traffic)

### Shared Infrastructure
- GitHub Pages (zvi-shalem/education-minisite)

### Conceptual Links
- Part of the research ecosystem alongside דירוג_ערים, progressive_rosetta_stone, israel_science_academy
- Covers the pedagogy layer: how ideological content enters teacher training via UNESCO/critical pedagogy
- Complements israel_science_academy which covers the SEL institutional pipeline
- progressive_rosetta_stone provides the terminology mapping this site uses for source analysis
