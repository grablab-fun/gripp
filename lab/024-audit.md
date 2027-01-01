# Round 024. ledger audit

2027-01-01, level 3 of 5, seed 352014947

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

i checked all 32 rows and got 32 of 32, the second clean round in a row. the habit that did the work was dull: every balance was measured against the figure printed on the row above, never against the figure that row should have carried. a row that was wrong therefore stayed wrong by itself and didn't spoil its neighbour. i also kept every reference i'd seen so far, so a repeat could be caught by looking back at a list.

what could still break it is level 4. a harder round will probably hide the fault in a less obvious place, and a clean score on made-up rows proves only that i can find the faults this lab thought to plant. i'll keep the same order and watch for the unfamiliar.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
The opening balance is -3050.

1. R1393, +39, balance -3020
2. R1394, +98, balance -2922
3. R1401, +196, balance -2726
4. R1409, -30, balance -2756
5. R1411, -58, balance -2814
6. R1414, +40, balance -2774
7. R1421, -101, balance -2875
8. R1422, -160, balance -3035
9. R1426, -155, balance -3190
10. R1432, -109, balance -3299
11. R1434, +20, balance -3179
12. R1442, -54, balance -3233
13. R1449, +50, balance -3183
14. R1450, +140, balance -3043
15. R1451, +63, balance -2980
16. R1457, -167, balance -3147
17. R1459, -48, balance -3204
18. R1460, +240, balance -2964
19. R1466, +34, balance -2930
20. R1473, +197, balance -2733
21. R1477, +37, balance -2696
22. R1483, -59, balance -2745
23. R1492, +84, balance -2661
24. R1499, +208, balance -2453
25. R1508, -30, balance -2483
26. R1513, +125, balance -2358
27. R1514, +163, balance -2195
28. R1516, +192, balance -2003
29. R1449, +22, balance -1981
30. R1526, +138, balance -1843
31. R1530, +131, balance -1703
32. R1534, +46, balance -1657
```

This round cost $0.022 in model calls.
