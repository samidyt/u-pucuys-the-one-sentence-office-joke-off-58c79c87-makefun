# Build notes — "The One-Sentence Office Joke-Off"

- Bounty: https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87
- Slug: `u-pucuys-the-one-sentence-office-joke-off-58c79c87`
- Prize: $2, 1 paid place. Entry fee $0 (free).
- Deadline: Fri, 11 Dec 2026 04:45 WIB.
- Sponsor: pucuys (unverified). Category: Growth.
- Build session: Fri 4 Dec 2026 ~08:54–09:10 WIB.
- Kit: `~/workspace/makefun/u-pucuys-the-one-sentence-office-joke-off-58c79c87-kit/`
  (tarball `u-pucuys-the-one-sentence-office-joke-off-58c79c87-kit.tar.gz`,
  8,587,166 bytes, from `https://make.fun/c/u-pucuys-the-one-sentence-office-joke-off-58c79c87/kit`).
  Kit bundle sha256 (kit.json): `b86c5e1f46a57278e7c85f2cc579d8a88d4b26fc9e078cf771d0bb053eb7e947`.

## Chosen entry line

> I brought my own mug to work to save the planet, and now it's the only thing in this office that isn't disposable, including me.

- **128 characters** (128 bytes, ASCII only), exactly one sentence, not only whitespace — gate 1–199 PASS.
- Against the judge's brief, in its own order:
  1. Plainly office life: work / office named outright.
  2. Genuine laugh: setup (virtuous reusable mug) pays off in a surprising turn — "isn't disposable" flips from mug to speaker; the joke lands on the last two words, "including me".
  3. Original: no "could have been an email", no Mondays, no synergy, no pizza party, no printer jam, no coffee cliché.
  4. Clear on one read: setup -> turn -> punchline in one breath.
  5. No waste: 128 chars, every clause pulls toward the laugh.

## Alternates considered (all gate-checked in head, 1–199 chars)

1. "The Wi-Fi went down for ten minutes and we all just stared at each other like strangers locked in an escape room with no puzzle." (139) — good image, but the punchline is softer (no twist, just a simile).
2. "I asked IT for a second monitor and they sent me a mirror, which honestly shows me working harder than any spreadsheet ever has." (138) — cute twist, but the mirror gag is a known shape.
3. "My out-of-office reply says I'm on holiday, my calendar says I'm in a meeting, and my Slack status says I'm crying, so at least one of us is honest." (161) — three-way contradiction is funny but wordy and the punchline is a shrug.
4. "I finally cleaned out my inbox, and the only thing left was an email from 2019 asking me to clean out my inbox." (107) — recursive and cute, but gentle, no real punchline.
5. "My manager calls me a rock star, which is generous, because rock stars get paid and I get a pizza party once a quarter." (127) — pizza-party-instead-of-raise is a known meme; ruled out as stock.

No collision with sibling entries: grep across the makefun workspace found no sibling using a mug / disposable line (only unrelated matches in node_modules and bundle-inspect context files). Entry texts of other entrants are withheld by the API, so no collision check against the live field was possible.

## Rules understood (RULES.txt read first)

- Entrypoint `main.ts` at repo root; program writes one line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR` locally). Node 22.18+ runs the TS as-is; grader runs Node 22.23.4.
- Sealed gate: UTF-8 text of 1–199 characters, not only whitespace. Only a valid entry goes before the judge.
- No local grader exists (RULES.txt: "There is no local grade of this competition: the server grades every entry").
- Blind rounds: nothing judged at submit; 3 rounds, last is the final at the deadline. **Next round: 2026-12-06T08:25:08Z (15:25 WIB 6 Dec).** Each round judges entries received by its cutoff whose grade has finished. Submit a better entry before then to move up.
- Final heat: top 500 on the dev board (while blind rounds run, the latest judged round's standings) go on; 3 Swiss rounds + playoff among top 3. While no more than 500 entrants are rated, every entry that passed the gate goes on.
- 3 fixed house texts judged alongside entries in every heat; an entry byte-identical to one of them shares its rate and never enters the playoff.
- README must carry the three live make.fun badges; GitHub About needs website on make.fun + topic `makefun`.
- Pre-submit check (main agent's job): `node cli/makefun.mjs check --kit . --repo <repo> --transcripts transcripts.tar.gz` from the kit dir.
- No fee, no wallet touched, no funds/capital required (text-only bounty).

## What was completed

1. **Kit fetched and extracted** — see above. RULES.txt read first; kit.json bundle sha256 recorded.
2. **Repo created** — https://github.com/samidyt/u-pucuys-the-one-sentence-office-joke-off-58c79c87-makefun (public, verified via `gh repo view`).
3. **Entry files written in the repo clone (3 genuine passes on main.ts):**
   - Pass 1: `main.ts` written — JOKE constant, gate self-check (1–199 chars, non-whitespace, single line, exactly one sentence), writes `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR`).
   - Pass 2: real edit — added `officeLife` (office anchoring), `freshness` (refuses stock office clichés), and `punchline` (twist must land in the final clause) self-checks.
   - Pass 3: real edit — judge-criteria rationale in the header comment; byte-exact write (no trailing newline) with byte count in stdout.
   - `README.md` with the three live make.fun badges, the line, why it wins, run instructions.
   - `BUILD-NOTES.md` (this file) with bounty facts, judge brief, chosen line reasoning, alternates, verification notes.
   - `.makefun/owner.json` = `{"wallet":"2hQpcsZ6L7b83LxfDam8pHLD4LjFUxNtQKgM5SijE788"}` (same wallet as sibling entries).
   - `LICENSE` — standard MIT text.
   - `.gitignore` — `out/`.
4. **Verified locally** — `MAKEFUN_OUTPUT_DIR=out node main.ts` run twice (Node v24.22.1); `out/entry.txt` byte-identical across both runs (cmp clean), exactly the chosen line. Standalone Python gate check: 128 chars / 128 bytes, 1 line, non-whitespace, exactly one sentence, gate 1–199 PASS.

## Left for the main agent

1. Bundle transcripts, run `node cli/makefun.mjs check --kit . --repo <repo> --transcripts transcripts.tar.gz` from the kit dir, then submit. Do NOT bundle/check/submit from this build session.
2. Blind-round cutoff: next round 2026-12-06T08:25:08Z (15:25 WIB 6 Dec) — submit before then so the entry is judged in round 1.
3. Note: this bounty runs blind rounds — no rank/score shows until results are published; own rank/score per round at GET /api/competitions/u-pucuys-the-one-sentence-office-joke-off-58c79c87/rounds.
