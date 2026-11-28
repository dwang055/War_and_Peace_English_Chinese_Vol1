# War and Peace — Bilingual Reader, Volume 1: Petersburg and Moscow, 1805
《战争与和平》双语读本 · 第一册：彼得堡与莫斯科，1805

For Chinese-speaking learners of English at **high intermediate** level (≈3,000 words, CEFR B1–B2).

## What's inside
- `War_and_Peace_Vol1_reader.html` — the reader app (open in a browser)
- `audio/` — 4 MP3 tracks per section: original English (`chNN-sK.mp3`), Chinese (`-zh`),
  simplified English (`-simp`), simplified Chinese (`-simp-zh`). In the original-English track, French
  phrases are read by a French voice.
- `War_and_Peace_Vol1_project.json` — the project file for the Bilingual Book Creator
- `work/` — source files: `paras.json` (original text), `sections/*.json`, `BRIEF.md` (level, names, French policy)

Volume 1 = Tolstoy's Book One, Part One (Gutenberg "Book One"): 28 chapters, 126 sections,
about 48,000 words, ~1,800 highlighted vocabulary items, 4 true/false questions per section.

## How French is handled
- The original English keeps Tolstoy's French exactly (as in the Maude translation).
- Every French phrase is highlighted: tap it for the English meaning (from Maude's own footnotes where
  he gave one), the Chinese, and the French pronunciation.
- The Chinese translation translates the French (with （用法语说） notes where it matters); the
  simplified English and Chinese contain no French at all.
- Loanwords already used in English (abbé, vicomte, Monsieur) are read in the English voice.

## Opening and sharing
**Online:** https://YOUR-USERNAME.github.io/war-and-peace-reader-vol1/ (replace YOUR-USERNAME with your GitHub name)

Offline: download this repository (Code → Download ZIP) and open the HTML file. Keep it next to the
`audio/` folder. Some browsers block audio from local files —
if so, serve the folder over http (e.g. `python3 -m http.server` inside it).

## Editing
Load `War_and_Peace_Vol1_project.json` in `~/Claude/Bilingual_Book_Creator_No_Print.html`, or edit
`work/sections/*.json` and rebuild:
`node ~/.claude/skills/bilingual-reader/scripts/build.js "work"` (run inside this folder).

## Copyright
Text: Leo Tolstoy, translated by Louise and Aylmer Maude (1922–23), from Project Gutenberg #2600 —
public domain worldwide (the translators died in 1939 and 1938). All Chinese translations, simplified
texts, vocabulary notes and quizzes are new and were written for this reader.
The Oxford World's Classics edition (2010 revision by Amy Mandelker) is **still in copyright**; it was
used only to plan the volume divisions and is not included in this repository.

## The full series (planned)
| Vol | Tolstoy | Title |
|---|---|---|
| 1 | Book 1, Part 1 | Petersburg and Moscow, 1805 ✅ |
| 2 | Book 1, Part 2 | The Army Abroad |
| 3 | Book 1, Part 3 | Austerlitz |
| 4 | Book 2, Parts 1–2 | The Duel and the Freemasons |
| 5 | Book 2, Parts 3–4 | Natasha's First Ball |
| 6 | Book 2, Part 5 | Natasha and Anatole |
| 7 | Book 3, Part 1 | 1812: The Invasion |
| 8 | Book 3, Part 2 (first half) | The Road to Moscow |
| 9 | Book 3, Part 2 (second half) | Borodino |
| 10 | Book 3, Part 3 | Moscow Burns |
| 11 | Book 4, Parts 1–2 | Captivity |
| 12 | Book 4, Parts 3–4 | The Retreat |
| 13 | Epilogue | Epilogue |
