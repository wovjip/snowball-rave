# Snowball Rave

A small browser game: walk along the valley, throw snowballs at grumpy snowmen and watch the techno track grow with every hit.

**Play it:** https://wovjip.github.io/snowball-rave/

## How to play

| | Keyboard | Touch |
|---|---|---|
| Move | ← → (or A / D) | drag your finger along the bottom |
| Throw | hold Space for a salvo, tap for one throw | hold your finger for a salvo, tap for one throw |
| Pause | P or Esc | |

- Snowmen walk back and forth on three snowy terraces. Each track brings more of them, and they get faster and tougher.
- A hit snowman sometimes floats down into the valley. The red shadow shows where it will land: dodge it or shoot it apart for bonus points.
- From track 3 on, the snowmen throw back. You have three lives.

## The music grows with you

All sounds are synthesized live in the browser with the Web Audio API; there are no audio files.

- **Evolve** (default): every destroyed snowman evolves the track. Melody notes are added one by one, and hi-hat, bass, clap and 16th hats with a filter sweep join after 4, 8, 12 and 16 snowmen, each announced with a **DROP!**
- **Full track**: the complete track plays from the start.
- **Off**: sound effects only.

The **Techno 1–4** button switches between four styles; the tempo rises a little with every track:

| Style | Character | Tempo |
|---|---|---|
| Techno 1 · Acid | squelchy acid bass, pumping | 122–134 BPM |
| Techno 2 · Minimal | rimshot, short sub bass, sparse hats | 124–132 BPM |
| Techno 3 · Hard | distorted kick with rumble, rough bass | 132–142 BPM |
| Techno 4 · Melodic | rolling bass, arpeggiated melody | 126–136 BPM |

The snowmen and snowwomen hop on every kick. **Volume** sets the overall level; sound effects can be switched off separately.

## Run it locally

Download `index.html` and open it in a browser. That is all: one file, no build step, no libraries.

Runs in any current browser (Chrome, Firefox, Safari, Edge), on desktop and mobile. The interface is German by default, with an English switch.

## Contributing

Ideas, bug reports and changes are welcome. This is a hobby project, so please be patient: I usually reply within a week.

- Open an **issue** to suggest an idea or report a bug.
- To change something: fork the repository, edit `index.html`, and open a **pull request**. Please keep it a single self-contained file.
- New texts go into the `T` object for both languages (German and English).
- A new music style is one block in the `STYLES` object: copy one and adjust tempo, patterns and voices.

## Privacy

The published game counts visits and a few game events (start, tracks reached, style, music mode, language) anonymously with [GoatCounter](https://www.goatcounter.com): no cookies, no personal data.

## Credits

Made by [Willi](https://www.linkedin.com/in/willischroll/) ([wovjip](https://github.com/wovjip)), built with the help of Claude Code. The synth voices are adapted from [Tonbahn](https://github.com/wovjip/tonbahn).

## License

[MIT](LICENSE)
