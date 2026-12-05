# Music credits

Background songs for Level 1 Hollywood (src/audio/music.ts). All three are **CC0 1.0 (public domain)**: free for a
commercial game, no attribution required. They are credited here anyway, as a courtesy. Checked 2026-10-02: no
ContentID registration was found for any of them, so players' clips should not get claimed.

| File | Song | Artist | Source | License |
|---|---|---|---|---|
| midnight_cruiser.mp3 | Midnight Cruiser (album New Peach Radio) | Zane Little Music | https://opengameart.org/content/midnight-cruiser | CC0 1.0 |
| raspberry_jam.mp3 | Raspberry Jam | congusbongus | https://opengameart.org/node/118121 | CC0 1.0 |
| funky_hiphop_lofi_jam_lowpass.mp3 | Funky Hip Hop Lofi Jam (low-pass version) | omfgdude (OMF-Games) | https://opengameart.org/node/94882 | CC0 1.0 |

CC0: https://creativecommons.org/publicdomain/zero/1.0/

`midnight_cruiser.mp3` is also the HOME THEME: the menus play it quiet and low-passed, and a ride's start opens it up
(src/audio/homeTheme.ts). Same file, nothing new to credit.

`reel-raspberry_jam.mp3` is a 45 second cut of Raspberry Jam (same song, same CC0 licence): the music laid under auto
clips (src/clips/mix.ts). It is made from the original download by `node scripts/cut-clip-music.mjs --port <your port>
--only raspberry_jam.ogg`, which also prints its beat grid.

The game ships 96 kbps / 32 kHz MP3 re-encodes (scripts/encode-music.mjs). The three songs were encoded again on
2026-12-03: the first encodes (2026-10-02) were digital silence nearly all through, a second of sound about every 13 s
(lamejs resampled 44.1 kHz badly; now the browser decodes at 32 kHz and lamejs never resamples). The original downloads
live in music-src/, which is not in git. To add a song: put the file in music-src/, run
`node scripts/encode-music.mjs --port <a free port>` (it starts its own dev server and refuses a song that came out
silent anywhere), add the name to PLAYLISTS in src/audio/music.ts, and add a row here with its license.
