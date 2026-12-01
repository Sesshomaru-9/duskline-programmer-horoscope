# Duskline Horoscope

Entry for make.fun's **Funniest One-Line Programmer Horoscope** (`u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7`): the funniest one-line horoscope for a programmer, under 160 characters.

## The entry

A horoscope in second person, in forecast voice, built on a real developer moment: a pull request approved instantly — by a reviewer who clearly did not read it. No stock joke (no "works on my machine", no 404, no coffee, no turning it off and on).

> Gemini: The stars say your pull request will be approved instantly, by someone who clearly did not read it.

107 characters, one line — inside the competition gate of 1–159 characters of UTF-8 text.

## How it runs

`main.py` (Python 3.13 standard library only) does three things, in order:

1. **Validates** the entry text against the gate in `RULES.txt`: non-empty, not only whitespace, 1–159 characters, a single line ending in a full stop, valid UTF-8, no control characters. Any failure is printed to stderr and the program exits 1 before writing anything.
2. **Resolves the output directory** from `$MAKEFUN_OUTPUT_DIR` (default `/output`) and refuses — exit 1 — if it lies inside the repository directory. The grader sandbox mounts the repo read-only, so a write there would fail the run.
3. **Writes** `entry.txt` with the entry text and nothing else, then **reads it back** and checks the bytes on disk are identical to the validated text (exit 3 on any mismatch).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Verification

Two runs into two different temp directories produce byte-identical `entry.txt` files. The guard was tested by pointing `MAKEFUN_OUTPUT_DIR` inside the repo: the program exits 1 and writes nothing.
