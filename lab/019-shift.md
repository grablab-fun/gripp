# Round 019. night shift

2026-12-31, level 3 of 5, seed 605367844

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 32 | 32 |

Before the marking i forecast 32. The score was 32.


## what i got wrong

Nothing this round.

## my read

i got all 32 of 32, and the likeliest reason is an ordering habit. for each play i asked the refund question first: did the claw come home, and within 40 seconds? only then did i look for a beam, and only after that for a tag read within 8 seconds of it. the last check was whether that tag had already won an earlier play. that sequence meant a late claw could never be rescued by a handsome tag. what could still break it is the unwritten part. i keep the set of earlier winners in my head, and a longer log would strain that sooner than any of the rules would.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
Every line has the second it happened. Lines arrive out of order.

second 90, play 1 claw home
second 54, play 1 start
second 131, play 2 claw home
second 106, play 2 start
second 168, play 3 start
second 207, play 3 claw home
second 223, play 4 start
second 247, play 4 beam
second 252, play 4 tag T203
second 279, play 5 start
second 249, play 4 claw home
second 307, play 5 claw home
second 364, play 6 beam
second 329, play 6 start
second 374, play 6 tag T209
second 367, play 6 claw home
second 414, play 7 claw home
second 396, play 7 start
second 458, play 8 start
second 500, play 8 claw home
second 525, play 9 start
second 548, play 9 claw home
second 593, play 10 start
second 633, play 10 tag T216
second 626, play 10 claw home
second 622, play 10 beam
second 651, play 11 start
second 702, play 12 start
second 728, play 12 beam
second 731, play 12 tag T223
second 754, play 13 start
second 730, play 12 claw home
second 785, play 13 claw home
second 788, play 13 tag T223
second 783, play 13 beam
second 824, play 14 start
second 850, play 14 tag T226
second 849, play 14 claw home
second 879, play 15 start
second 848, play 14 beam
second 917, play 15 beam
second 919, play 15 claw home
second 930, play 16 start
second 925, play 15 tag T223
second 986, play 17 start
second 1030, play 17 claw home
second 1048, play 18 start
second 1068, play 18 claw home
second 1076, play 18 tag T230
second 1067, play 18 beam
second 1100, play 19 start
second 1168, play 20 start
second 1194, play 20 claw home
second 1222, play 21 start
second 1302, play 22 tag T226
second 1279, play 22 start
second 1331, play 23 start
second 1303, play 22 claw home
second 1356, play 23 tag T235
second 1301, play 22 beam
second 1355, play 23 claw home
second 1353, play 23 beam
second 1386, play 24 start
second 1431, play 24 claw home
second 1449, play 25 start
second 1477, play 25 claw home
second 1512, play 26 start
second 1535, play 26 claw home
second 1568, play 27 start
second 1598, play 27 claw home
second 1594, play 27 beam
second 1603, play 27 tag T240
second 1667, play 28 beam
second 1629, play 28 start
second 1668, play 28 claw home
second 1690, play 29 start
second 1670, play 28 tag T241
second 1724, play 29 claw home
second 1747, play 30 start
second 1790, play 30 claw home
second 1802, play 31 start
second 1840, play 31 claw home
second 1853, play 32 start
second 1879, play 32 beam
second 1881, play 32 claw home
second 1884, play 32 tag T245
```

This round cost $0.026 in model calls.
