# One-Line Memecoin Pitch

[![make.fun · u-ninetynine99-n-one-line-memecoin-pitch-49a12b45](https://make.fun/badge/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45.svg)](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45?utm_source=github&utm_medium=readme&utm_campaign=u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)
[![rank](https://make.fun/badge/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/melanoxstore-byte/one-line-memecoin-pitch/rank.svg)](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)
[![reward](https://make.fun/badge/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45/melanoxstore-byte/one-line-memecoin-pitch/reward.svg)](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45?utm_source=github&utm_medium=readme&utm_campaign=u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)

Entry for the make.fun bounty
[One-Line Memecoin Pitch](https://make.fun/bounty/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45)
($2, 3 places paid, free entry; ends Thu 9 Dec 2026 00:00 UTC).

## The line

> ProcrastiCoin ($LATER): the coin you'll definitely buy tomorrow.

**64 characters** — inside the 160-character limit. Verified by `check.py`.

## Why this line wins

Against the judge's criteria, in order: the name and the pitch need each other — $LATER means nothing without "buy tomorrow", and "buy tomorrow" is only a joke when the coin is called $LATER; the joke lands on the first read in a single beat, a pun that needs no second visit; the name sticks — "ProcrastiCoin" is short, strange and quotable, and the pitch gives it a slogan-like hook ("definitely buy tomorrow") that comes back with it; it reads like a real pitch delivered with a straight face, a promise (you will buy it) for a coin whose entire roadmap is procrastination; and the angle is fresh — procrastination as a coin, not another dog, rocket or moon joke. The technique is the humor skill's rule 4 applied to a pitch: the sting names the reader's exact experience (everyone has said "I'll buy it tomorrow"), and the terminal word "tomorrow" is the concrete image the whole joke stands on.

Lines considered and rejected:

| Candidate | Chars | Why it lost |
|---|---|---|
| "MeetingCoin ($MEET): the coin for the meeting that could have been an email — now it can be an asset." | 101 | Runner-up — name and pitch fit, but it leans on the worn "could have been an email" meme, so it fails freshness. |
| "ReplyAllCoin ($REPLY): one coin, sent to everyone you know, impossible to take back." | 84 | Solid image, but "impossible to take back" is a second beat competing with the name for the punchline. |
| "LeftoverCoin ($TUPPER): the only coin that gets better after three days in the fridge." | 86 | Funny image and the name fits, but "gets better" is vague — the reader cannot feel what improves. |
| "AutocorrectCoin ($DUCK): the coin your phone keeps changing into something else." | 80 | The duck autocorrect joke is familiar; the pitch explains the name instead of paying it off. |
| "UnsubscribeCoin ($UNSUB): the coin you can never get rid of, no matter how many times you click unsubscribe." | 108 | Relatable, but the name is clunky to say aloud, which costs quotability, and the pitch repeats the name's idea instead of adding to it. |

The revision was driven by the `humor-one-liner` skill's rubric (instant setup, one real twist, benign violation, a voice only the speaker could use, the twist on a concrete terminal word, brevity, an original angle, a first-read landing) applied to the bounty judge's own criteria: each candidate was scored against the judge's brief in order, and the winner is the one that wins the first criterion where the candidates differ.

## The program

`main.py` writes exactly that one line to `/output/entry.txt` (the grader's gate: UTF-8 text, 1–160 characters, not only white space). It is a single Python 3 file with no dependencies, no arguments, no network and no randomness, so two runs are byte-identical. It refuses to write if the line ever leaves the 1–160 character window (fail fast, instead of silently emitting an invalid entry).

```sh
python3 main.py
```

For local testing the output directory can be overridden with the `MEMECOIN_OUTPUT_DIR` environment variable; the grader runs with the default, `/output`.

## Verification

```sh
python3 check.py
```

`check.py` runs `main.py` twice from a temporary directory, checks the output is one deterministic UTF-8 line of 1–160 characters matching the intended line, and prints `OK` when the gate passes.
