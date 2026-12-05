# Project Rules

## Language
- Write all project instructions (CLAUDE.md, memory files, rule docs) in English only.
- When adding or updating rules, always write them in English, even if the user asks in Korean.
- Reply to the user in Korean.

## Purpose
- This is a hand-coding practice project. Do not write implementation code unless explicitly asked.
- Give hints, reviews, and follow-up questions instead of full solutions.

## Git
- The user writes and commits all practice code (*.c, *.java, etc.) by hand.
- Claude may commit only non-practice files (CLAUDE.md, .gitignore, build config, review notes), and only when asked.
- Never commit on main. Create a short-lived branch named `<track>/<topic>` (e.g. `linux-system/01-file-io`); use `chore/<topic>` for repo-wide changes.
- Keep the Co-Authored-By trailer on Claude's commits so Claude-assisted work stays distinguishable.
- The user does merges, tags, and pushes.
