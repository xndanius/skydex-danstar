# DTN0027 and DTN0028: two candidate cold classical Kuiper belt objects in archival DECam images

Found by: Danielius Stasiulis (@xndanius), with Claude (Anthropic). 24 December 2026.

## Files
- `MPC_DTN0027_0028.psv`: the 36 positions exactly as sent to the Minor Planet Center (MPC) on 24 December 2026, submission 2026-12-24T11:59:36.399_0000CRpL (ADES PSV; columns: trkSub, mode, station, UTC, RA, Dec, 1 sigma errors in arcsec, their correlation, star catalogue, notes).
- `orbits.json`: for each object the barycentric state vector with its covariance, orbital elements, and the quality of the fit. Every orbit is an n-body fit of the positions in the PSV file and of nothing else.
- `image_test.csv`: every night on which the images could show the object: signal divided by noise at its place, how many of 200 empty places on the same detector are as bright, the number of exposures added, whether the place was worked out without any sighting of that season (to 3 arcsec or better), and whether positions of that night are in the report.
- `poster_DTN0027.png`, `poster_DTN0028.png`: for each object its orbit to scale with those of the planets, its signal on every night, and the object itself on three nights.

## How to read them
A night carries the date on which it began in Chile; the UTC dates in the PSV file are one day later. Two more nights gave no answer for DTN0028 and are not in the table: 5 September 2021 (S/N 3.1 from 51 exposures, too short for an object this faint) and 25 October 2025 (S/N 4.0, but 3 of the 200 empty places are as bright).

## What is not settled
- Real: over 99%, a judgment.
- First to find them: at most about 50%, a judgment. Other teams hold objects from the same images whose positions are not public.
- The teams that hold such objects are the DEEP survey, whose images most of these are, and Brian Jordan, whose list of 24 December 2026 (skydex.org/outer-solar-system-decam-euclid-survey) gives no positions for 34 of its 40 objects.

## Images
CTIO 4-m Blanco telescope, Dark Energy Camera (MPC code W84), from the NOIRLab Astro Data Archive: programs 2019A-0337 (DEEP, PI D. Trilling; 2019-2022) and 2025B-213846 (PI Pandey; 2025).

## State
Candidates, not catalogued objects. The MPC holds the report until it has verified the submitter of archival data. The full account, with pictures and all numbers, is on skydex.org/decam-dtn0027 and skydex.org/decam-dtn0028.
