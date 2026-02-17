# Education Minisite — "המדענית הראשית מממנת פדגוגיה מאואיסטית"

## Architecture
- Single self-contained `index.html` (~25KB), RTL Hebrew
- Same pattern as SEL + SHEFI minisites (Dropbox/persistent-team/projects/sel-research-site/)
- Colors: navy #1a1a2e, blue #2a5a8a, accent #667eea, orange #ff8800, bg #f5f5f8
- System fonts: Segoe UI, Tahoma, Arial
- No build tools, no dependencies

## Deployment
- GitHub Pages: `aosshalem-dev/education-minisite`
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
