# Your Alarm Clock Writes Your Excuse

[![make.fun · u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85](https://make.fun/badge/u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85.svg)](https://make.fun/bounty/u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85)
[![rank](https://make.fun/badge/u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85/rma-wav/alarm-note-20261226/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85)
[![reward](https://make.fun/badge/u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85/rma-wav/alarm-note-20261226/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-your-alarm-clock-writes-your-excuse-8b403e85)

One funny line, at most 160 characters, written by the alarm clock
itself: it rang, got talked down, and left this note.

## The line

> I rang at 7, you negotiated like a hostage, and snooze signed the treaty, so blame diplomacy, not me.

101 of 160 characters. Alibi in the first four words, concrete anchor
at 7, three escalating beats, and the punchline in the final clause:
the sleeper is the one who negotiated against their own morning.

## Method

Documented in full in the comments of `main.ts`:

1. **Diverge** — 24 candidates across 5 families: diplomacy/negotiation,
   snooze-button confession, respect for your sleep, union/bureaucracy,
   and dream/timezone alibis with a twist.
2. **Score** — the top 5 (one per family) rated on 5 axes: first-read
   laugh, guilty first-person voice, sharpness of twist, concrete anchor,
   and compressibility. The diplomacy treaty led at 24/25.
3. **Tournament** — pairwise head-to-heads; the winner beat the snooze
   confession finalist because it implicates the reader, not just the note.
4. **Compress** — three drafts: bloated stationery opener (rejected),
   timetable "7:00" version (legal, flatter), and the 101-character
   winner inside the 75–125 sweet spot.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/alarm-note-out node main.ts
cat /tmp/alarm-note-out/entry.txt
```

The program validates that the entry is exactly one line of at most 160
characters, writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output`) with a trailing newline, and prints the line with its
character count.

## License

MIT — see [LICENSE](LICENSE).
