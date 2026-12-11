# awwab-library-data

Data packs for the *Awwaab* app's hadith and seerah library.

| File | Contents |
|---|---|
| `bukhari.json.gz` | Sahih al-Bukhari — 7,481 hadiths, 97 chapters (1.2 MB) |
| `muslim.json.gz` | Sahih Muslim — 7,733 hadiths, 56 chapters (1.0 MB) |
| `riyad.json.gz` | Riyad al-Salihin — 1,896 hadiths, 20 chapters (263 KB) |

Each pack is gzip-compressed UTF-8 JSON. The app verifies the SHA-256 listed in its
`catalog.json` before opening a pack.

**Sources and licences** are documented per pack in [NOTICE.md](NOTICE.md). In short:

- Bukhari and Muslim: [open-hadith-data](https://github.com/samt-qa/open-hadith-data) by samt-qa, CC BY 4.0.
- Riyad al-Salihin: [HadithsJSONFormat](https://github.com/CheeseWithSauce/HadithsJSONFormat) (text from sunnah.com), MIT.

The hadith texts themselves are classical public-domain works. No text was rewritten, and no
grading was invented: see NOTICE.md for the exact changes made.

Released: library-v1, 2026-12-10.
