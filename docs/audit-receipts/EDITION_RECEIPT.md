# Audit Receipt — Spoken Edition: Beethoven, Piano Sonata No. 14 in C-sharp minor, Op. 27 No. 2 ("Moonlight"), First Movement (Adagio sostenuto)

**Verdict: PASSED — ZERO ERRORS.**

This is the public form of the audit record for this edition: the
verdict, what was checked, the counts, and the delivered-file hashes.
The audit was completed on December 5, 2026.

## The edition

A spoken edition of the first movement of Ludwig van Beethoven's
Piano Sonata No. 14 in C-sharp minor, Op. 27 No. 2 — the Adagio
sostenuto, known as the "Moonlight" movement: the complete score
narrated aloud — an introduction, measures 1–69 one by one, and a
closing summary — so the piece can be studied by ear, section by
section, and heard whole. The movement has no pickup measure and
no repeats; it is narrated once through, in order. The narration
is read by one steady synthetic voice.

This is a **name-plus-tone** edition: every named note is also
sounded. As each note is named, its tone is played at the note's
true pitch — a single note on its own, a chord as one chord.
Rests carry no tone, and notes that continue a tie are neither
named nor sounded, as the narration rules provide.

The movement's right-hand arpeggio voice is built on triplets
throughout: every triplet group is announced once, at its first
note, and every note of the group keeps its spoken duration. The
score's printed fingerings are carried in full — the single
numerals, and the finger-change pairs (55 of them, where the
printed fingering changes on a held note), spoken in the form
"finger five to four". Where a voice's notes are printed in the
opposite staff, the narration keeps the voice's own order and
announces the crossing once, at its first crossed note — nine
such announcements in all. The printed performance instructions
are carried in place, in the score's own words and spelling —
including the composer's Italian directions at the first measure
and the "attacca subito il seguente" at the last.

The source is an edition of the score published by the Mutopia
Project (Mutopia-2007/02/11-276): a LilyPond typeset by Stewart
Holmes with Chris Sawer, after the Berners edition of 1908
(edited by A. Winterberger), licensed by the typesetters under
Creative Commons Attribution-ShareAlike 2.5. The composition
itself is public domain (Beethoven died in 1827). The narration
was verified against that edition of the score.

## What was checked

- **The narration against the score, before recording.** Every
  event the narration speaks was checked against the score,
  event by event, in score order, by independent extractions
  that share no code with the builder, cross-checked against
  the score's own rendered note data: 1,116 score events
  (956 notes, 106 chords, 17 rests, 28 spacers, 7 clef changes,
  2 key signatures), and every one of them confirmed — note
  kind, position, voice, pitch, duration, triplet grouping,
  fingerings including all 55 finger-change pairs, dynamics,
  expression words, phrase marks, ties, and the cross-staff
  announcements.
- **The tones against the score.** Which tones should sound,
  and where, was derived independently from the score and
  compared against the tones in the recordings: 1,053 tone
  events expected, 1,053 present, in the same order, with no
  missing tone, no extra tone, no wrong pitch set, and no
  wrong grouping.
- **The tones measured in the delivered recordings.** Every
  tone event was measured in the delivered recordings
  themselves (spectral measurement of each tone's steady
  portion): 1,053 tone events, 1,168 pitch checks — one for
  every named note, counting every note of every chord — with
  **0 errors** and a worst deviation of 0.02 cents from the
  equal-temperament pitch of the named note (tolerance ±25
  cents). In every chord, each named pitch was found present,
  and no tone carried a strong unexplained pitch.
- **The finished recordings against the score, after
  recording.** Every recording was independently transcribed
  and checked against the verified narration, sentence by
  sentence (1,334 sentences; 2,668 sentence checks in all).
  Every sentence was confirmed by at least two
  independent transcription checks; the 46 checks that fell
  below the confirmation threshold, covering 40 sentences,
  were each re-heard on the exact audio slice by a further
  check and adjudicated — every one confirmed, none left
  under-confirmed, and no check, at any grain, heard a
  different pitch, number, finger, dynamic, or word of
  substance.
- **Place-keeping.** Each section opens by announcing its
  measure; every measure is individually playable, each file
  containing exactly its own measure's events; and the closing
  summary's statement of the playing order and of what was not
  carried was confirmed against the recordings.
- **The delivered files.** Every delivered file was
  hash-checked (hashes below).

