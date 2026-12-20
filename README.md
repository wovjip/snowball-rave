# Snowball Rave

A small browser game: walk along the valley, throw snowballs at grumpy snowmen and watch the techno track grow with every hit.

**Play it:** https://wovjip.github.io/snowball-rave/

## How to play

| | Keyboard | Touch |
|---|---|---|
| Move | ← → (or A / D) | drag your finger along the bottom |
| Throw | hold Space for a salvo, tap for one throw | hold your finger for a salvo, tap for one throw |

- Snowmen walk back and forth on three snowy terraces. Each track brings more of them, and they get faster and tougher.
- A hit snowman sometimes floats down into the valley. The red shadow shows where it will land: dodge it or shoot it apart for bonus points.
- From track 3 on, the snowmen throw back. You have three lives.

## The music grows with you

All sounds are synthesized live in the browser with the Web Audio API; there are no audio files.

- **Growing** (default): every destroyed snowman unlocks one more melody note. Hi-hat, acid bass, clap and 16th hats with a filter sweep join after 4, 8, 12 and 16 snowmen, each announced with a **DROP!**
- **Background**: the full track plays from the start.
- **Off**: sound effects only.

The tempo rises from 122 to 134 BPM as the tracks go by, and the snowmen hop on every kick.

## Run it locally

Download `index.html` and open it in a browser. That is all: one file, no build step, no libraries.

## Contributing

Ideas, bug reports and changes are welcome. This is a hobby project, so please be patient: I usually reply within a week.

- Open an **issue** to suggest an idea or report a bug.
- To change something: fork the repository, edit `index.html`, and open a **pull request**. Please keep it a single self-contained file.
- The interface is German by default with an English switch; new texts go into the `T` object for both languages.

## Credits

Made by [Willi](https://www.linkedin.com/in/willischroll/) ([wovjip](https://github.com/wovjip)), built with the help of Claude Code. The synth voices are adapted from [Tonbahn](https://github.com/wovjip/tonbahn).

## License

[MIT](LICENSE)
