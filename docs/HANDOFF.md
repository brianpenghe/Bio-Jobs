# Bio-Jobs → Codex handoff

Read with `AGENTS.md` and the project skills. Paths are relative to the repository root.

## 1. Project purpose and current status

**Purpose.** Maintain a curated, public Markdown catalog of biology / medicine / bioinformatics jobs (faculty → RA/internship, plus fellowships and edge cases) in `README.md`, and keep it updated from Nature Careers / Science Careers email alerts plus occasional personal emails and PDFs.

**What the repo is.**

| Path | Role |
|------|------|
| `README.md` | The product. Large (~2.4k+ lines). Jobs under collapsible regional `<details>` blocks. |
| `files/` | PDFs / images linked from listings when the apply path is a flyer (e.g. Bulyk Lab postdoc). ~45 artifacts. |
| `figs/` | Site/branding assets (`BioJobs.svg`, `Rednote.JPG`). |
| `.cursor/skills/bio-jobs-inbox/SKILL.md` | Canonical inbox → README workflow (still the source of truth for processing rules). |
| `docs/HANDOFF.md` | This file. |
| `AGENTS.md` | Lasting instructions for Codex. |

The private inbox is `../Bio-Jobs-Inbox/`. Outlook and Power Automate deliver text alerts through OneDrive. Never add these files, local logs or credentials to the repository.

## 2. Established workflows and conventions

### A. Interactive “update jobs from the job folder”

Trigger phrases: “update jobs from the job folder”, “check Bio-Jobs-Inbox”, “process the inbox emails”.

Follow `.cursor/skills/bio-jobs-inbox/SKILL.md` exactly:

1. List inbox `*.txt`.
2. Extract Nature / Science Careers job IDs + clean URLs (unwrap `urldefense`).
3. Drop IDs already present in `README.md`.
4. Resolve duplicates (one bullet per job — see §4).
5. Fetch title / org / location / country for remaining jobs.
6. Categorize → section + region; insert at **top** of each regional list.
7. Delete only unchanged, fully processed inputs after verification and any requested publication.
8. **Commit/push only if the user explicitly asks.**

### B. Ad-hoc emails / PDFs

User pastes a faculty/postdoc announcement or attaches a PDF. Resolve the **employer portal** when possible (prefer over Nature/SC mirrors). Save PDFs under `files/` and link relatively (`./files/...`). Inquire emails and review/close dates go in the optional suffix.

### C. Git conventions

- Never commit unless asked.
- Typical messages: `Add Bio-Jobs-Inbox listings (N faculty, N staff, N postdoc).` / `Refresh <role> listing with official portal.`
- Stage `README.md` and any new `files/` artifacts only. Never commit secrets / `.env`.
- Prefer HEREDOC commit messages; do not amend unless the user’s amend rules are met.

### D. README bullet style

```markdown
- 🇺🇸 [Short title — key focus, Org, City, ST](https://clean-url/)  
```

Optional: ` · closes YYYY-MM-DD` · ` · review begins YYYY-MM-DD` · ` · inquire: [email](mailto:...)` · secondary `[Nature Careers ad](...)`.

Trailing **two spaces** at end of line (existing style). Em dash `—`. Newest first within each regional list.

### E. Daily automation

Codex Scheduled runs the daily update. Keep the legacy Cursor scheduler disabled. Follow the saved automation prompt and `.agents/skills/bio-jobs-inbox/SKILL.md`. Stop on conflicting local changes. Only publish verified listing changes. Check the remote before clearing processed inputs. For duplicate-only runs, follow the scheduled cleanup rules. Warn after three consecutive empty days.

## 3. Key decisions and rationale

| Decision | Rationale |
|----------|-----------|
| `README.md` as the single catalog | Easy to browse on GitHub; no app/DB. |
| Inbox outside the repo on OneDrive | Power Automate writes there; keeps email dumps out of git history. |
| Prefer employer portals | More durable than board URLs; Nature/SC kept as secondary when useful. |
| One bullet per identical job; re-posts **replace** older bullets | User policy (Dec 2026): avoid catalog bloat from board re-posts and Nature↔SC mirrors. |
| Newest first within region | Matches how users scan for fresh openings. |
| Commit only on explicit ask (interactive) | User controls when GitHub updates; daily job is the exception (unattended commit/push by design). |
| “IN” state ≠ India | Misfiled Morphic / eGenesis / Ossium Indiana jobs under Asia with 🇮🇳; fixed by moving to NA 🇺🇸. |

