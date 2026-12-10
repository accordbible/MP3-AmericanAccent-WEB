# MP3-AmericanAccent-WEB

Verse-by-verse Bible audio in MP3 with an **American English** accent for the **World English Bible (WEB)**.

- **Translation:** World English Bible (WEB)
- **Accent / Voice:** American English (`Easton`)
- **Coverage:** 31103 verse MP3 files
- **Archives:** 68 `.zip` (each < 99 MB, GitHub limit; long books split by chapter range)
- **Format:** MP3 (`libmp3lame`, VBR `-qscale:a 2`)

Extracts to `<book>_<chapter>/WEB_<book>_<chapter>_<verse>.mp3`.

Generated with `phonon:40m-en` (voice `Easton`) via Ollama; see
[accordbible/data/scripts/audio](https://github.com/accordbible/data/tree/main/scripts/audio).

Licensed CC BY-NC-SA 4.0 — <https://accord.bible> © 2026 AccordBible Team.
