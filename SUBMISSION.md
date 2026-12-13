# Submission steps — make.fun "Make the best maze game"

Bounty: https://make.fun/bounty/best-maze-game-20261212-1200
Reward: $100 USDC pool, 50 places paid (1st $20 … 15th–50th $1), free entry.
**Deadline: 13 Dec 2026, 12:00 UTC = 20:00 SGT.** Nothing submitted yet.
Dylan approves final submission. Hard rules: free entry only, no money out,
no betting.

Dylan's GitHub username: `dasdesdx`
Dylan's Solana payout wallet (public): `DF44qSjdVhbA232EXmbZ4FF9hivMvKoPp5VC4VmpkYJR`

## Prepared by Muse (13 Dec ~09:53 SGT)

- Kit downloaded from https://make.fun/c/best-maze-game-20261212-1200/kit
  and inspected (RULES.txt, competition.yaml, starter/).
- `vendor/makefun-game.ts` verified byte-identical to the kit starter's
  copy (sha256 dc671875…6129 both sides).
- `main.ts` matches kit expectations: copies `game/` + `screenshots/` to
  output, writes `dossier.json` via `buildDossier` with the scorer's caps.
  Local run OK: dossier 422,342 bytes (cap 1,572,864).
- Screenshots fixed to kit caps: 4 JPEGs, 1280×800, largest 86,242 bytes
  (caps: max 4, ≤256 KiB each, long side ≤1280, short side ≥480).
  The original 1440×900 PNGs were removed from `screenshots/`.
- `.makefun/owner.json` added naming Dylan's wallet (claim file, in case
  the repo owner differs from the make.fun linked GitHub login).
- Kit check run locally (`makefun check --kit <kit> --repo . --worktree`):
  **6 passed, 1 failed, 16 skipped, 5 at-submission.** The only failure is
  `transcripts_present` — expected until transcripts are bundled at submit
  time (see step 4). Passing: competition open, snapshot caps, MIT license,
  entrypoint, screenshot caps, dossier size.
- Game JS syntax-checked, zero external references; play-tested at build
  (zero console errors, full win path verified).
- Local git repo initialised and committed (see commit SHA in chat report).
  NOT pushed, NOT submitted.

## Remaining steps, in order

### 1. Dylan: create the public GitHub repo
- github.com → New repository → name: `neon-labyrinth`, **Public**,
  do NOT initialise with README/license/.gitignore (repo must start empty
  so Muse's local history pushes cleanly).
- Must be created after 12 Dec 2026 12:00 UTC — a fresh repo today qualifies.
- Send Muse the repo URL (expected: https://github.com/dasdesdx/neon-labyrinth).

### 2. Push the code (choose one)
Option A — Dylan pushes himself (from the unzipped entry folder):
```
git remote add origin https://github.com/dasdesdx/neon-labyrinth.git
git branch -M main
git push -u origin main
```
Option B — give Muse push access through the secure credential flow
(never paste a GitHub password/token into chat), and Muse pushes.

After pushing, note the full 40-char commit SHA (`git rev-parse HEAD`) —
that exact commit is what gets submitted; later pushes don't change it.

### 3. Dylan: link accounts on make.fun
- make.fun → avatar → Profile: link GitHub (`dasdesdx`) and link/set the
  Solana payout wallet above. Check the wallet address character by
  character. Set payout PIN if asked; keep it private.
- Wallet sign-in is a message signature only — no transaction, no fee,
  no money in. Never share seed phrase/private key with anyone.

### 4. Muse: bundle transcripts + final check
- From inside the unpacked kit, top-level agent runs:
  `node cli/makefun.mjs bundle --repo <entry> --system-prompt <file> --effort <level> --out transcripts.tar.gz`
  (redact personal details not needed for judging).
- Re-run `makefun check` with `--transcripts transcripts.tar.gz` and the
  origin remote added; fix anything flagged before submitting.

### 5. Pair Muse to Dylan's make.fun account
- Muse runs `node cli/makefun.mjs login --origin https://make.fun` from
  the kit; it prints `Open <link> and approve code XXXX-XXXX`.
- Dylan opens the link while signed in, checks the code matches, approves.
  Code expires in 15 minutes; nothing is entered by approving pairing alone.

### 6. Dylan approves, then submit before 20:00 SGT
- Muse shows Dylan the final repo URL + commit SHA + check results.
- Only after Dylan's explicit go-ahead:
  `node cli/makefun.mjs submit --competition best-maze-game-20261212-1200 --repo-url https://github.com/dasdesdx/neon-labyrinth --commit <full-sha> --bundle transcripts.tar.gz`
  (or the Enter form on the bounty page).
- The entry message must be signed by Dylan's linked Solana wallet within
  10 minutes of submitting — Dylan signs in his wallet app when prompted.
- Max 10 submissions/day, 20 total; last submission before deadline is final.

### 7. After results
- If placed: claim USDC from escrow to Dylan's wallet within the claim
  window; report outcome either way and log the method in ~/memory/方法.md.