## Findings

- **Tuplets are carried, and proven here.** The earlier spoken
  editions contained no tuplets; this movement is built on
  them. All 269 triplet groups of the arpeggio voice, and the
  scaled triplet runs of measures 60–67, are announced and
  were verified — group by group — against the score.
- **A fact of the source, carried openly.** The arpeggio
  voice's music ends before the movement does: in measure 67
  that voice totals two beats, and measures 68–69 have no
  arpeggio content — the closing measures belong to the melody
  and the left hand. This was confirmed against the score's
  own rendered note data and is narrated exactly as printed.
- The closing summary states what in the source was not
  carried into the narration: the beaming and stem direction
  of the notes; the fingering numerals' placement offsets and
  all other engraving offsets; the source file's playback
  tempo directive, which the edition's file sets but does not
  print — it is not a printed marking; and the typesetter's
  footer, license line, and tagline furniture. Nothing else
  printed in the score was excluded.
- Scope note: this movement contains no repeats, no da capo,
  no ornaments, no grace notes, and no trills; this receipt
  makes no claim about them. (Tuplets, finger-change
  fingerings, cross-staff printing, phrase marks, fermatas,
  clef changes, and second voices all occur in this piece and
  are covered above.)

## Delivered recordings

71 sections, plus the complete recording of the whole movement.
The sections total 5,044.19 seconds at the precision shown
below; the complete recording runs 5,044.15 seconds (84 minutes
4 seconds) — it is the joining of the section recordings, and
their decoded lengths agree with it to within a hundredth of a
second. SHA-256 hashes:

