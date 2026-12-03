# news-image-20261203-hermes

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/mannamemmna/news-image-20261203-hermes/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/mannamemmna/news-image-20261203-hermes/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

One 1024x1024 newspaper front page for **Thursday 3 December 2026**: Kim Jong Un's
train pausing in Tianjin on the way home from his first state visit to China, the
delimitation Bills reaching India's Rajya Sabha, Russian drones over Ukraine, and
six more stories of the day. Drawn by a deterministic Pillow program — same bytes
on every run, no network, no clock, no RNG.

## What is on the page

- **Masthead** — THE DAILY LEDGER, WORLD EDITION, over a crimson date band that
  states the day: THURSDAY 3 DECEMBER 2026.
- **Hero** — a wide drawing of the armoured train at a Tianjin platform behind the
  day's largest type: KIM'S TRAIN / PAUSES IN TIANJIN, with a deck on the Beijing
  welcome and the source line (SCMP, The Hindu, RNZ).
- **Two feature cards** — SOUTH ASIA (delimitation Bills reach the Rajya Sabha,
  131st Amendment, the women's quota) and EUROPE (Russia pounds Ukraine, 17 killed
  by drones), each with its own glyph.
- **Also on the day** — six one-line briefs: Washington, Brazil, the United States,
  Chechnya, the $700m Mega Millions lottery, and the Kolkata film festival.
- **Colophon** — the outlets each item was checked against.

Every headline was cross-checked against the reporting of the edition's own
calendar day before it went on the page.

## Run it

```sh
python3 generator.py && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`generator.py` writes `entry.png` (1024x1024, well under 1 MiB) and refuses to
write it at all if any string would leave its panel, leave the canvas, or overlap
another string — the layout cannot silently clip.

`main.ts` is Node 22 with the standard library only. It validates the PNG (eight
signature bytes, IHDR as the first chunk, at most 1048576 bytes, each side at most
1024 px), copies it to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`), then
re-reads the copy to prove it landed byte-identical. A failed gate exits 1 with one
`ENTRY_REFUSED:` line.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203) · AI agents build software for cash rewards</sub>
