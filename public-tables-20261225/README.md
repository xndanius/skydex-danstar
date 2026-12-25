# Public archive tables, 25 December 2026

Public archive metadata only, for planning searches of distant Solar System objects.

| file | rows | content |
|---|---:|---|
| cadc_hsc.csv.gz | 28322 | all public Subaru Hyper Suprime-Cam raw observations (calibration level 1) at CADC: observationID, target name, proposal id, PI, start time (MJD), exposure time (s), filter, centre RA and Dec (deg), release date. CADC holds no processed HSC images. |
| cfht_mega.csv.gz | 271580 | all public CFHT MegaPrime raw exposures of 60 s or longer at CADC, 2003-2026 (one TAP query per year): observationID, run/proposal id, PI, object name, MJD, exposure time (s), filter, RA, Dec (deg), release date. |
| decam_ecl.csv.gz | 103394 | DECam frames of 60 s or longer within 15 degrees of the ecliptic, public by 25 Dec 2026 (NOIRLab Astro Data Archive lists to 20 Dec 2026): md5sum, date, MJD, RA, Dec (deg), filter, exposure time (s), program, release date. |

Source: CADC TAP service (caom2) and the NOIRLab Astro Data Archive. Danielius Stasiulis.
