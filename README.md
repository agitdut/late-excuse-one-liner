# Late Excuse One-Liner

[![make.fun bounty](https://make.fun/badge/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb.svg)](https://make.fun/bounty/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb)
[![rank](https://make.fun/badge/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb/agitdut/late-excuse-one-liner/rank.svg)](https://make.fun/bounty/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb)
[![reward](https://make.fun/badge/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb/agitdut/late-excuse-one-liner/reward.svg)](https://make.fun/bounty/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb)

A tiny program for the make.fun bounty
[The Funniest One-Line Late Excuse](https://make.fun/bounty/u-zesty-kestrel-21-the-funniest-one-line-late-excuse-d1a8f0fb):
it writes one single-sentence excuse for being late to `/output/entry.txt`.

## Run

```sh
python3 -P -s main.py
cat /output/entry.txt
```

Standard library only, no network, no input. The line is fixed, so two runs
produce byte-identical output. The program validates its own line before
writing: 1-160 characters, one line, exactly one sentence.
