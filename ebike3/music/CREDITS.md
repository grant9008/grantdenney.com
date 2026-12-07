# Music credits

The game's songs (src/audio/music.ts, src/audio/homeTheme.ts STREET_SONGS; the clips' music, src/clips/mix.ts). All
four are **CC0 1.0 (public domain)**: free for a commercial game, no attribution required. They are credited here
anyway, as a courtesy. Checked 2026-10-02: no ContentID registration was found for Midnight Cruiser, Raspberry Jam or
the Lo-fi Jam, so players' clips should not get claimed (Empty Stretch, added 2026-12-05, was not checked).

| File | Song | Artist | Source | License | Plays |
|---|---|---|---|---|---|
| midnight_cruiser.mp3 | Midnight Cruiser (album New Peach Radio) | Zane Little Music | https://opengameart.org/content/midnight-cruiser | CC0 1.0 | the menus (the home theme), Hollywood rides (1st) |
| funky_hiphop_lofi_jam_lowpass.mp3 | Funky Hip Hop Lofi Jam (low-pass version) | omfgdude (OMF-Games) | https://opengameart.org/node/94882 | CC0 1.0 | Hollywood rides (2nd) |
| empty_stretch.mp3 | Empty Stretch (album New Peach Radio) | Zane Little Music | https://opengameart.org/content/empty-stretch | CC0 1.0 | Sunset rides |
| reel-raspberry_jam.mp3 | Raspberry Jam (a 45 s cut) | congusbongus | https://opengameart.org/node/118121 | CC0 1.0 | under the CLIPS videos only |

**Empty Stretch** is Sunset's ride song since 2026-12-05 (the owner picked it: same composer and album as Midnight
Cruiser). It is the album version on its page (empty_stretch_1.mp3, 320 kbps / 48 kHz, 5,634,722 bytes), encoded on
2026-12-05 to 96 kbps / 32 kHz (2:20.9, 1.69 MB; no second lost). It replaced **Raspberry Jam**, which no longer plays in
rides (the owner: it "seems michael jackson, has a super loud abrupt portion"); its full file left the game, and the
reel cut below is still the clips' music.

CC0: https://creativecommons.org/publicdomain/zero/1.0/

`midnight_cruiser.mp3` is also the HOME THEME: the menus play it quiet and low-passed, and a ride's start opens it up
(src/audio/homeTheme.ts). Same file, nothing new to credit.

`reel-raspberry_jam.mp3` is a 45 second cut of Raspberry Jam (same song, same CC0 licence): the music laid under auto
clips (src/clips/mix.ts). It is made from the original download by `node scripts/cut-clip-music.mjs --port <your port>
--only raspberry_jam.ogg`, which also prints its beat grid.

The game ships 96 kbps / 32 kHz MP3 re-encodes (scripts/encode-music.mjs). The first three songs were encoded again on
2026-12-03: the first encodes (2026-10-02) were digital silence nearly all through, a second of sound about every 13 s
(lamejs resampled 44.1 kHz badly; now the browser decodes at 32 kHz and lamejs never resamples). The original downloads
live in music-src/, which is not in git. To add a song: put the file in music-src/, run
`node scripts/encode-music.mjs --port <a free port>` (it starts its own dev server and refuses a song that came out
silent anywhere), add the name to a street's list (STREET_SONGS in src/audio/homeTheme.ts) with its level trim and
start (SONGS there: measure it with `node scripts/song-loudness.mjs --port <a free port> --only <file>`), and add a row
here with its license.
