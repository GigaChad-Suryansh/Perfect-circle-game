# HANDOFF — Perfect Circle Game fixes

## Project goal
The game is already built (single-file `index.html`). Fixes needed:
- Score does not show above ~80%
- First two draws often do not show scores
- Game feels too hard (scoring is strict)

## Current status
- HANDOFF.md + ROADMAP.md initialized.
- Score display fixed (commit 6654db8): removed fragile runtime DOM moves that created `#groupWrap` on first use. Now `#groupWrap` exists in initial HTML and is simply positioned at the fitted centroid every time. This should eliminate missing scores on early draws and high-score cases.
- Scoring softened slightly (exp factor 6.5 → 5.0, coverage threshold 0.92 → 0.90, closure more lenient) so good circles score higher without making it trivial.

## Decisions made
- Keep the single-file structure (`index.html` only) unless a clear need for more files arises.
- Do not change core drawing / circle-fitting algorithm without evidence; only tune scoring and UI display.
- Prefer small, testable commits.
- Pre-create the score UI wrapper in HTML instead of moving elements at runtime (avoids intermittent missing scores).

## Key files
- `index.html` — entire game (canvas, scoring, UI, audio)
- `HANDOFF.md` — this file (source of truth for status)
- `ROADMAP.md` — checklist of remaining work

## Known issues (from user) — status
1. Score UI fails to appear when score > ~80%. → **Fixed** (display path cleaned)
2. First 1–2 draws frequently show no score at all. → **Fixed** (no more first-call DOM rewrite)
3. Scoring is too punishing. → **Softened** (one tuning pass)

## Next actions
1. Manual verification that score always appears after any valid draw (any score level, including first draws).
2. If still too hard/easy after testing, further tune the exp / coverage / closure constants.
3. Confirm best-score persistence and reset flow.
4. Mark remaining ROADMAP items done when verified.

## Notes for next agent
- `window.storage` is used for best-score persistence (non-standard; may be platform-specific). Fallbacks already present.
- Old `positionResultAt` function removed; positioning is now a direct style update on the pre-existing `#groupWrap`.
- Scoring constants are easy to tweak near the top of `evaluateCircle`.
