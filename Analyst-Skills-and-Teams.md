# Analyst Skills and Team Building

IRIS-NG tracks a per-analyst skill profile and uses it to help assemble a case team
that covers the skills a case needs.

## Skill catalog

A catalog of **34 cyber-security / DFIR skills across 8 categories** is seeded on
boot (`Skill` model). Each user has a set of **enabled skills** (`UserSkill` — row
presence means enabled; toggling off deletes the row).

Seeding is a **slug-keyed upsert**, not a match-all `create_safe`, so editing a
skill's name or description doesn't create a duplicate on the next boot.

> **Reusable rule:** a seed catalog with mutable non-key fields needs a slug/key-keyed
> upsert, not `create_safe` (which matches on all kwargs).

### Editing skills

Two surfaces share the same datamgmt helpers:

- **Admin** — a Skills tab on the user-edit modal (`server_administrator`).
- **Self-service** — the user's own profile page (`/user/settings`), where a user
  edits their own skills and their own hourly rate.

## Per-case team building

Two join tables (both with a `UNIQUE` constraint on the ORM model):

- `CaseAnalystLink` — `(case_id, user_id, role)` where role is `lead` or `analyst`.
- `CaseRequiredSkill` — `(case_id, skill_id)`.

**Lead = the case owner, always.** `CaseAnalystLink` rows are the assigned analysts.

### Required-skill derivation

Required skills are derived silently when the team modal opens — there is **no
visible "Required skills" section**. `derive_required_skills_for_case()` maps the
case classification name and MISP tag substrings to skill slugs via rule-based
dictionaries (no LLM).

### Suggest (greedy set-cover)

The **✨ Suggest** pill runs a greedy set-cover scorer: it repeatedly picks the
analyst who covers the most still-uncovered required skills; if no required skills
are set, it falls back to ranking by skill count.

The suggestion pool **excludes the case owner, the reviewer, and anyone already
assigned**, so suggestions are always genuinely unassigned candidates.

Since `IRIS-NG-v2.44.3` it also leaves out inactive accounts and service accounts, and marks a candidate who cannot
open the case **no access** (`has_access: false` in the API): assigning a case to someone gives them no access to
it, so grant access first.

### Skills also drive task-assignee proposals

*(Since `IRIS-NG-v2.2.1`.)* The [AI task suggester](AI-Task-Suggester) tags each
proposed task with skills from this catalog, and the server proposes the analyst with full
access to the case whose recorded skills overlap most (ties go to whoever holds fewer open
tasks on the case). The skill profiles on this page are therefore what makes those
proposals useful: with no skills recorded, every suggestion comes back without a proposed
assignee and defaults to the analyst accepting it. Analyst names and skill profiles are
never sent to the AI backend.

## `/manage/teams`

A coverage page with two sections:

1. **Analyst Skill Coverage** — every active analyst with their skill chips and the
   categories they cover.
2. **Active Cases with Team Assignments** — all open cases (sourced from
   `/manage/cases/list`), each showing its lead (owner) and assigned analysts;
   coverage includes the owner's skills plus each analyst member's skills.

## REST endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` / `PUT` | `/api/v2/cases/<cid>/team` | Current assignments / replace team |
| `GET` / `PUT` | `/api/v2/cases/<cid>/team/skills` | Required skills for the case |
| `GET` | `/api/v2/cases/<cid>/team/suggest` | Skill-coverage-scored suggestions (active people only, with `has_access`, since `IRIS-NG-v2.44.3`) |
| `GET` | `/api/v2/cases/<cid>/team/skills/derive` | Rule-derived required skills |
| `GET` | `/api/v2/teams/analyst-skills` | All active analysts + their skill IDs |

> **Note:** the `User` login field is `.user`, not `.user_login` — code that builds
> user-display strings from a `User` ORM object must use `.user` (this bit the
> suggest endpoint once).

## Key files

- `models/authorization.py` — `Skill`, `UserSkill`, `CaseAnalystLink`,
  `CaseRequiredSkill`
- `datamgmt/case/case_team_db.py` — `suggest_analysts_for_case`,
  `derive_required_skills_for_case`
- `datamgmt/manage/manage_users_db.py` — skill catalog / get / set helpers
- `blueprints/rest/v2/teams/__init__.py` — `/api/v2/teams/analyst-skills`
- `post_init.py` — `create_safe_skills` (boot-time catalog seeding)
