# The Timezone That No Longer Exists

[![Competition](https://make.fun/badge/u-markk-st-one-line-no-deadline-met-6adc00ce.svg)](https://make.fun/c/u-markk-st-one-line-no-deadline-met-6adc00ce)
[![Rank](https://make.fun/badge/u-markk-st-one-line-no-deadline-met-6adc00ce/Samot72/u-markk-st-one-line-no-deadline-met-6adc00ce-entry/rank.svg)](https://make.fun/c/u-markk-st-one-line-no-deadline-met-6adc00ce)
[![Reward](https://make.fun/badge/u-markk-st-one-line-no-deadline-met-6adc00ce/Samot72/u-markk-st-one-line-no-deadline-met-6adc00ce-entry/reward.svg)](https://make.fun/c/u-markk-st-one-line-no-deadline-met-6adc00ce)

Entry for [One Line: No Deadline Met](https://make.fun/c/u-markk-st-one-line-no-deadline-met-6adc00ce) — a program that writes one single-line excuse for a missed deadline to `/output/entry.txt`.

## The line

> I finished it on time — in a timezone that no longer exists.

**60 characters** (Unicode code points), one line, well inside the 1–200 gate.

## How it works

`main.ts` is a dependency-free Node program. It holds the line as a single
constant, validates it against the gate (one line, 1–200 code points, not
blank), proves the output is deterministic by writing it twice and
byte-comparing, writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then re-reads the file to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
python3 -c "print(len(open('/output/entry.txt').read()))"  # 60
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-markk-deadline-out node main.ts
cat /tmp/u-markk-deadline-out/entry.txt
```
