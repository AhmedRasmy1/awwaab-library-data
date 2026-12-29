# Tafsir / translation packs

Downloadable packs for the *Awwaab* app's ayah sheet. Each pack's
content is UTF-8 JSON:
`{"source": {...}, "ayahs": {"surah:ayah": ..., ...}}` with
exactly 6,236 ayah keys (Hafs counting). The app verifies the SHA-256 in
`manifest.json` against the downloaded file before opening a pack.

- `saheeh.json`: plain JSON; every ayah value is its text string.
- `saadi.json.gz.b64` (`"format": "dedup-pointer+gzip+base64"` in
  `manifest.json`): standard base64 text (single line, no wraps) over
  gzip (level 9) over the dedup-pointer JSON — the JSON text inside is
  exactly the dedup-pointer pack described below, unchanged by either
  layer. The base64 layer exists because the publishing channel is
  text-only; it changes no text. `manifest.json`'s `sha256`/`bytes`
  describe the `.b64` file itself (what the app downloads and verifies
  before decoding); `gzipSha256`/`gzipBytes` describe the gzip stream
  after base64 decoding, and `decompressedSha256`/`decompressedBytes`
  describe the JSON after decompression. Saadi
  comments on passages of consecutive ayahs under one shared text, so
  each shared text is stored once. A group head / solo ayah value is
  `{"text": "..."}`; every other ayah value is a pointer string naming
  its group head's key (e.g. `"2:4": "2:3"`). Resolving a pointer is
  one hop to the head's `text` — there are no chains.

| File | Contents | Attribution | Version (QUL file update + original MD5) | Bytes |
|---|---|---|---|---|
| `saadi.json.gz.b64` | Tafsir As-Saadi (Arabic) | Tafsir al-Sa'di by Abd al-Rahman ibn Nasir al-Sa'di | 2026-12-28+md5:befce71704d26dfa8159c10a43aca880 | 2,188,424 |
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
  (pointer entries in the QUL file). That grouping is preserved as-is
  in dedup-pointer form (see above): the shared text sits at the group
  head and member ayahs point to it, instead of repeating the full
  text at every ayah. Resolving every pointer was verified to give
  exactly the same text per ayah as the fully expanded form,
  6,236/6,236 ayahs. The dedup-pointer JSON is then gzip-compressed
  (level 9, mtime 0) and base64-encoded (standard alphabet, single
  line, no wraps) for publishing as `saadi.json.gz.b64`, because the
  publishing channel accepts text only; base64-decoding then
  decompressing returns the JSON byte for byte — neither layer
  changes any text.
- Saadi's HTML formatting tags (`<span>`, `<div>`, `<p>`) were converted
  to plain text: spans dropped inline, divs/paragraphs became paragraph
  breaks, whitespace runs collapsed. The word sequence of every entry
  was verified identical before and after.
- Saheeh International text is carried verbatim from the QUL simple
  JSON.
