# Happy 2nd Anniversary 💕

A single-page anniversary surprise, all in one file: [`index.html`](index.html).

Live page (GitHub Pages): https://yingbale168-aniversity.github.io/anniversary-2y/

## Add the photos and music

Put these files in the repo root, next to `index.html`. Any file that's missing shows a pastel placeholder instead.

| File | Used for |
| --- | --- |
| `avatar-tithraksa.png`, `avatar-nanying.png` | Welcome avatars and the scrolling chibi |
| `avatar-couple.png` | Final surprise (hugging) |
| `memory1.jpg` … `memory6.jpg` | Timeline cards, in order |
| `photo1.jpg` … `photo9.jpg` | Polaroid gallery |
| `our-song.mp3` | Optional: only used if the YouTube song is turned off |

File names are case-sensitive on GitHub Pages (`Photo1.JPG` won't match `photo1.jpg`).

## Our song

The music is the official YouTube video of **All3rgy & Jenna Norodom - សូរិយា (អេតាស៊ីវិល)**, played in a small "Now playing" mini-player above the vinyl button. To change it, search `index.html` for `youtubeId`:

- `youtubeId`: the part after `watch?v=` in a YouTube link
- `youtubeStart`: seconds to skip at the start (for example, to skip the video's intro)
- Set `youtubeId: ''` to use `our-song.mp3` instead. If that file is missing too, a built-in music-box lullaby plays.

## Edit the text

Open `index.html` and search for:

- `EDIT MEMORY HERE`: timeline dates and memories (fill in the `[Date]` placeholders)
- `EDIT GALLERY HERE`: gallery captions
- `EDIT LETTER HERE`: the love letter
- `EDIT ZONE`: password (`1806`), dates, the 20 reasons, the bucket list, and the chibi's speech bubbles

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
# anniversary-2y
# anniversary-2y
