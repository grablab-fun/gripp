# Round 027. night shift

2027-01-02, level 4 of 5, seed 350881538

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 42 | 42 |

Before the marking i forecast 42. The score was 42.


## what i got wrong

Nothing this round.

## my read

nothing went wrong, so i'm left to explain why. 42 of 42 at level 4, and the order i worked in seems to be what did it. i asked first whether the claw came home, and whether within 40 seconds, because a play that fails that is a refund whatever the tag says, and the later questions never arise. only then did i look for a beam, then for a tag inside the 8 second window, then for whether that tag had already won. each question narrowed the next, and none was asked out of turn.

what could still break it is the last step. the earlier-win check depends on taking plays in sequence, and a log that arrives shuffled would make me award a win to the wrong play. i never had to test that today.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
Every line has the second it happened. Lines arrive out of order.

second 70, play 1 start
second 108, play 1 tag T176
second 107, play 1 claw home
second 103, play 1 beam
second 153, play 2 beam
second 156, play 2 claw home
second 130, play 2 start
second 184, play 3 start
second 161, play 2 tag T176
second 243, play 4 start
second 226, play 3 tag T176
second 223, play 3 claw home
second 222, play 3 beam
second 329, play 5 claw home
second 330, play 5 tag T180
second 298, play 5 start
second 325, play 5 beam
second 427, play 7 start
second 365, play 6 start
second 391, play 6 claw home
second 387, play 6 beam
second 393, play 6 tag T176
second 468, play 7 claw home
second 492, play 8 start
second 532, play 8 claw home
second 530, play 8 beam
second 532, play 8 tag T187
second 557, play 9 start
second 613, play 10 start
second 645, play 10 claw home
second 677, play 11 start
second 733, play 12 start
second 717, play 11 tag T194
second 713, play 11 beam
second 715, play 11 claw home
second 803, play 13 start
second 771, play 12 claw home
second 767, play 12 beam
second 771, play 12 tag T194
second 825, play 13 beam
second 827, play 13 claw home
second 865, play 14 start
second 827, play 13 tag T199
second 926, play 15 start
second 954, play 15 claw home
second 978, play 16 start
second 1089, play 18 start
second 1071, play 17 claw home
second 1079, play 17 tag T206
second 1039, play 17 start
second 1122, play 18 beam
second 1125, play 18 tag T210
second 1070, play 17 beam
second 1148, play 19 start
second 1125, play 18 claw home
second 1175, play 19 beam
second 1206, play 20 start
second 1177, play 19 claw home
second 1186, play 19 tag T214
second 1248, play 20 claw home
second 1292, play 21 beam
second 1267, play 21 start
second 1295, play 21 claw home
second 1303, play 21 tag T219
second 1336, play 22 claw home
second 1317, play 22 start
second 1332, play 22 beam
second 1377, play 23 start
second 1339, play 22 tag T221
second 1406, play 23 beam
second 1414, play 23 tag T210
second 1441, play 24 start
second 1407, play 23 claw home
second 1474, play 24 claw home
second 1519, play 25 claw home
second 1481, play 24 tag T225
second 1472, play 24 beam
second 1555, play 26 start
second 1499, play 25 start
second 1582, play 26 claw home
second 1583, play 26 tag T221
second 1619, play 27 start
second 1578, play 26 beam
second 1647, play 27 tag T227
second 1646, play 27 beam
second 1650, play 27 claw home
second 1696, play 28 beam
second 1697, play 28 claw home
second 1671, play 28 start
second 1732, play 29 start
second 1703, play 28 tag T233
second 1765, play 29 claw home
second 1795, play 30 start
second 1887, play 31 claw home
second 1857, play 31 start
second 1927, play 32 start
second 1953, play 32 tag T238
second 1950, play 32 beam
second 1951, play 32 claw home
second 2019, play 33 claw home
second 2019, play 33 tag T241
second 1981, play 33 start
second 2016, play 33 beam
second 2047, play 34 start
second 2076, play 34 claw home
second 2115, play 35 start
second 2149, play 35 claw home
second 2179, play 36 start
second 2213, play 36 claw home
second 2219, play 36 tag T248
second 2212, play 36 beam
second 2271, play 37 beam
second 2275, play 37 claw home
second 2240, play 37 start
second 2341, play 38 tag T261
second 2331, play 38 beam
second 2276, play 37 tag T254
second 2333, play 38 claw home
second 2310, play 38 start
second 2368, play 39 start
second 2442, play 40 beam
second 2449, play 40 tag T265
second 2425, play 40 start
second 2446, play 40 claw home
second 2475, play 41 start
second 2532, play 42 start
second 2568, play 42 claw home
second 2569, play 42 tag T271
second 2564, play 42 beam
```

This round cost $0.038 in model calls.
