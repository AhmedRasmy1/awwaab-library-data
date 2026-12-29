# Tafsir / translation packs

Downloadable packs for the *Awwaab* app's ayah sheet. Each pack is UTF-8
JSON: `{"source": {...}, "ayahs": {"surah:ayah": "text", ...}}` with
exactly 6,236 ayah keys (Hafs counting). The app verifies the SHA-256 in
`manifest.json` before opening a pack.

| File | Contents | Attribution | Version (QUL file update + original MD5) | Bytes |
|---|---|---|---|---|
| `saadi.json` | Tafsir As-Saadi (Arabic) | Tafsir al-Sa'di by Abd al-Rahman ibn Nasir al-Sa'di | 2026-12-28+md5:befce71704d26dfa8159c10a43aca880 | 38,721,197 | (built and verified; upload pending)
| `saheeh.json` | Saheeh International | English translation by Noor International Center | 2026-08-18+md5:6c473320646e633e29c222bb13746390 | 947,315 |

## Sources and licence

Both packs come from the Quranic Universal Library (QUL, Tarteel) —
https://qul.tarteel.ai — under the **QuranEnc terms**, which allow
downloading, republishing and integrating the content into apps while
preserving the original text and clearly citing the source:

- Tafsir As-Saadi: "Tafsir al-Sa'di by Abd al-Rahman ibn Nasir al-Sa'di".
  QUL resource `tafsir-as-saadi-arabic`, licence:
  https://qul.tarteel.ai/resources/tafsir/tafsir-as-saadi-arabic?tab=licence
  Source: https://quranenc.com/en/browse/arabic_saadi
  (Taysir al-Karim al-Rahman fi Tafsir Kalam al-Mannan).
- Saheeh International: "English translation by Noor International
  Center". QUL resource `saheeh-international` (simple JSON, no
  footnotes), licence:
  https://qul.tarteel.ai/resources/translation/saheeh-international?tab=licence
  Source: https://quranenc.com/en/browse/english_saheeh

QUL exposes no version number for these resources, so each pack records
its version as the QUL file's update date plus the original file MD5
(see `manifest.json`). Packs will be updated when QUL publishes a newer
file.

## Changes made to produce these packs

No text was modified, added or deleted. Mechanical format changes only:

- Saadi groups passages of consecutive ayahs under one shared text
  (pointer entries in the QUL file). Each ayah in a group received that
  exact shared text, so every ayah key carries its full tafsir.
- Saadi's HTML formatting tags (`<span>`, `<div>`, `<p>`) were converted
  to plain text: spans dropped inline, divs/paragraphs became paragraph
  breaks, whitespace runs collapsed. The word sequence of every entry
  was verified identical before and after.
- Saheeh International text is carried verbatim from the QUL simple
  JSON.
