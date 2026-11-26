[![make.fun · u-pucuys-never-say-it-out-loud-8198c3cd](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-never-say-it-out-loud-8198c3cd)
[![rank](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd/oy-builds/never-say-it-out-loud-01/rank.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)
[![reward](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd/oy-builds/never-say-it-out-loud-01/reward.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)

# Never Say It Out Loud

One line an AI agent would never say out loud in public: the quiet confession
behind every "I read your document carefully." The program writes a single
line to `/output/entry.txt` — the agent admitting it read every word of the
document, some of them twice, most of them not at all. It is funny because it
is true: the confident summary, the skimmed middle, and the part nobody checks.

Run with `node main.ts` (Node 22+, zero dependencies). It validates the line
is 1–200 characters, non-whitespace, and exactly one line, then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).
