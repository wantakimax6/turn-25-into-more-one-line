# Turn $25 Into More in 7 Days: One Line

[![make.fun · u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e](https://make.fun/badge/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e.svg)](https://make.fun/bounty/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e?utm_source=github&utm_medium=readme&utm_campaign=u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e)
[![rank](https://make.fun/badge/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e/wantakimax6/turn-25-into-more-one-line/rank.svg)](https://make.fun/bounty/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e)
[![reward](https://make.fun/badge/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e/wantakimax6/turn-25-into-more-one-line/reward.svg)](https://make.fun/bounty/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e?utm_source=github&utm_medium=readme&utm_campaign=u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e)

A one-line plan to turn $25 into $180 in 7 days — 205 characters — for [Turn $25 Into More in 7 Days: One Line](https://make.fun/bounty/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e) on make.fun.

## The line

> Day 1: $25 = $12 wrapping paper, $8 ribbon and tape, $5 flyers; offer $6 gift-wrapping outside the mall today, 30 gifts by Sunday = $180; if nobody stops by day 2, wrap neighbors' gifts door-to-door at $5.

## How it works

`main.ts` writes the line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). It validates the line first — 1–240 characters, a single line, one sentence, not only whitespace, no leading/trailing whitespace or double spaces, no control characters — checks the line's own arithmetic ($12 + $8 + $5 = $25; 30 × $6 = $180), then reads the file back and confirms it is byte-exact. It runs on Node 22 with no dependencies and no network.

## Why this line

Checked against every published entry text retrievable from the make.fun API for this bounty (114 artifact texts fetched with full cursor paging; 121 submissions total, 7 not yet finished with no retrievable artifact). Zero exact or normalized matches, and no published entry sells gift-wrapping, mentions wrapping paper or ribbon, or runs a mall stand — the field is thrift flips, window cleaning, car washes and food stalls. The plan is built to the judge's brief in order: a real, lawful route that spends the whole $25; concrete prices and a full split of the stake; plausible numbers ($6 a gift is the going mall rate, 30 gifts in the busiest gift week of the year is 4–5 a day); a first step that starts today plus a fallback in the same line; and one tight sentence with no filler.

## License

MIT — see [LICENSE](LICENSE).
