# Understanding Quran — dictionary data

Offline dictionaries downloaded by the iOS app **K - Understanding Quran** (K - Kur'an'ı Anlamak).
The app downloads only the dictionary for the user's language from this repository's latest release.

Each file is a raw-DEFLATE-compressed SQLite database. `manifest.json` lists the size, SHA-256 and version of every file.

| File | Language | Source | License |
|---|---|---|---|
| dict_tr.sqlite.deflate | Turkish | [KeNet (Turkish WordNet)](https://github.com/StarlangSoftware/TurkishWordNet), Starlang Software | CC BY-SA 4.0 |
| dict_en / fr / de / es / nl | English, French, German, Spanish, Dutch | [Wiktionary](https://www.wiktionary.org) via [kaikki.org](https://kaikki.org) (wiktextract), simplified | CC BY-SA 4.0 |
| dict_id.sqlite.deflate | Indonesian | Wiktionary via kaikki.org + [Wordnet Bahasa](https://wn-msa.sourceforge.net) | CC BY-SA 4.0 + MIT |

All files also contain additional definitions written for this app, released under CC BY-SA 4.0.

The data was changed from the originals: entries were filtered and shortened, senses were reordered, and additional definitions and word forms were added.

License: the dictionary data is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
