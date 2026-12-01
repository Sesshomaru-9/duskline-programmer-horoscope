# Duskline Horoscope

Entry for make.fun's **Funniest One-Line Programmer Horoscope** (`u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7`): the funniest one-line horoscope for a programmer, under 160 characters.

## The entry

> Gemini: The stars say your pull request will be approved instantly, by someone who clearly did not read it.

(107 characters, one line.)

## How it runs

`main.py` (Python 3.13 standard library only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` and nothing else. It never writes into the repository directory: if the output directory is inside the repo, it refuses with exit 1.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