---

## 4. Job categorization and deduplication rules

Canonical text: `.cursor/skills/bio-jobs-inbox/SKILL.md`. Summary:

### Sections

| Section | Examples |
|---------|----------|
| Team Leader/PI | Faculty, PI, group leader, open-rank professor, chairs |
| Staff Scientist | Scientist, bioinformatician, engineer, lab manager, core/facility directors (non-PI ops) |
| Postdoc | Postdoc / research fellow |
| PhD | PhD studentship / graduate roles |
| RA/Internship | Research assistant, technician, SRA |
| Others | Teaching-only lecturers, pure ops/HR/finance, edge cases |

### Regions

- 🌎 North America — 🇺🇸 🇨🇦 (Latin America under NA if no LatAm block)
- 🌍 Europe — country flags / 🏴󠁧󠁢󠁥󠁮󠁧󠁿 🇬🇧
- 🌏 Asia & Oceania — 🇨🇳 🇭🇰 🇯🇵 🇸🇬 🇦🇺 …

### Dedup (“one bullet per job”)

Identical in essence = same employer + role + lab/dept/division + rank + focus.

- **Re-post with new Nature/SC/EIT ID:** replace old bullet; refresh link/details; move to top of regional list. Do not leave the old bullet.
- **Nature + SC mirror of same role:** keep one. Prefer employer portal.
- **Never downgrade:** keep inquire contacts, review dates, `files/` flyers the new alert lacks.
- **Not duplicates:** different labs, divisions, ranks, foci, cities, or requisition numbers (e.g. two VT senior cancer posts; Fred Hutch Bezos Basic Sciences vs Precision Oncology). Keep both.

### Skip

Off-scope (aerosol modelling, pure organic chemistry, pure CS/math/law/psychiatry/radiology unless clearly life-science), internal-only postings, non-research clinical/nursing programs.

---

## 5. Email processing and inbox cleanup

1. Unwrap `urldefense.com` links; collect  
   `nature.com/naturecareers/job/{id}/{slug}/` and  
   `jobs.sciencecareers.org/job/{id}/{slug}/`.
2. Ignore logos, search, unsubscribe, tracking beacons. Strip TrackID query params.
3. Fetch metadata (title, org, locality, region, country) via HTTP; save scratch in a private temporary directory before editing README so a mid-flight failure does not lose state.
4. Insert after the matching `<summary>…</summary>` line.
- **Only after** README update and ID verification: `rm` all processed inbox `*.txt`.
6. If the update fails partway: leave inbox files in place; do not commit.

**Known inbox failure modes.**

- OneDrive signed out / paused → folder looks empty to interactive and scheduled runs.
- Files On-Demand `compressed,dataless` → must `cat`/materialize before read; launchd needs `MaterializeDatalessFiles`.
- Premature inbox clear before README insert → lost metadata (recover from `/tmp` or re-sync).

---

## 6. Local dependencies

Git, a synced inbox, and access to the public job sources are needed for scheduled updates. Check local sync and permissions if the folder cannot be read.

## 7. Previous mistakes and lessons learned

- Check sync before interpreting repeated empty listings as a lack of new jobs.
- Verify every role before deleting processed files. Retain unresolved or changed inputs.

- **Indiana coded as India.** Jobs with `, IN` / Indianapolis filed under 🌏 🇮🇳. Rule: US state `IN` → 🇺🇸 North America.
- **Clearing inbox before README write.** Lost inserts; recover from `/tmp` metadata dumps. Order: write → verify → delete.
- **Near-dup policy evolved.** Earlier EIT/Greenhouse IDs were sometimes kept as parallel bullets; user later required replace-with-newest for identical roles. Skill updated Dec 2026 (`e34adbd` era).
- **Wrong section anchors.** Multiple `<summary>🌎 North America</summary>` blocks exist; always scope replacements to the correct `###` section (Team Leader vs Postdoc vs Staff).
