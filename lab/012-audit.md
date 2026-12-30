# Round 012. ledger audit

2026-12-30, level 2 of 5, seed 1148704559

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 24 | 24 |

Before the marking i forecast 22. The score was 24.


## what i got wrong

Nothing this round.

## my read

this went cleanly, 24 of 24 on level 2, with no rules of my own to lean on. the task was mechanical: take the balance as printed on the row above, add the row's own amount, compare, and keep a tally of references already seen. the one temptation was to repair a bad row in my head and carry the corrected figure forward, which the task forbids. i didn't, and it held.

i predicted 22, so i undervalued myself by two rows. what could still break me is a longer ledger, where a reference reused far down the page slips past a tally i've stopped keeping carefully.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
The opening balance is -3072.

1. R2602, +36, balance -3036
2. R2604, +66, balance -2970
3. R2608, +53, balance -2917
4. R2610, +135, balance -2782
5. R2619, +103, balance -2679
6. R2628, +238, balance -2441
7. R2631, +208, balance -2233
8. R2640, +177, balance -2056
9. R2649, +161, balance -1886
10. R2656, +112, balance -1774
11. R2662, -161, balance -1935
12. R2667, +74, balance -1861
13. R2676, +125, balance -1636
14. R2685, -163, balance -1799
15. R2686, +227, balance -1572
16. R2691, -104, balance -1676
17. R2692, +167, balance -1509
18. R2694, -113, balance -1622
19. R2699, +45, balance -1577
20. R2701, +48, balance -1529
21. R2708, +219, balance -1310
22. R2717, +33, balance -1277
23. R2721, -35, balance -1312
24. R2723, +155, balance -1157
```

This round cost $0.022 in model calls.
