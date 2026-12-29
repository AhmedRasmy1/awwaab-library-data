[NOTICE.md](https://github.com/user-attachments/files/36189920/NOTICE.md)
# NOTICE — sources, licences and changes

This repository publishes data packs for the *Awwaab* app's hadith and seerah library.
Each pack is derived from a third-party dataset. The pack files are byte-identical to the
files listed in the app's `catalog.json` (verify with `sha256sum`).

Nothing in these packs was written, paraphrased, translated or graded by us. Hadith text is
carried as published by the sources below. Where a source carried no grading, no grading was
supplied.

| File | Contents | Source dataset | Licence |
|---|---|---|---|
| `bukhari.json.gz` | Sahih al-Bukhari, 7,481 hadiths, 97 chapters | open-hadith-data (samt-qa) | CC BY 4.0 (data) |
| `muslim.json.gz` | Sahih Muslim, 7,733 hadiths, 56 chapters | open-hadith-data (samt-qa) | CC BY 4.0 (data) |
| `riyad.json.gz` | Riyad al-Salihin, 1,896 hadiths, 20 chapters | HadithsJSONFormat (sunnah.com) | MIT |
| `nawawi.json` (app bundle) | The Forty Hadith of al-Nawawi, 42 hadiths | fawazahmed0/hadith-api | The Unlicense |
| `seerah_ibn_hisham.json` (app bundle) | 15 eras of Ibn Hisham's Sira | OpenITI | CC BY-NC-SA 4.0 (digital edition) |
| `tafsir/saadi.json.gz.b64` | Tafsir As-Saadi, 6,236 ayahs (Arabic) | QUL / QuranEnc (arabic_saadi) | QuranEnc terms |
| `tafsir/saheeh.json` | Saheeh International, 6,236 ayahs (English) | QUL / QuranEnc (english_saheeh) | QuranEnc terms |

---

## 1. Sahih al-Bukhari and Sahih Muslim

**Source:** open-hadith-data by samt-qa — https://github.com/samt-qa/open-hadith-data — release v0.1.0 (2026-11-21), files `jsonl/bukhari.jsonl.gz` and `jsonl/muslim.jsonl.gz`.

**Underlying editions (as recorded by the source):**
- Sahih al-Bukhari — al-Sultaniyya edition (image of Tawq al-Najat), Shamela id 1681.
- Sahih Muslim — Turkish edition, Shamela id 711.

The source collates each book against an independent second edition and documents every
correction in `decisions/source-fixes.json`.

**Licence:** data, documentation and corrections are **CC BY 4.0** —
https://creativecommons.org/licenses/by/4.0/
Hadith texts (isnad and matn) are classical works in the public domain. The vocalisation,
pagination and numbering of a printed edition belong to its editors and publishers; this
repository claims no rights over them.

**Required attribution:**
> open-hadith-data by samt-qa — https://github.com/samt-qa/open-hadith-data — CC BY 4.0

**Changes made to produce these packs:**
- Re-serialised the source JSONL into a single JSON document per book with the keys
  `schemaVersion`, `book`, `chapters`, `hadiths`.
- Kept the source `text`, `isnad` and `matn` fields. Where the source's isnad/matn split has
  `high` or `medium` confidence it is used; otherwise the full text is placed in `matn` and
  `narratorIsnad` is left empty. No text was re-split by hand.
- Mapped the source's `kitab` to `chapters[]` (id, order, Arabic title, hadith count) and
  `bab` to a per-hadith `babTitleAr`.
- Assigned stable ids from the source's own identifiers (`bukhari:1` -> `bukhari-1`,
  `muslim:136.16` -> `muslim-136.16`).
- Bukhari keeps the printed numbering of the edition. Muslim is numbered by Abd al-Baqi
  (`numbers.abd_al_baqi`), 1-3033, because the printed numbering repeats across chapters.
- Dropped the source's editor footnotes, page/juz locations, narrator lists, correction
  metadata and normalised search text.
- Added a book-level `gradeLabel` of "صحيح" with `gradeNoteAr` explaining that the grading is
  the status of the collection itself, not a per-hadith verdict of a modern scholar. The
  source carries no per-hadith grades for these two books.
- gzip level 9 compression, UTF-8.

## 2. Riyad al-Salihin

**Source:** HadithsJSONFormat by CheeseWithSauce — https://github.com/CheeseWithSauce/HadithsJSONFormat — directory `Sunnah/riyadussalihin/` (20 JSON files, retrieved 2026-12-10). The project states that its Arabic text, English translation, gradings and references were taken from sunnah.com (https://sunnah.com/riyadussalihin).

**Licence:** the repository is released under the **MIT licence** —
https://github.com/CheeseWithSauce/HadithsJSONFormat/blob/main/LICENSE
The Arabic matn of Riyad al-Salihin is a classical public-domain work (al-Nawawi, d. 676 AH).
The compilation and arrangement as published on sunnah.com remain the work of that publisher;
no separate licence from sunnah.com is claimed or implied here.

**Changes made to produce this pack:**
- Merged the 20 source files into one JSON document in the pack schema.
- Kept the Arabic text verbatim. The compiler's own takhreej note that closes each hadith
  (e.g. "متفق عليه", "رواه البخاري", "رواه الترمذي وقال: حديث حسن") is carried into
  `gradeLabel` as a verbatim substring. It is the author's note as printed, not a modern
  scholar's grading.
- Built the chapter structure from the source's `book` field: 20 books, Arabic titles,
  tatweel characters removed from titles.