| File | Seconds | SHA-256 |
|---|---|---|
| 00-Header.mp3 | 15.06 | 040796542a0da299abc3d17858dfec80fc269d8f72fd718ad4461e5ffcc5edc6 |
| Measure-001.mp3 | 70.17 | 82bad72a659b3f14edd4bffdfc5a6a6fa4a57af65bc1a271964ad28864d544bc |
| Measure-002.mp3 | 52.83 | 354faf54c02bdb9cd9576dd9cc9d0de95a1d631934fc96cdb78269c415816ebc |
| Measure-003.mp3 | 71.01 | e8f8550427be813d3026127756224b1f9ce88e14ac6d96ff8fe590d516954815 |
| Measure-004.mp3 | 73.65 | 3da3a876e8b3dcba96585b57ca75a8e43cbcd79e279956b6ca408ab34e6a251d |
| Measure-005.mp3 | 88.31 | 0792945adebfa4594a5f49cd236f7187909f18aa00b5eb19d5cc4d62cc88f953 |
| Measure-006.mp3 | 68.13 | 5c1f59dd8ac507e06729748b23d3e01f845053e61652cfeda81cd0d18b465847 |
| Measure-007.mp3 | 72.35 | 6518f297e49d957cbc34f3d6f4e90f3ebf33cb241343d70859e2d88a38099d40 |
| Measure-008.mp3 | 76.05 | 86ca8425c5f5767dd930e5cc7c0bb17a3cc0b3581854aea4f2e56dcaaef67ff5 |
| Measure-009.mp3 | 58.34 | fc41ba645a00146344064cd691c06daf9a1c94add082b8c1f7cf0e376d7dd095 |
| Measure-010.mp3 | 62.47 | b200a9c9b00581058673e4f8a77ce529d9d332a9cffa88d0cfa0eed1554bf3f4 |
| Measure-011.mp3 | 65.40 | ff335fffc5f8b51bda3fa4e79c6f5d338565c500635f2cfd38cc857f01b90666 |
| Measure-012.mp3 | 83.94 | 69ac981703852b4507b25fa716aa160f22f48dea16cb44bcda99ee2db9e8fba2 |
| Measure-013.mp3 | 80.23 | 171491129355c11448c1e620da44909c8561081fb6e603dd800c925791a2122d |
| Measure-014.mp3 | 70.34 | 7ddabade06d884f8c229892bd37378d9ef82b5891550daceb14d64e21d81123d |
| Measure-015.mp3 | 70.21 | 95227d2fbff1b12fb74e41a875232e3227937e7cc39d4daca678dfb719beeec3 |
| Measure-016.mp3 | 77.67 | d532f1b8410adc1c80acb9a5c2864e6f38259380658c45d912dc74403a95b9db |
| Measure-017.mp3 | 67.75 | d0f7d2ce488a807813974ff1c6c7a6e4e15e158cb99c100f9c06ca8b5018f180 |
| Measure-018.mp3 | 72.58 | e01488dba6f01e38a5953f70807a2c57f4332a57f97561072f4df59eb59ad803 |
| Measure-019.mp3 | 69.80 | ffac29bcace6b476312cd6568b4def02340a0a4794407ced5d78da6a5ed1b629 |
| Measure-020.mp3 | 70.81 | 8c22308154427e630a2ac99b6d62226811fb6485d1571e337b9f5deafa3b0e07 |
| Measure-021.mp3 | 76.58 | 150cb3c1525c2f6354bd8cef22b11269fd82061c1615a36f10f2dd156ce2dedf |
| Measure-022.mp3 | 76.66 | c3e742fa59988449d43d32b6daef16f6af241b7131870153ac8d95f8a6685d90 |
| Measure-023.mp3 | 81.19 | c6e10a8bdf1aaa5647b1781f3767697a483bb78ce5c74c9898c496ebbbf1d459 |
| Measure-024.mp3 | 67.13 | 774e084ed72a01e542a16f6da4b309eb88ba6beb7f5d8877950b4beeddbe253f |
| Measure-025.mp3 | 86.69 | 440851f86b213f2bd8c584c894f2d66166c83d303c20ee913396526fbf978942 |
| Measure-026.mp3 | 78.46 | 9512155fc93968d1d92c31dc3e4ab289ae401b8aeaa1f048542d1ac617038dd6 |
| Measure-027.mp3 | 92.31 | e622b5c16378f141f1ad83a7bc81153e56d77bf686cda1989992aab029c44809 |
| Measure-028.mp3 | 74.60 | 99e5769c2d1f0abb4a365deb5178694220cf1aaa6fd14c04454292ed68d36cbb |
| Measure-029.mp3 | 75.02 | b061f7ece643e2af8a1bddad6ef0f3766d08c0c127f5552944922989779b7818 |
| Measure-030.mp3 | 71.52 | 20ad8c1712e68de3db1db10ec48f1d45a73869afcccf6fac8371c10568f2a226 |
| Measure-031.mp3 | 71.70 | 91520eba6de67fc7461f9cdcef0e9b585626f7395b3e5a3ded6db6245b33e3b5 |
| Measure-032.mp3 | 66.20 | 98c027623ba5bb1be6dadfefce8dcd23047b7354cce7aaa511fe867b47c4180a |
| Measure-033.mp3 | 72.40 | 94d53186139f3561c0f564732dda84f28f2921c16058c3568b6d5a5d8867d288 |
| Measure-034.mp3 | 72.36 | 164e22dabda89d0985801b797047f5b0de5fd2eef1f78797aa6ab7da9f0f06a9 |
| Measure-035.mp3 | 73.47 | 52bd2534283ef9680d3621fd80b98bac2d86ca1325b90016806416fd4a81f057 |
| Measure-036.mp3 | 63.36 | 88e944dee402a96a0506c392bf8fa067a56a4f4e4677a892b1e8f7392d987a55 |
| Measure-037.mp3 | 78.49 | f63a9e5fe35ccf4c85b169e04e2c55b17d8cd229edc6fdb14a91d5c3d2afab71 |
| Measure-038.mp3 | 71.20 | b67d8afe7faa525ff07091e996ab23169a139a546428ecedbb5c4a250a21e8db |
| Measure-039.mp3 | 70.95 | fa0040ac685064c552bc920c0237235484badc63470113e7a96281c0279a89a1 |
| Measure-040.mp3 | 67.71 | 0f6d7601e91dc5681e41da21c36f4d4752dfac3924d3eb9521b375210bb235ad |
| Measure-041.mp3 | 63.71 | 3c66c3c0fd6581e494f1e62351458905b4be76f1b73c36ec1a93b0f029fe13c7 |
| Measure-042.mp3 | 73.29 | cc7b422aa5d9aa9714506ad6d143c72dd61a99cae3592d8335aaa8ff7055f6e8 |
| Measure-043.mp3 | 68.48 | b21619cf3612888f138f145229440845cad9810435e7cf11b759b5448cc9987b |
| Measure-044.mp3 | 73.89 | 0fb79c11a3e8982215988b9afa39c56ffa26f6371fbddf69477fcb11d41c1e63 |
| Measure-045.mp3 | 74.17 | 5fbf0a371e0b319c2201162da28bc17d058324c02ed2e7f0649ab2fb5c24831e |
| Measure-046.mp3 | 67.33 | 28ef346b30d56a1086560ba3a63a366f20cf1cd0ecd898cddc516d0ca0e08555 |
| Measure-047.mp3 | 62.59 | 0269abd27f1944cf9b06b930eba2c7300e42eefc84af66b413df7a1c0d975f05 |
| Measure-048.mp3 | 89.98 | 97d4d59c8af0b9e94b5874a1f8e805bfb6c4d0aa6509f9849b369bac3450cd66 |
| Measure-049.mp3 | 79.77 | 918fea0ce6517e16becf4ab30428d1b1f5926beb9c670a2c932e97fced51365d |
| Measure-050.mp3 | 74.76 | 6a2eab4f117d43920eea7e184b7df4216516eedb3bc0d50e02d8f22796f45b59 |
| Measure-051.mp3 | 69.00 | b627c88c1cf06393dae85f5c587cfc279106591eb6530e4bbd9879434ecd9414 |
| Measure-052.mp3 | 81.05 | 8554f68a239d93f8e7f881031f68850d26af1132725c6d86227615789e138536 |
| Measure-053.mp3 | 69.11 | 20a8e015f1c9cb9cfd0f47069ea6068f829f89973c1b18e29154ea234c6bc992 |
| Measure-054.mp3 | 74.43 | ab50ea26f152795824a3147d36558865d7669054d02f62c9627a51a4245a75d1 |
| Measure-055.mp3 | 69.27 | 3864358a454e0949f826130646f1e7c0b7efad5af44f9928b6a32be5c00d5e36 |
| Measure-056.mp3 | 68.23 | 50cb3cb29b291b69e217831c933bd701b7e1d15fba6b46f9740a4c8dbc21a05d |
| Measure-057.mp3 | 96.18 | fa6f653ecedda0c2ad0037022457edb0400fb8f23c158727ead79626af08604a |
| Measure-058.mp3 | 88.87 | efe2451d8a96d7ff492d6586e74b0450914af2d4fb38b101b2aa856046f53d3f |
| Measure-059.mp3 | 76.31 | 968f445cfbd813e3de9df6d222bce2c6a572552a355cab424bd62082a76a9ef7 |
| Measure-060.mp3 | 77.05 | 9e375886168b9352d6cd329b75b597cfef518e899b2ce028ce7520714ad6ca8b |
| Measure-061.mp3 | 72.51 | 22ac5c1461f82c2eab9ad1757fd2d6d256ba4b9424cfc19597d92774c290233a |
| Measure-062.mp3 | 79.32 | 7adca1e15cbfed465cd417736fc33ba3b7c92f4a3fadf601d7cb1c7c38c11c43 |
| Measure-063.mp3 | 84.54 | 690f95d780e81ad8b746cce94fb423e2dc2a98952624ba46036acd82095f9d0d |
| Measure-064.mp3 | 87.13 | ca014f4fa7bcabc0a06c6ab7acda44ccfebfc71651151a175eac9a9ac981a240 |
| Measure-065.mp3 | 84.52 | b19caae43df76900d367fe402badddcdc14bc2d0e333d0a66bfcf1b4f67a318c |
| Measure-066.mp3 | 72.58 | 5ca0631a734646900c892f1160d29134676d73298d92c796b3ec7b6d6cc71afa |
| Measure-067.mp3 | 53.92 | 8445538c3323e89fdc6661cbc45083230c14ee6998aa8a51f05121958698fc52 |
| Measure-068.mp3 | 25.88 | e8d7d36aee7d1ede937ca780ffbb86dfe6d1c0eaf6e6cca9696e3326ed5a0b70 |
| Measure-069.mp3 | 17.71 | e5e13786e72fee3e103510759c64c56678de2c5392e51bedb3ff627d4a133d55 |
| 99-Closing.mp3 | 43.51 | 716c6283c63a71552b2d41934aa364fa8c7a4acf0caaa7a4228cff162b66bb62 |
| Full-Piece.mp3 | 5044.15 | 7390be0c4fa8c30b6fb1cefd5908a3dafe3598c1c35a49d61a3691d37e62f8ed |
