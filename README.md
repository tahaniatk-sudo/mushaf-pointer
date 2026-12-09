# Mushaf Pointer

A single-page Quran reader. A purple arrow follows the recitation word by word, and the word being recited turns green. Built to be easy to read for people with low vision or posterior cortical atrophy (PCA).

**Live site:** https://tahaniatk-sudo.github.io/mushaf-pointer/

## Features

- Mushaf page view styled like a printed Indo-Pak mushaf on every page: patterned maroon/green border, framed surah name, ruled lines, rosette verse markers (or a simple frame); lines flow on phones so the words stay large
- Indo-Pak script (default) or Uthmani script, both with colour-coded tajweed (exact on Uthmani; mapped letter-by-letter onto Indo-Pak, so approximate) and a toggleable legend
- Accessibility for low vision and PCA: text size buttons at the top (A− / A+), pinch to resize text, adjustable word spacing, spotlight on the current verse, reading ruler, larger arrow, thicker letters, high-contrast colours, optional pause after each verse
- Every button has a description: hover (computer) or press and hold (phone/tablet), optional names under the buttons, and a help guide that opens on the first visit
- A moving arrow, a green current word, or both; auto-scroll and auto-advance to the next surah / page / juz
- 20 reciters. Reciters marked "word-synced" use Quran.com's real word timestamps; the others use estimated timing
- English translation (several translations to choose from), play/pause, previous/next verse, verse picker, speed 0.5×–2×, repeat verse
- Click or tap any word to recite from there
- Works on phones, tablets and computers; keyboard shortcuts: `Space`, `←` `→`, `F`, `Esc`
- Direct links: `#/surah/2/255`, `#/page/50`, `#/juz/30`

## How it works

Everything is in `index.html`; there is no build step. The page loads its data in the browser from:

| Data | Source |
|---|---|
| Text (Indo-Pak and Uthmani), tajweed, translations | `api.quran.com/api/v4` (backup: `api.alquran.cloud/v1`, Uthmani only) |
| Surah audio and word timestamps | `api.qurancdn.com/api/qdc` |
| Verse-by-verse audio | `everyayah.com/data` |
| Indo-Pak font (Al QuranWBW) | `cdn.jsdelivr.net/npm/arabic-fonts` |

## Publishing

The site is served by GitHub Pages from the `main` branch. Any change pushed to `index.html` goes live within a minute or two.

Credits: Indo-Pak font by QuranWBW.com; text and translations from Quran.com; recitations from Quran.com's audio CDN and EveryAyah.com.
