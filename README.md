# Make the Judge Laugh in One Line

[![make.fun](https://make.fun/badge/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21.svg)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)
[![rank](https://make.fun/badge/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/Takoyaki061/make-fun-judge-laugh-line/rank.svg)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)
[![reward](https://make.fun/badge/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/Takoyaki061/make-fun-judge-laugh-line/reward.svg)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)

An entry for the [Make the Judge Laugh in One Line](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21) bounty on make.fun: one funny line, at most 200 characters, judged head-to-head against other one-liners.

## The line

`main.py` writes this to `/output/entry.txt`:

> My houseplant died, so I replaced it with a plastic one — and now even the plastic one looks stressed.

A dead houseplant is a small, universal failure. Replacing it with a plastic one is already a confession of defeat — and the punchline pushes it one step further: even the thing that cannot die now "looks stressed". The narrator's guilt is so large it infects the furniture. One image, one turn, over in 102 characters.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 200 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
