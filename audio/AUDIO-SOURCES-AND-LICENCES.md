# Listening audio: sources, licences and quality checks

Made 2026-12-29. Covers all 10 Listening sets, 40 parts, 2 h 45 min of audio, in `sets/`. Keep this file next to the audio and update it whenever audio is remade.

## Files

- `sets/setN-partM.mp3`: one file per part, with the exam pauses built in (30 s to read questions, 30 s to check at the end, as written in the script). MP3, 44.1 kHz mono, 96 kbps, about 3–4 MB each, 114 MB in total.
- `sets/setN-partM.json`: the voice used for each role, and the start and end time (seconds) of every script line and pause. The line number `i` matches the position in that part's `script` array in `TESTS`, so the site can sync the transcript and the question pauses.
- `manifest.json`: list of all 40 files with length and voices.
- `qa/setN-partM-qa.json`: the full check record (every sentence, what speech-to-text heard, retries, the lines that were remade).
- `set1-part1-sample.mp3`: the first sample Siri approved. `sets/set1-part1.mp3` is a later version made the same way, with the same voices.
- The audio was made from the scripts as they stood on 2026-12-29: sets 1–6 unchanged, and sets 7–10 after the "IELTS Listening exam system" thread made them longer (about 1,900 words each). **If any script changes, that part's audio has to be remade.**

## What made the audio

| Part | Source | Licence | What the licence asks |
|---|---|---|---|
| Voice data | CSTR VCTK Corpus v0.92, University of Edinburgh (Yamagishi, Veaux, MacDonald 2019), https://doi.org/10.7488/ds/2645 | CC BY 4.0 (commercial use allowed) | Credit the corpus (see the credit line below) |
| Voice model | VITS multi-speaker VCTK model by Jaehyeon Kim (`pretrained_vctk.pth`, repo github.com/jaywalnut310/vits), ONNX copy `vits-vctk` from github.com/k2-fsa/sherpa-onnx releases (`tts-models`) | Repo: MIT. The weights are linked from the MIT repo with no separate licence. | Keep the MIT notice with any copy of the model. The audio needs no notice beyond the VCTK credit. |
| Speaker number map | `filelists/vctk_audio_sid_text_train_filelist.txt.cleaned` in the same VITS repo | MIT | none |
| Speech engine | sherpa-onnx (pip) | Apache 2.0 | none for the audio |
| Quality check model | Whisper small.en (OpenAI), ONNX copy from sherpa-onnx releases (`asr-models`) | MIT | used only for checking, not published |
| Script | English Simulation's own original Listening scripts (`TESTS` in the simulator HTML) | Siri's own content | none |

Credit line to show on the site (About page or under the Listening test):

> Listening voices are synthetic, made with a VITS model trained on the CSTR VCTK Corpus (University of Edinburgh, CC BY 4.0).

## Voices used

The voices are synthetic. They copy the voice and accent of VCTK volunteers, which is what the corpus was recorded for (speech synthesis research). No real person's voice is presented as theirs, and the names in the scripts are fictional.

Siri's choice (2026-12-29): most sets use the same voices as the approved sample, and a few sets use the original plan's accents (British, American, Australian, New Zealand). Sets 4, 7 and 10 are the mixed ones.

| VCTK speaker | Model id | Accent (VCTK speaker-info) | Used in |
|---|---|---|---|
| p225 F, 23 | 101 | English, Southern England | Narrator in every set |
| p226 M, 22 | 43 | English, Surrey | Every man in sets 1–3, 5, 6, 8, 9; some men in 4, 7, 10 |
| p335 F, 25 | 49 | New Zealand English | Every woman (except the narrator) in sets 1–3, 5, 6, 8, 9; some women in 4, 7 |
| p228 F, 22 | 57 | English, Southern England | Sets 4, 10 |
| p294 F, 33 | 104 | American, San Francisco | Sets 4, 7, 10 |
| p311 M, 21 | 4 | American, Iowa | Set 4 |
| p326 M, 26 | 28 | Australian, Sydney | Sets 7, 10 |
| p374 M, 28 | 11 | Australian | Sets 4, 10 |

In the "same voices" sets, a role written for another accent (Irish, Indian, South African, Canadian) is spoken by the British man or the New Zealand woman. In the mixed sets, Canadian roles use American voices, and Irish, Indian and South African roles use British voices. VCTK has no Australian woman, so Australian women are spoken by the New Zealand woman, and New Zealand men by an Australian man.

## Accents VCTK can cover

