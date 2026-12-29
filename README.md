# Drum Kit

[Play the kit](https://kamel1bss.github.io/DrumKit/) or open [index.html](index.html) locally. Click a pad, then press its lowercase letter on an English keyboard. Try `k j k k j` and finish with `l`.

| Key | Sound |
| --- | --- |
| `w` · `a` · `s` · `d` | Toms 1, 2, 3 and 4, respectively |
| `j` | Snare |
| `k` | Kick bass |
| `l` | Crash cymbal |

I built this in my first year to learn browser events. [The JavaScript](index.js) reads the pad’s label on a click and `event.key` on a keypress. Both paths choose the same MP3 from [sounds](sounds/) and move the highlight to the last pad played. The key lookup is case-sensitive.

![Seven drum pads with the crash cymbal highlighted](docs/drums.jpg)

Made by Kamel
