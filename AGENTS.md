# AGENTS.md — lasting instructions for Codex (Bio-Jobs)

You are working in **brianpenghe/Bio-Jobs**: a curated Markdown job board for biology / medicine / bioinformatics. The user maintains it with inbox email dumps and occasional pasted ads.

Read **`docs/HANDOFF.md`** first for history, local paths, automation, mistakes, and unfinished work. Prefer that file over inventing new process.

---

## Non-negotiables

1. **Do not modify job listings** unless the user asks to add, refresh, or clean jobs.
2. **Do not process, move, or delete** files in `Bio-Jobs-Inbox` unless the user asks to update jobs from the job folder / inbox.
3. **Do not commit or push** unless the user explicitly asks. Interactive sessions never auto-commit.
4. **Do not remove** `.cursor/` skills, rules, or configs during Codex migration — they remain the skill source of truth.
5. Never force-push `main`, never amend published commits, never skip hooks unless the user insists.

---

## Where truth lives

| Artifact | Use for |
|----------|---------|
| `docs/HANDOFF.md` | Project status, inbox setup, lessons, next steps |
| `.cursor/skills/bio-jobs-inbox/SKILL.md` | **Canonical** inbox → README workflow, categorization, dedup, formatting |
| `README.md` | The catalog itself — edit carefully; newest first within each region |
| `files/` | Flyers/PDFs linked from listings |

If skill vs handoff conflict on processing rules, **follow the skill**. If either conflicts with an explicit user instruction in the current chat, **follow the user**.

---

## Core product rules

- One bullet per job. Identical role re-posts **replace** the old bullet (new link/details, move to top). Prefer employer portals over Nature Careers / Science Careers mirrors.
- Sections: Team Leader/PI → Staff Scientist → Postdoc → PhD → RA/Internship → Others; each with North America / Europe / Asia & Oceania.
- US state **IN** means Indiana (🇺🇸), never India (🇮🇳).
- Skip off-scope ads (pure chem/CS/math/law/psychiatry/radiology/clinical nursing unless clearly life-science research).
- Trailing two spaces on bullets; em dash `—`; optional closes / review / inquire suffixes.

Full rules: `.cursor/skills/bio-jobs-inbox/SKILL.md`.

---

## Local paths

Use `./README.md` and `../Bio-Jobs-Inbox/` relative to the repository root. Keep email exports, credentials, logs and machine-specific settings outside Git.

OneDrive Files On-Demand: inbox files may be `dataless`. Materialize (`cat` / open) before parsing. Empty inbox listings can be false (sync paused or signed out) — warn after repeated empties; see handoff §5–7.

---

## When the user asks to update jobs from the inbox

1. Follow `.cursor/skills/bio-jobs-inbox/SKILL.md` end-to-end.
2. Extract Nature/SC job IDs; unwrap urldefense; dedupe against `README.md`.
3. Categorize; insert at tops of regional lists; prefer employer URLs.
4. Delete inbox `*.txt` **only after** a successful README update.
5. Stop. Report counts. Commit/push **only if asked**.

---

## Git hygiene

- `git status` / `git diff` / recent log before any commit the user requests.
- Stage only `README.md` and intended `files/` (plus docs when asked). No secrets.
- Message style: short why-focused sentences (e.g. `Add Bio-Jobs-Inbox listings (…)`).

---

## Daily automation (awareness only)

The local Codex automation “Daily Bio-Jobs inbox update” runs at the configured time. Only scheduled runs have standing permission to publish verified listing updates and clean up verified inputs under the automation prompt. Keep the old Cursor LaunchAgent disabled.

---

## First Codex session checklist

1. Confirm you can read `README.md`, this file, `docs/HANDOFF.md`, and the inbox skill.
2. Report branch, cleanliness, and whether the inbox path exists (do not process it).
3. Propose the next useful step without editing.
4. Wait for the user’s go-ahead for inbox processing, commits, or automation changes.
