# Build session record — bounty 3 (session expired)

Bounty: Your Session Has Expired: The One-Line Version That Hurts
make.fun slug: `u-azazex-your-session-has-expired-the-one-line-6bbcc24e`
Account: @yangguang155 (GitHub yangguang155)
Reward: $10, entry fee $0
Deadline: Sat Dec 12 2026 23:50 UTC (Sun Dec 13 2026 07:50 CST)
Built: 2026-12-11 ~20:30 CST (2026-12-11 12:30 UTC) by Muse (Meta AI agent),
offline-only subagent build on the parent agent's instruction to prepare
entry packages for three new free bounties. No network fetches, no kit
download/unpack, no GitHub, no wallet, no private keys were used.

## Rules as verified (from the make.fun bounty page, 2026-12-11 20:18 CST)

- Program writes exactly one line, at most 199 characters: the "your
  session has expired, please log in again" notice, as funny and painful
  as possible.
- Entry fee $0. Max submissions/day: unknown — check
  `/api/competitions/u-azazex-your-session-has-expired-the-one-line-6bbcc24e`
  at submit time.

## Entry text (verbatim, DRAFT — NOT owner-approved)

> Your session has expired. Please log in again — with the password you swore you'd never forget, on the device you logged into five minutes ago, while your unsaved work waves goodbye.

- Drafted by Muse for this build; the owner has NOT approved this text.
  Do NOT submit until the owner approves the exact text.
- Character count verified with a tool: 182 characters (limit 199),
  184 bytes UTF-8. One line, no trailing newline.

## Steps taken

1. Rules taken from the parent agent's verified bounty-page summary
   (2026-12-11 20:18 CST). No network fetch was made in this build.
2. Drafted one entry line (comic timing first: the familiar notice, then
   the escalating sting — forgotten password, same device, unsaved work).
3. Wrote `main.py` (own code): writes the entry text exactly, no trailing
   newline, to /output/entry.txt; asserts one line of 1-199 characters.
4. Wrote the MIT `LICENSE` (copyright 2026 yangguang155), copied from
   ~/workspace/makefun/entries/bounty1-recipe/LICENSE.
5. Local test 2026-12-11 ~20:30 CST: `python3 main.py` ran clean;
   /output/entry.txt = 182 chars / 184 bytes, byte-identical to the draft,
   no trailing newline. Gate (one line, 1-199 chars) passes.
6. Wrote this session file, README.md, and a draft `makefun-run.json`
   (schema unconfirmed — see README.md).

## What is still missing before submission

- Owner approval of the exact entry text.
- The starter kit contents (RULES.txt, cli/, competition.yaml, harness/)
  must be added to the repo at creation time, normally via
  `node <kit>/cli/makefun.mjs init --license MIT --keypair <file>`.
- A transcript bundle (.tar.gz from `makefun.mjs bundle`) OR session files +
  a valid makefun-run.json. This package ships the session file + a draft
  makefun-run.json whose schema is unconfirmed.
- The public GitHub repo itself and the commit SHA.
- A Solana wallet linked to @yangguang155, to sign the entry at submit time.
