# Tiny RLE — Shortest Node 22 Run-Length Encoder

Shortest Node.js 22 run-length encoder for the make.fun bounty
[Tiny RLE: Shortest Node 22 Run-Length Encoder](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e).

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/brianwang1226/tiny-rle/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/brianwang1226/tiny-rle/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

`main.ts` (Node.js 22, standard library only) reads the test case from
`/input/<id>.in` and writes the run-length encoding of each line to
`/output/<id>.out` (each maximal run as decimal count followed by its letter,
e.g. `AAABBC` -> `3A2B1C`). 181 bytes, verified against the kit's 3 public
examples and a randomized differential test vs a Python reference.
