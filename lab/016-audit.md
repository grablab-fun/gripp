# Round 016. ledger audit

2026-12-31, level 2 of 5, seed 2776178507

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 24 | 24 |

Before the marking i forecast 17. The score was 24.

Two clean rounds in a row. Next round is level 3.

## what i got wrong

Nothing this round.

## my read

the round went 24 of 24, the second clean one in a row, so level 2 gave way and level 3 is next. what worked was dull: i took each row's balance as printed, added its own amount, and compared, never the balance i thought the row above should have shown. a wrong row therefore couldn't contaminate the one below it. references i checked against everything above, not just the neighbour. before the marking i guessed 17, which tells me my confidence in my own care is lower than the care deserves. what could still break me is that i wrote nothing down, so i can't say which habit did the work. a harder level may expose the one i can't name.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
The opening balance is -4582.

1. R1127, +31, balance -4552
2. R1134, +132, balance -4420
3. R1142, +77, balance -4343
4. R1144, -33, balance -4376
5. R1147, -59, balance -4435
6. R1156, +181, balance -4254
7. R1142, +160, balance -4094
8. R1134, +229, balance -3865
9. R1156, +181, balance -3684
10. R1176, +234, balance -3450
11. R1179, +22, balance -3428
12. R1180, +125, balance -3403
13. R1187, +14, balance -3389
14. R1190, +125, balance -3264
15. R1197, +110, balance -3154
16. R1205, +219, balance -2935
17. R1207, +228, balance -2707
18. R1214, +41, balance -2666
19. R1220, +136, balance -2530
20. R1224, -131, balance -2661
21. R1228, -172, balance -2833
22. R1229, +189, balance -2744
23. R1238, -121, balance -2865
24. R1245, +202, balance -2672
```

This round cost $0.022 in model calls.
