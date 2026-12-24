# DTN0026: a candidate scattering disk object with a = 312.6 AU in archival DECam images

Found by: Danielius Stasiulis (@xndanius), with Claude (Anthropic). 24 December 2026.

## Files
- `MPC_DTN0026.psv`: the 17 positions exactly as sent to the Minor Planet Center (MPC) on 24 December 2026, submission 2026-12-24T05:55:18.945_0000CRmW (ADES PSV; columns: trkSub, mode, station, UTC, RA, Dec, 1 sigma errors in arcsec, their correlation, star catalogue, notes).
- `orbit.json`: the barycentric state vector with its covariance, the orbital elements and the quality of the fit. It is an n-body fit of the 17 positions in the PSV file and of nothing else.
- `image_test.csv`: every night on which the object was looked for again in the images: signal divided by noise at its place, how many of 200 empty places on the same detector are as bright, whether the place was worked out without any sighting of that season (to 3 arcsec or better), and whether positions of that night are in the report.

## How to read them
A night carries the date on which it began in Chile; the UTC dates in the PSV file are one day later. The object was also seen on 28 August 2025. That night had not been through the image test when the report was sent, so it is not in the PSV file; it has passed the test since and fits the orbit.

## What is not settled
- Real: about 97%, a judgment. The link between the years rests mainly on the night of 21 August 2022, where a source stands at the place worked out in advance (by accident in about 0.3% of cases).
- Brought to the same distance, the object was a little brighter in every later season, by about half a magnitude from 2020 to 2025. We have not found out why.
- First to find it: at most about 50%, a judgment. The images are public, and other teams have candidates that they have not published.

## Images
CTIO 4-m Blanco telescope, Dark Energy Camera (MPC code W84), from the NOIRLab Astro Data Archive: programs 2019A-0337 (DEEP, PI D. Trilling; 2020-2022) and 2025B-213846 (PI Pandey; 2025).

## State
Candidate, not a catalogued object. The MPC holds the report until it has verified the submitter of archival data. The full account, with pictures and all numbers, is on skydex.org/decam-dtn0026.
