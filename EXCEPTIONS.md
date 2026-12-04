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

## 009062 / 009063 (9:62 / 9:63)
- Defect: 9:63's opening sat at 009062's tail while 009063 started mid-ayah, so the words 'ألم يعلموا أنه من يحادد الله ورسوله' existed only inside 009062 and the two files overlapped on 'فأن له نار جهنم'.
- Repair: 009062 cut at 16.117 s, now ends "...وَرَسُولُهُ أَحَقُّ أَنْ يُرْضُوهُ إِنْ كَانُوا مُؤْمِنِينَ" (end of 9:62). 009063 rebuilt from 009062's tail (16.117 to 25.72 s) joined to 009063 from 3.595 s, so it opens "أَلَمْ يَعْلَمُوا أَنَّهُ مَنْ يُحَادِدِ اللَّهَ وَرَسُولَهُ فَأَنَّ لَهُ نَارَ جَهَنَّمَ خَالِدًا فِيهَا...".
- The duplicated overlap on the join (4.84 s, heard twice) was removed; no word was dropped: 009063 now transcribes 16 words against 16 in the ayah text, 009062 12 against 12.
- Durations after: 009062 16.12 s, 009063 15.55 s (pair total was 36.50 s, now 31.67 s, the removed part being the duplicated overlap).

## 003083 / 003084 (3:83 / 3:84)
- Defect: 003083's tail ran on into the opening of 3:84 ("قل آمنا بالله وما أنزل علينا...") while 003084 started mid-ayah at "وإسحاق ويعقوب والأسباط", so 3:84's opening was cut in half across the pair and the middle overlapped.
- Repair: 003083 cut at 11.393 s, now ends "...وَالْأَرْضِ طَوْعًا وَكَرْهًا وَإِلَيْهِ تُرْجَعُونَ" (end of 3:83). 003084 rebuilt from 003083's tail (11.393 to 26.40 s) joined to 003084 from 3.50 s, so it opens "قُلْ آمَنَّا بِاللَّهِ وَمَا أُنْزِلَ عَلَيْنَا وَمَا أُنْزِلَ عَلَى إِبْرَاهِيمَ وَإِسْمَاعِيلَ..." and runs unbroken to the end of 3:84.
- The duplicated overlap on the join (4.52 s) was removed; no word was dropped: 003084 now transcribes 29 words against 29 in the ayah text, 003083 14 against 14.
- Durations after: 003083 11.39 s, 003084 28.61 s (pair total was 44.52 s, now 40.00 s, the removed part being the duplicated overlap).

## 018000 (basmala of Al-Kahf) and 019000 (basmala of Maryam)
- Defect: both files began after "بسم", so the first word of the basmala was missing. 018000 was 2.86 s and 019000 2.38 s, with only the tail of the basmala audible.
- Source: the continuous Hassan Saleh murattal master on the mp3quran CDN (reciter 299, Hafs, murattal): https://cdn.mp3quran.net/audio/hassan-saleh/r1/018.mp3 and .../019.mp3. In the master the surah 18 basmala runs 0.00-3.42 s and the surah 19 basmala 0.00-3.00 s, four words each, with the first ayah starting immediately after.
- Repair: both files rebuilt from the master's basmala alone, nothing else taken from the master. No padding added; no isti'adha included (the master's surah 19 head has none, and the isti'adha belongs to al-Fatiha in this repo).
- Durations after: 018000 3.42 s, 019000 3.00 s. Both transcribe as four words, "بسم الله الرحمن الرحيم".

## 009096 (9:96) - checked, no repair
- The word-count flag was model under-transcription, not truncation. In the master, 9:96 runs 1928.64-1940.44 s, which is 11.80 s, and the file is 11.86 s; all fourteen words are inside that span. The small model swallowed "ترضوا عنهم فإن" into a single 3.66 s token, which is why it counted eleven.
- The file's last 0.94 s transcribes as nothing at all, and 009097 opens on "الأعراب أشد كفرا ونفاقا" from its first sample, so nothing of 9:97 sits at 009096's tail. Nothing was cut.