| Accent | Women | Men |
|---|---|---|
| British (English) | many, e.g. p225, p228, p229 | many, e.g. p226, p232, p243 |
| American | many, e.g. p294, p299, p305 | p311, p334, p345, p360 |
| Canadian | p303, p307, p317 | p302, p316, p363 |
| Australian | **none** | p326, p374 |
| New Zealand | p335 (only one) | **none** |
| Irish, Scottish, South African, Indian | several | several |

Speaker accents and genders come from VCTK `speaker-info.txt`, read from a copy at https://gist.github.com/proger/566d0303f41967235dfa0cee03ce0eb5 (110 rows, matches the corpus description).

## Quality checks done

- Every sentence was made, then played to a speech-to-text model. If the text did not match the script, the sentence was made again (up to 5 tries, up to 9 for very short replies, which were checked together with the sentence before them) and the best one kept. Over all 40 parts: 2,110 sentences, 98.8% average match.
- Problems found and fixed:
  - The model silently skips words it has no pronunciation for. Added pronunciations for 13 words: Diekelmann, Garforth, boatshed, smartphone, atmosphere's, back's, g'day, Zanele, Aroha, satnav, café, cafés (the "é" was dropped, which removed "café" from the Set 1 Q16 answer sentence and from many lines in Set 6 Part 3). Now accented letters are also changed to plain letters before speaking.
  - Numbers written as digits (1998, 500) were skipped. All numbers are now turned into words first.
  - "eighty-five" with a hyphen sounded like "80, £5". Hyphens are now read as spaces.
  - Spelled names: the clearest form differs by voice, so each spelled name was made in two forms and the clearer one kept. Now all heard correctly: PENNINGTON, PANNIERS, THORNBURY, GARFORTH, GALLAGHER, HADDON, BOTHA, CHAMBERS. In the New Zealand voice, "R" sounds like "ah" (normal for that accent), which the checker sometimes heard as "O".
- Every answer sentence was checked. The few that score below 98% differ only in how the checker writes numbers (for example "12th" for "twelfth" or "304" for "three oh four").
- Lines still slightly off that are not answers: "Ah, that's good to know" (heard "Oh"), "card or cash" (heard "Carter and Cash"), "Drive Easy car hire" (heard "car higher").
- Loudness: every sentence is set to the same level, then the whole part to -16 LUFS. Measured: -16.7 to -17.9 LUFS for all 40 parts.
- Not done yet: a person listening to every file. The check catches wrong or missing words, not an odd tone or rhythm.

## Speaking examiner audio (added 2026-12-29)

- `speaking/ex-*.mp3`: 278 clips, one for every different line the examiner says across the 15 Speaking sets (introduction and ID check, every Part 1 question with its topic lead-in, Part 2 instructions and rounding-off questions, Part 3 lead-in and questions, the closing line), plus 4 spare lines: "Thank you.", "Thank you. I'm afraid that's the end of the time.", "Let's move on.", "Thank you. Let's move on to the next question." 18 minutes in total, 14 MB.
- `speaking/index.json`: maps the exact examiner text to its file. The file name is the first 10 characters of the SHA-1 of the text. If the app's wording changes, the new line won't be found and should fall back to the browser voice until the clip is made (`tools/spextract.js` + `tools/spgen.py`).
- Voice: one examiner throughout, VCTK p228 (woman, 22, English, Southern England, model id 57), at 0.95 speed. The app calls the examiner "Emma". This voice is not used for anyone in Listening sets 1–3, 5, 6, 8 and 9, and isn't the Listening narrator.
- Same sources and licences as above. The same VCTK credit line covers it.
- Check: 381 sentences, 99.7% average match with speech-to-text, no line below 93% (the lowest was "All right?", heard as "Alright"). Each clip is levelled to -16 LUFS.

## How to remake or extend

Tools are in `tools/`. Needs `pip install sherpa-onnx soundfile numpy scipy` plus `pip install --no-deps num2words`, the `vits-vctk` and `sherpa-onnx-whisper-small.en` archives from the sherpa-onnx GitHub releases, and ffmpeg.

1. `node extract.js <simulator.html> tests.json` pulls every Listening script, including tests added with `TESTS.push`.
2. Make `lexicon-plus.txt` = the model's `lexicon.txt` + `lexicon-additions.txt`, and fix the paths at the top of `gen.py` and `qa_core.py`.
3. `TTS_THREADS=1 python3 runall.py t3:2 t5:1 …` makes parts (casting rules are at the top of `runall.py`). Each part takes about 9 minutes on 1 CPU.
4. `python3 spellscan.py` lists spelled names still unclear. `python3 patch.py setN-partM <line> [tries] [speed]` remakes one script line and splices it in.
5. `python3 summary.py` prints length, loudness and the remaining weak lines for every part.
