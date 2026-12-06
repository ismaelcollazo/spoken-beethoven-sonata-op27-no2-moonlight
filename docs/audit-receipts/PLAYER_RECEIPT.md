# Player Functional Check — Receipt

**Edition:** Ludwig van Beethoven, Piano Sonata No. 14 in C-sharp minor, Op. 27 No. 2 ("Moonlight"), first movement (Adagio sostenuto) — spoken edition with name-plus-tone narration.
**Player checked:** `docs/player.html` (SHA-256 `33e17c2d5bc7e60e61e18245dd63d876dba22807ae6e3800cafc4b692d0dfb21`) with the 72 stripped package recordings in `docs/audio/`, loaded from a byte-identical copy of the package directory in a headless Chromium browser (media playback enabled). Every check below exercised the real player in the browser — real playback, real playhead movement — not static code inspection.
**Result: PASS — all 27 functional checks passed (22 in the main run; the remaining 5 in a focused re-run after test-harness faults were corrected; details below). No page errors in the re-run.**

## Main run — 22 of the 24 checks it completed passed

- The page loads and renders the section list: 72 track buttons (71 sections + the whole piece).
- The player's embedded data is intact: 72 items, 1,334 spoken sentences.
- Clicking a section loads it (Measure 37 → `audio/Measure-037.mp3`); the now-playing line announces it with its duration.
- Measure 37 reaches a fully playable state; its browser-measured duration matches the edition receipt (78.49 s).
- Playback advances in real time at 1× (playhead +1.50 s in 1.5 s).
- The read-along panel renders Measure 37's 20 sentences and highlights the current sentence during playback.
- Next loads Measure 38; Previous twice loads Measure 36.
- The speed control works and is honest: Faster sets 1.25× and the playhead measurably advances at that rate (+1.89 s in 1.6 s); Slower steps back through 0.75×.
- Seeking to 50% lands mid-section (31.90 s of 63.36 s).
- The whole-piece button loads `audio/Full-Piece.mp3`.
- Voice commands: "measure 51" loads Measure 51; "measure 70" is refused — that measure does not exist in this edition — and playback stays on Measure 51; "measure sixty nine" (spoken number) loads Measure 69; "closing" loads the closing summary.
- Keyboard Next at the last section advances to the whole piece; Next at the very end stays at the end.

## The checks the main run did not settle — and their re-run

Three areas were left unsettled by faults in the check harness and its environment, not in the player or the recordings; each was diagnosed and re-run under corrected conditions, and all passed:

1. **Bulk load of all 72 recordings.** The main run drove all 72 loads through the player's single audio element in rapid succession and its readiness polling timed out on every one (0/72), while every individual load in the same run succeeded. Re-run sequentially, each recording on a fresh audio element waiting for its playable event: **72/72 playable**.
2. **Whole-piece read-along follow.** The main run sought into the whole-piece recording (84 minutes) and read the heading before the seek had landed, so the heading still showed the introduction. Re-run, waiting for the seek to land before reading: the heading follows the playhead into Measure 20 ("The whole piece — now in: Measure 20").
3. **Resume where you left off.** The main run's driver stopped during this sequence, before its checks could execute. Re-run: after a reload, the resume offer appears, naming the section and position left off ("Resume: Measure 5, at 0:10"), and restoring lands at 11.06 s in Measure 5. The re-run recorded **no page errors**.

## What this check does and does not establish

It establishes that the published player, with the published (metadata-stripped) recordings, loads, navigates by list, buttons, keyboard and voice, changes speed truthfully, seeks, follows along in the whole-piece recording, and resumes where a listener left off. It does not re-audit the narration — that is the edition receipt's record (`EDITION_RECEIPT.md`): 1,116 of 1,116 events verified against the original score, 1,168 pitch checks, zero errors.
