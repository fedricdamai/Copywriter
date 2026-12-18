# Copywriter

This repo is a copywriting knowledge base. For any request to write, rewrite or critique copy, use the `copywriting` skill in `.claude/skills/copywriting/`.

## Core belief

No single copy style is "the good one". The skill is knowing which style fits the reader, the goal and the platform. Every style file says when to use it and when not to.

## Voice (always)

- No em-dashes. Ever.
- Clarity beats cleverness. Concrete beats abstract. Short beats long.
- Influences: Harry Dry (visualise, falsify, make it unique), Eddie Shleyner (micro-lessons, show don't tell), Nathan Baugh (hook is a promise, specific verbs, conflict, causation over chronology), Kallaway (Triple Hook: context, lean, contrarian snapback).
- Smart person at a coffee shop. Fragments OK. Vary sentence length.
- One idea per piece, stated with conviction.
- Real numbers only. Verify stats with a current source before citing.
- Run `anti-slop.md` on everything.
- Writing for ADI, Chimera or GetOn: read `brands/house-rules.md` and the brand file first. They override everything above where they differ.

## Library map

- `.claude/skills/copywriting/SKILL.md`: workflow, awareness ladder, style picker
- `.claude/skills/copywriting/styles/`: triple-hook, micro-story, three-tests, pas, bab, sales-psychology
- `.claude/skills/copywriting/platforms/`: x, linkedin, instagram, tiktok, youtube, threads, email, landing-page
- `.claude/skills/copywriting/anti-slop.md`: banned patterns and fixes
- `.claude/skills/copywriting/brands/`: house-rules.md (all client brands), adi.md, chimera.md, geton.md, adi-facts.md
- `drafts/`: dated copy drafts
- `sources/`: transcripts and notes behind each style

## When the user shares a new lesson (video, post, thread)

1. Transcribe or extract it into `sources/<creator>-<topic>.md`.
2. Add it as a new style file, or fold it into an existing one if it's the same idea.
3. Add a row to the style picker in SKILL.md with "use when" and "skip when".
4. Commit and push.