- Discarded the source's `grade` field: it is corrupted in 265 records (an English translation
  and Arabic text occupy the field) and empty in the remaining 1,631.
- Kept the sunnah.com numbering 1-1896 as the hadith number and reference pill.
- No text was edited, shortened or reordered.

**Verification:** each of the 1,896 texts was compared against two independent digitizations of
the same book from the OpenITI project (`0676Nawawi.RiyadSalihin.JK000073-ara2` and
`0676Nawawi.RiyadSalihin.Shamela0002348-ara5`). Median 8-word-sequence overlap is 0.80 and 0.73
respectively; 86-91% of hadiths match at 50% or more, 98-99% at 25% or more.

## 3. The Forty Hadith of al-Nawawi (bundled in the app, not in this release)

**Source:** fawazahmed0/hadith-api — https://github.com/fawazahmed0/hadith-api — edition `ara-nawawi`.

**Licence:** **The Unlicense** (public-domain dedication) —
https://github.com/fawazahmed0/hadith-api/blob/1/LICENSE

**Changes:** mapped hadiths 1-42 into the pack schema; added book metadata; no text changes.

## 4. Seerah — Ibn Hisham (bundled in the app, not in this release)

**Source:** OpenITI — https://github.com/OpenITI/0225AH — file
`data/0213IbnHisham/0213IbnHisham.SiraNabawiyya/0213IbnHisham.SiraNabawiyya.JK000797-ara1`
(six volumes, complete through the Prophet's death and burial).

**Licence:** the text of Ibn Hisham (d. 213 AH) is in the public domain. OpenITI's digital
edition is released under **CC BY-NC-SA 4.0** —
https://creativecommons.org/licenses/by-nc-sa/4.0/
This is a **non-commercial** licence: the seerah file may not be used in a commercial product
without a different text source.

**Changes:** removed page markers and footnote markers, joined continuation lines, selected 32
passages across 15 eras, and truncated over-long passages at a sentence boundary, marking the
cut with "…". Era titles, subtitles, dates and tags are our editorial framing, not text from
the source.

## 5. Tafsir and translation packs (`tafsir/`)

**Source:** Quranic Universal Library (QUL, Tarteel) — https://qul.tarteel.ai —
resources `tafsir-as-saadi-arabic` (JSON file id 797, updated 2026-12-28,
original MD5 `befce71704d26dfa8159c10a43aca880`) and `saheeh-international`
(simple JSON file id 463, updated 2026-08-18, original MD5
`6c473320646e633e29c222bb13746390`). QUL exposes no version number for these
resources, so each pack records its version as the QUL file's update date plus
the original file MD5 (see `tafsir/manifest.json`); packs will be updated when
QUL publishes a newer file.

**Licence:** **QuranEnc terms** — the content may be downloaded, republished
and integrated into apps while preserving the original text and clearly citing
the source. Full terms:
https://qul.tarteel.ai/resources/tafsir/tafsir-as-saadi-arabic?tab=licence and
https://qul.tarteel.ai/resources/translation/saheeh-international?tab=licence

**Required attribution:**
> Tafsir al-Sa'di by Abd al-Rahman ibn Nasir al-Sa'di — source:
> https://quranenc.com/en/browse/arabic_saadi
> (Taysir al-Karim al-Rahman fi Tafsir Kalam al-Mannan), via QUL.
>
> English translation by Noor International Center — source:
> https://quranenc.com/en/browse/english_saheeh, via QUL.

**Changes made to produce these packs:** no text was modified, added or
deleted. Saadi's grouped passages keep the source's grouping in
dedup-pointer form, published as base64 text over gzip
(`"format": "dedup-pointer+gzip+base64"` in `tafsir/manifest.json`,
file `tafsir/saadi.json.gz.b64`): each shared text is stored once at its group
head as `{"text": ...}` and member ayahs carry a pointer string naming
the head's key, instead of repeating the full text at every ayah;
resolving every pointer was verified to give exactly the same text per
ayah as the fully expanded form (6,236/6,236). The gzip layer (level 9)
wraps that dedup-pointer JSON unchanged, and a standard base64 layer
(single line, no wraps) wraps the gzip stream because the publishing
channel is text-only — base64-decoding then decompressing returns the
JSON byte for byte, and neither layer changes any text.
`tafsir/manifest.json`'s `sha256`/`bytes` describe the `.b64` file
itself (what the app downloads and verifies before decoding), its
`gzipSha256`/`gzipBytes` describe the gzip stream inside, and its
`decompressedSha256`/`decompressedBytes` describe the JSON inside that. Its HTML formatting tags
(`<span>`, `<div>`, `<p>`) were converted to plain text (spans inline,
divs/paragraphs as paragraph breaks, whitespace collapsed), with the word
sequence of every entry verified identical before and after. Saheeh
International text is carried verbatim. See `tafsir/README.md`.

---

## What was never done

- No hadith text was rewritten, paraphrased, modernised or machine-translated.
- No grading was invented. Where a source had no grade, the pack has an empty `gradeLabel`.
- No hadith was added or removed: the counts above match the sources exactly.

## Licence of the pack formatting

The selection, restructuring, chapter titles, ids and metadata in these packs are released
under **CC BY 4.0** — https://creativecommons.org/licenses/by/4.0/ — by
Ahmed Rasmy (https://github.com/AhmedRasmy1). This applies to the packaging only and does not
extend or replace the upstream licences listed above, which continue to govern each text.
