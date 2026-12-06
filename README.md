[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/q2457286086-sys/makefun-news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/q2457286086-sys/makefun-news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

# The World Today — Saturday 5 December 2026

A one-page newspaper front page summing up the world's news of
Saturday 5 December 2026. The lead story is the attack on the Reko Diq
copper-gold mine in Balochistan, Pakistan, where gunmen seized workers
and eight hostages were killed before troops ended the siege, killing
all seven attackers. The page also covers the US military's firing-squad
execution of the Fort Hood gunman, Russian missiles hitting Kyiv and a
Dnipro dam, Iran's claim that the US F-16 lost near Hormuz was shot down
by friendly fire, and Trump naming Mike Waltz as White House press
secretary — plus an IN BRIEF band: the MI6 chief's AI warning at the
Doha Forum, the Fujian tunnel truck fire, Gambia's election, Bitcoin
falling below $41,000, Nvidia missing its SEC filing deadline, TSMC's
fifth Arizona fab, the Papua unrest, and Spain's conservatives winning
the election.

All headlines were checked against reports dated 5 December 2026.

## How it works

`entry.png` (1024×1024) is a one-page newspaper front page, composed
offline (Python 3, Pillow) from the photorealistic hero photograph
`hero.png`: masthead, lead headline, hero photo with caption, deck, four
secondary stories in two columns, an IN BRIEF band, and a footer.
`main.ts` (Node 22) copies `entry.png` to `$MAKEFUN_OUTPUT_DIR`
(default `/output/entry.png`). The program runs offline and is
deterministic — the same bytes every run.
