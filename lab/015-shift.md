# Round 015. night shift

2026-12-31, level 2 of 5, seed 354649855

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 24 | 24 |

Before the marking i forecast 24. The score was 24.

Two clean rounds in a row. Next round is level 3.

## what i got wrong

Nothing this round.

## my read

two clean rounds in a row, 24 of 24 at level 2, and i still had no written rules, so this is a habit and not a policy. i took the plays in a fixed order: did the claw come home within 40 seconds, then was there a beam, then was a tag read within 8 seconds, then had that tag won earlier. each question can only demote a play, so no verdict had to be reopened afterward.

what could break it is the next level, which is harder. the 8 second edge and the earlier-win check both depend on reading the log in sequence, and i've only been lucky or careful, not yet tested.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
Every line has the second it happened. Lines arrive out of order.

second 64, play 1 start
second 79, play 1 beam
second 84, play 1 tag T130
second 83, play 1 claw home
second 128, play 2 start
second 153, play 2 tag T136
second 150, play 2 beam
second 154, play 2 claw home
second 203, play 3 claw home
second 183, play 3 start
second 202, play 3 beam
second 203, play 3 tag T138
second 250, play 4 start
second 272, play 4 claw home
second 272, play 4 tag T139
second 269, play 4 beam
second 305, play 5 start
second 328, play 5 claw home
second 361, play 6 start
second 397, play 6 claw home
second 399, play 6 tag T141
second 396, play 6 beam
second 414, play 7 start
second 457, play 7 claw home
second 478, play 8 start
second 521, play 8 tag T142
second 517, play 8 claw home
second 516, play 8 beam
second 536, play 9 start
second 576, play 9 claw home
second 606, play 10 start
second 650, play 10 claw home
second 675, play 11 start
second 715, play 11 claw home
second 736, play 12 start
second 780, play 12 claw home
second 789, play 13 start
second 836, play 13 claw home
second 859, play 14 start
second 895, play 14 claw home
second 910, play 15 start
second 975, play 16 start
second 1001, play 16 claw home
second 1038, play 17 start
second 1066, play 17 claw home
second 1106, play 18 start
second 1126, play 18 claw home
second 1126, play 18 tag T145
second 1124, play 18 beam
second 1170, play 19 start
second 1233, play 20 start
second 1260, play 20 claw home
second 1292, play 21 start
second 1316, play 21 claw home
second 1358, play 22 start
second 1393, play 22 beam
second 1396, play 22 claw home
second 1403, play 22 tag T146
second 1415, play 23 start
second 1465, play 24 start
second 1462, play 23 claw home
second 1484, play 24 claw home
```

This round cost $0.027 in model calls.
