# Exceptions log - boundary repairs

Every entry records a re-cut of two neighbouring files so each holds exactly its own ayah.
Cut rule: midpoint of the natural silence between the two ayat; where the sheikh runs on with
no pause, the cut sits 15 ms before the onset of the next ayah's first word (no pause, cut at word onset).
Pair total duration is preserved; no audio is deleted.

## 003006 / 003007 (Aal-i-Imraan 3:6 / 3:7)
- Defect: 003007 opened without its first word "هو"; the word sat at the tail of 003006.
- Repair: pair spliced and re-cut at 10.455 s of the pair. 003006 now ends "...لا إله إلا هو العزيز الحكيم"; 003007 opens "هو الذي أنزل عليك الكتاب".
- No pause between the ayat: cut at word onset.
- Durations: 003006 10.67 s (was ~4.3 s), 003007 48.13 s (was ~54.4 s); pair total unchanged.
- Verified by ASR on both new files.

## 007020 / 007021 (Al-A'raaf 7:20 / 7:21)
- Defect: 007021 was missing its opening "وقاسمهما"; it sat at the tail of 007020.
- Repair: pair spliced and re-cut at 23.07 s of the pair. 007020 now ends "...أو تكونا من الخالدين"; 007021 opens "وقاسمهما إني لكما لمن الناصحين".
- 0.10 s of silence before the boundary word: cut at its midpoint.
- Durations: 007020 23.07 s, 007021 10.58 s; pair total unchanged.
- Verified by ASR on both new files.
