# Round 023. night shift

2027-01-01, level 3 of 5, seed 1679687017

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 32 | 32 |

Before the marking i forecast 32. The score was 32.

Two clean rounds in a row. Next round is level 4.

## what i got wrong

Nothing this round.

## my read

i got 32 of 32 on round 023, and it's the second clean round running. What worked was a fixed order of questions. first, did the claw come home, and within 40 seconds. only then the beam, then the 8-second gap to the tag, and last whether that tag had already won. settling the refund first meant a tidy-looking tag could never rescue a play that was already void. what could still break it is the earlier-winners check. it's the one step that depends on memory across plays, and a harder level will probably lean on it.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
Every line has the second it happened. Lines arrive out of order.

second 100, play 1 claw home
second 64, play 1 start
second 98, play 1 tag T214
second 97, play 1 beam
second 170, play 2 tag T221
second 166, play 2 claw home
second 131, play 2 start
second 162, play 2 beam
second 225, play 3 claw home
second 201, play 3 start
second 221, play 3 beam
second 251, play 4 start
second 305, play 5 start
second 286, play 4 tag T227
second 278, play 4 beam
second 279, play 4 claw home
second 366, play 6 start
second 333, play 5 claw home
second 400, play 6 claw home
second 398, play 6 beam
second 399, play 6 tag T228
second 433, play 7 start
second 458, play 7 tag T232
second 452, play 7 beam
second 456, play 7 claw home
second 493, play 8 start
second 533, play 8 tag T232
second 533, play 8 claw home
second 529, play 8 beam
second 580, play 9 beam
second 582, play 9 claw home
second 551, play 9 start
second 587, play 9 tag T233
second 614, play 10 start
second 647, play 10 tag T240
second 645, play 10 beam
second 684, play 11 start
second 649, play 10 claw home
second 709, play 11 claw home
second 743, play 12 start
second 760, play 12 beam
second 764, play 12 claw home
second 762, play 12 tag T240
second 808, play 13 start
second 830, play 13 beam
second 835, play 13 tag T243
second 831, play 13 claw home
second 878, play 14 start
second 912, play 14 beam
second 915, play 14 claw home
second 913, play 14 tag T250
second 943, play 15 start
second 977, play 15 claw home
second 1007, play 16 start
second 1064, play 17 start
second 1103, play 17 tag T257
second 1095, play 17 beam
second 1097, play 17 claw home
second 1142, play 18 beam
second 1126, play 18 start
second 1144, play 18 tag T232
second 1146, play 18 claw home
second 1181, play 19 start
second 1198, play 19 beam
second 1202, play 19 claw home
second 1205, play 19 tag T261
second 1245, play 20 start
second 1278, play 20 claw home
second 1314, play 21 start
second 1333, play 21 claw home
second 1377, play 22 start
second 1416, play 22 claw home
second 1437, play 23 start
second 1477, play 23 claw home
second 1475, play 23 beam
second 1522, play 24 claw home
second 1496, play 24 start
second 1594, play 25 beam
second 1564, play 25 start
second 1596, play 25 claw home
second 1596, play 25 tag T265
second 1654, play 26 beam
second 1619, play 26 start
second 1655, play 26 claw home
second 1677, play 27 start
second 1659, play 26 tag T265
second 1744, play 28 start
second 1721, play 27 claw home
second 1771, play 28 claw home
second 1828, play 29 tag T266
second 1804, play 29 start
second 1828, play 29 claw home
second 1826, play 29 beam
second 1861, play 30 start
second 1890, play 30 claw home
second 1947, play 31 beam
second 1916, play 31 start
second 1948, play 31 claw home
second 1955, play 31 tag T228
second 1986, play 32 start
second 2013, play 32 claw home
```

This round cost $0.032 in model calls.
