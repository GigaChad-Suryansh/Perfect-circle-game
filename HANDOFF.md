# HANDOFF — Perfect Circle Game fixes

## Project goal
The game is already built (single-file `index.html`). Fixes needed:
- Score does not show above ~80%
- First two draws often do not show scores
- Game feels too hard (scoring is strict)

## Current status
- Repo contains only `index.html` (complete game), empty `ROADMAP.md`, and `.autoswitch/` metadata.
- No prior agent commits or code changes.
- HANDOFF.md and ROADMAP.md being initialized now.

## Decisions made
- Keep the single-file structure (`index.html` only) unless a clear need for more files arises.
- Do not change core drawing / circle-fitting algorithm without evidence; only tune scoring and UI display.
- Prefer small, testable commits.

## Key files
- `index.html` — entire game (canvas, scoring, UI, audio)
- `HANDOFF.md` — this file (source of truth for status)
- `ROADMAP.md` — checklist of remaining work

## Known issues (from user)
1. Score UI fails to appear when score > ~80%.
2. First 1–2 draws frequently show no score at all.
3. Scoring is too punishing (hard to get high %).

## Next actions
1. Initialize ROADMAP checklist.
2. Diagnose score-display bugs (DOM positioning of `#resultLayer` / `#groupWrap`, early-draw edge cases).
3. Fix display so score always appears after a valid draw.
4. Soften scoring slightly so the game is less punishing while still rewarding good circles.
5. Test and commit each fix.

## Notes for next agent
- `window.storage` is used for best-score persistence (non-standard; may be platform-specific). Fallbacks already present.
- Result positioning code in `positionResultAt` is fragile (DOM moves on first call). Likely related to missing scores.
