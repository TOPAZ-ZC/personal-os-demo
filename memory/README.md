# PAX Memory System (Markdown / Zero-RAM)

PAX uses a **Git-backed Markdown memory system** — zero background daemons, 0 MB idle RAM, 100% human-readable, and versioned with Git.

## Structure

- [`STATE.md`](./STATE.md) — Current active state across your app, website, and personal agents (updated every session).
- [`LESSONS.md`](./LESSONS.md) — Durable engineering lessons and failure modes you never want to repeat.
- [`decisions/`](./decisions/000-template.md) — Short Architecture Decision Records (ADRs) explaining *why* key choices were made.
- `sessions/` — Optional dated session logs (`YYYY-MM-DD.md`).

## How PAX Uses Memory

1. **Session Start:** Read `STATE.md` and scan `LESSONS.md` before proposing work.
2. **During Work:** Record major architectural choices in `decisions/` and hard-won fixes in `LESSONS.md`.
3. **Session End:** Update `STATE.md` with what shipped, what is blocked, and the next highest-leverage move.

## Fast Local Search

Search all memory from the repo root with `ripgrep` (or `grep`):

```bash
rg -i "auth" memory/
```
