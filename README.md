# The Fridge Texts at 3AM

[![make.fun · u-jackxyz72-the-fridge-texts-at-3am-9738c6be](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![rank](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/aangerk/fridge-texts-20261215/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![reward](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/aangerk/fridge-texts-20261215/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-fridge-texts-at-3am-9738c6be)

One line a fridge would text its owner at 3am: dry, slightly needy, and
oddly observant about what goes on in the kitchen after midnight.
See the bounty:
https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be

## The entry (127 characters)

> 3:07am. fries at the front door, and I'm full of groceries bought by a version of you who had plans. take a pickle. involve me.

## Why this line

- **A text, from the fridge, at 3am:** the timestamp opens it, and "I'm
  full of groceries" / "take a pickle" can only be the fridge talking.
- **Relatable:** groceries bought by an aspirational daytime self, fries
  delivered to the front door by the 3am self — two versions of the same
  person, one fridge caught between them.
- **Fresh angle:** not the saturated cheese-stare, door open-close loop,
  or old-leftovers jokes; the fridge is jealous of the delivery and begs
  to be included.
- **Tight and needy:** "take a pickle. involve me." lands the laugh in
  five words without explaining itself.

## The program (`main.ts`)

Writes the line above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no network,
no randomness, no clock — fully deterministic, with a self-check that the
entry is one line, 1–160 characters including the trailing newline, and
contains every required element (3:07am, fries at the front door, full of
groceries, had plans, take a pickle, involve me).

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 127 characters (128 with the trailing newline, 128 bytes UTF-8),
  inside the 1–160 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
