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
## 007166 / 007167 (7:166 / 7:167)
- Repair: pair spliced and re-cut at 16.963 s of the pair. 007166 now ends "مَا نُهُوا عَنْهُ قُلْنَا لَهُمْ كُونُوا قِرَدَةً خَاسِفِينَ"; 007167 opens "وَإِذْ دَأَذْنَ رَبُّكَ لَيَبْعَثَنَّ عَلَيْهِمْ إِلَى يَوْم".
- No pause: cut at word onset.
- Durations after: 007166 16.95 s, 007167 19.17 s; pair total unchanged.
- Verified by ASR on both new files.

## 009024 / 009025 (9:24 / 9:25)
- Repair: pair spliced and re-cut at 44.683 s of the pair. 009024 now ends "َهُ بِأَمْرِهِ وَاللَّهُ لَا يَهْدِي الْقَوْمَ الْمَاسِقِينَ"; 009025 opens "لَقَدْ نَصَرَكُمُ اللَّهُ فِي مَوَاطِنَ كَثِيرَةٍ وَيَوْمَ ح".
- No pause: cut at word onset.
- Durations after: 009024 44.67 s, 009025 22.10 s; pair total unchanged.
- Verified by ASR on both new files.

## 010106 / 010107 (10:106 / 10:107)
- Repair: pair spliced and re-cut at 19.236 s of the pair. 010106 now ends "َضُرُّكَ فَإِنْ فَعَلْنَا فَإِنَّكَ إِذًا مِنَ الظَّالِمِينَ"; 010107 opens "وَإِنْ يَمْسَسْكَ اللَّهُ بِضُرٍّ فَلَا كَاشِفَ لَهُمْ إِلَّ".
- No pause: cut at word onset.
- Durations after: 010106 19.22 s, 010107 23.02 s; pair total unchanged.
- Verified by ASR on both new files.

## 011011 / 011012 (11:11 / 11:12)
- Repair: pair spliced and re-cut at 15.131 s of the pair. 011011 now ends "ا الصَّالِحَاتِ أُولَئِكَ لَهُمْ مَغْفِرَةٌ وَأَجْرٌ كَبِيرٌ"; 011012 opens "فَلَعَلَّكَ تَارِكٌ بَعْضَ مَا يُوحَى إِلَيْكَ وَضَائِقٌ بِه".
- No pause: cut at word onset.
- Durations after: 011011 15.12 s, 011012 31.80 s; pair total unchanged.
- Verified by ASR on both new files.

## 014034 / 014035 (14:34 / 14:35)
- Repair: pair spliced and re-cut at 19.963 s of the pair. 014034 now ends "اللَّهِ لَا تَفْصُوهَا إِنَّ الْإِنْسَانَ لَظَلُومٌ كَفَّارٌ"; 014035 opens "وَإِذْ قَالَ إِبْرَاهِيمُ رَبِّ اجْعَلْ هَذَا الْبَلَدَ آمِن".
- No pause: cut at word onset.
- Durations after: 014034 19.95 s, 014035 11.25 s; pair total unchanged.
- Verified by ASR on both new files.

## 014037 / 014038 (14:37 / 14:38)
- Repair: pair spliced and re-cut at 27.775 s of the pair. 014037 now ends "هِمْ وَارْزُقْهُمْ مِنَ الثَّمَرَاتِ لَعَلَّهُمْ يَشْكُرُونَ"; 014038 opens "رَبَّنَا إِنَّكَ تَعْلَمُ مَا نُخْفِي وَمَا نُعْلِنُ وَمَا ي".
- No pause: cut at word onset.
- Durations after: 014037 27.76 s, 014038 15.29 s; pair total unchanged.
- Verified by ASR on both new files.


## 010041 / 010042 (10:41 / 10:42)
- Repair: pair spliced and re-cut at 20.120 s of the pair. 010041 now ends "آخِرُ مَا تَعْمَلُونَ"; 010042 opens "وَمِنْهُمْ مَنْ يَسْتَمِعُونَ إِلَيْكَ أَفَأَنْتَ تُسْمِعُ الصُّمَّ".
- audio moved across the pair: the opening of 10:42 sat inside 010041's tail, not at 010042's head. 010041 was cut where 10:41 ends and the remainder was prepended to 010042.
- Durations after: 010041 20.12 s, 010042 12.40 s; pair total unchanged (within the join).
- Verified by ASR on both new files.

## 019012 / 019013 (19:12 / 19:13)
- Repair: pair spliced and re-cut at 7.435 s of the pair. 019012 now ends "وَآتَيْنَاهُ الْحُكْمَ صَبِيًّا"; 019013 opens "وَحَنَانًا مِنْ لَدُنَّا وَزَكَاةً وَكَانَ تَقِيًّا".
- audio moved across the pair: 19:13's opening sat at 019012's tail.
- Durations after: 019012 7.43 s, 019013 9.03 s; pair total unchanged (within the join).
- Verified by ASR on both new files.

## 013023 / 013024 (13:23 / 13:24)
- Repair: pair spliced and re-cut at 22.640 s of the pair. 013023 now ends "يَدْخُلُونَ عَلَيْهِمْ مِنْ كُلِّ بَابٍ"; 013024 opens "سَلَامٌ عَلَيْكُمْ بِمَا صَبَرْتُمْ فَنِعْمَ عُقْبَى الدَّارِ".
- audio moved across the pair: 13:24's opening sat at 013023's tail. ASR hears 13:23's last word (باب) as a garble; the B side opens exactly on 13:24.
- Durations after: 013023 22.63 s, 013024 16.01 s; pair total unchanged (within the join).
- Verified by ASR on both new files.

## 018053 / 018054 (18:53 / 18:54)
- Repair: pair spliced and re-cut at 14.289 s of the pair. 018053 now ends "وَلَمْ يَجِدُوا عَنْهَا مَصْرِفًا"; 018054 opens "وَلَقَدْ صَرَّفْنَا فِي هَذَا الْقُرْآنِ لِلنَّاسِ مِنْ كُلِّ مَثَلٍ".
- audio moved across the pair: 18:54's opening sat at 018053's tail.
- Durations after: 018053 14.28 s, 018054 14.84 s; pair total unchanged (within the join).
- Verified by ASR on both new files.

## 022005 / 022006 (22:5 / 22:6)
- Repair: pair spliced and re-cut at 80.880 s of the pair. 022005 now ends "وَأَنْبَتْنَا بِهِ مِنْ كُلِّ زَوْجٍ بَهِيجٍ"; 022006 opens "ذَلِكَ بِأَنَّ اللَّهَ هُوَ الْحَقُّ وَأَنَّهُ يُحْيِي الْمَوْتَى".
- audio moved across the pair: 22:5's last phrase sat at 022006's head, so it was moved back onto 022005's tail.
- Durations after: 022005 80.90 s, 022006 10.40 s; pair total unchanged (within the join).
- Verified by ASR on both new files.
