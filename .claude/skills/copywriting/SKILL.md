---
name: copywriting
description: Write or edit any marketing or social copy (hooks, posts, threads, captions, video scripts, ads, emails, landing pages, headlines). Picks the right copy style for the job and the right tone and formatting for the platform, then runs an anti-AI-slop pass. Use whenever the user asks to write, rewrite, punch up or critique copy, or names a platform (X, LinkedIn, Instagram, TikTok, YouTube, Threads, email, landing page).
---

# Copywriting

No single style wins. Good copy is the right style, on the right platform, for a reader at the right stage. This skill decides those three things before writing a word.

## Workflow

1. **Pin the job.** Get these from the request or ask (max 2 questions, only if they change the output):
   - Platform and format (post, thread, reel script, cold email, hero section...)
   - Reader and how aware they are (see the ladder below)
   - The one action or feeling the piece should cause
   - Proof available: real numbers, names, results. Never invent them.
2. **Pick the style** from the table. Read its file in `styles/`.
3. **Read the platform file** in `platforms/`. It overrides style defaults on length, line breaks, hashtags, emoji and links.
4. **Write.** One idea per piece. Draft 3 hooks, pick the strongest, then write the rest.
5. **Slop pass.** Run every line through `anti-slop.md`. Fix, don't just flag.
6. **Deliver** the copy, then one line per non-obvious choice (style picked and why). No essay.

## Reader awareness ladder (decides the style)

| Reader stage | What they know | Lead with |
|---|---|---|
| Unaware | Doesn't know they have the problem | A story, a surprise, a scene |
| Problem-aware | Feels the pain, no solution in mind | The pain, in their words |
| Solution-aware | Knows solutions exist, not yours | What's different about yours, with proof |
| Product-aware | Knows you, hasn't bought | Proof, objections handled, the offer |
| Most aware | Ready, needs a nudge | The deal and the button |

Cold social audiences are mostly unaware or problem-aware. Email lists and retargeting sit higher.

## Style picker

| Style | File | Use when | Skip when |
|---|---|---|---|
| Triple Hook (Kallaway) | `styles/triple-hook.md` | First 1 to 3 lines of short video, posts, threads. Cold, scrolling audience. | Reader already wants the thing (just give it to them) |
| Micro-lesson story (Shleyner) | `styles/micro-story.md` | Teaching one idea. Newsletters, LinkedIn, long captions. Unaware readers. | Hard-sell pages, 1-line formats |
| Three Tests (Harry Dry) | `styles/three-tests.md` | Headlines, ads, landing pages, taglines. Any line that must sell fast. Also the editing pass for every other style. | Never skip as an edit check |
| PAS | `styles/pas.md` | Problem-aware readers. Cold email, ads, sales sections. | Reader doesn't feel the problem yet |
| BAB | `styles/bab.md` | Transformation is easy to picture. Offers, case studies, testimonials. | Results you can't show or prove |
| Sales psychology levers (April Wangtong) | `styles/sales-psychology.md` | Any piece with an ask: offers, pricing, sales emails, DMs, launch CTAs. Layer onto any structure above. | No-ask brand posts (use only specificity and peer proof). Never scarcity or anchoring for ADI. |

Styles stack. A typical post: Triple Hook opening, micro-story body, Three Tests on every line. A typical landing page: Three Tests headline, PAS section, BAB case study, sales psychology levers on pricing and CTA.

## Platforms

`platforms/x.md`, `linkedin.md`, `instagram.md`, `tiktok.md`, `youtube.md`, `threads.md`, `email.md`, `landing-page.md`. If a platform has no file, borrow the closest one and say so.

## Hard rules

- No em-dashes. Ever. Use a period, comma, colon or parentheses.
- Every number must be real and checkable. Verify stats against a current source before using them; if you can't, cut the number or flag it to the user.
- Platform limits change. Each platform file has a "last checked" date. If it's over 6 months old and a limit matters for the piece, re-check.
- If a competitor could post the same sentence, rewrite it.

## Adding to this library

New style: add `styles/<name>.md` using the same sections (when to use, structure, checks, example), add a row to the picker table, and save any source transcript in `/sources`. New platform: copy the section layout of an existing platform file.

## Brands

Before writing for a named brand, read `brands/house-rules.md`, then the brand file. Brand rules override the generic `platforms/` and `styles/` files wherever they differ (hashtags, line breaks, flips, tone).

- ADI Chain and ADI Foundation: `brands/adi.md`, facts in `brands/adi-facts.md`
- Chimera Wallet: `brands/chimera.md`
- GetOn: `brands/geton.md`

Only use facts from a fact sheet, or verify new ones and add them with a source. Deliver final copy as ready-to-paste blockquotes, one per platform.
