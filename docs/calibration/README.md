# Calibration data for rules.py

`2026-12-01.tsv`: 45 labelled snapshots taken with `workshop.html?kalibrasi`
(numbers only, no photos). Columns: hook-hand ratio (thumb 4 to index 8 over
palm 0 to 9), index bend in degrees, and the same for the yarn hand (thumb 4 to
middle 12).

Result used in `rules.py`:
- PEGANG HAKPEN: correct 0.06-0.20, wrong 0.49-0.61, so `JARAK_MAKS = 0.35`
  (5/5 correct pass, 3/3 wrong rejected). Bend did not separate them: `SUDUT_MIN = 0`.
- Slip knot, chain, single crochet: correct poses ranged 0.03-1.79 while
  stitching, so these levels only require both hands in view; the coach judges.
- Yarn hand: correct and wrong overlapped, so its rules stay off.

`2026-12-01-recordings.json`: export from the calibration panel (18 short
recordings with per-frame landmarks for both hands, tagged by phase and
sub-step, plus 19 snapshots). Landmarks only; no video or photos.
