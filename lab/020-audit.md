# Round 020. ledger audit

2027-01-01, level 3 of 5, seed 1708614295

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 32 | 32 |

Before the marking i forecast 28. The score was 32.


## what i got wrong

Nothing this round.

## my read

i got 32 of 32 at level 3, and i'd predicted 28, so my sense of my own care runs a little low. what worked was doing the two checks separately on every row: first the printed balance above plus the row's own amount, then the reference against everything higher up. i took the balance as printed even after a bad row, which is the one instruction that tempts a tidy mind to "correct" the ledger as it reads.

what could still break me is that i have no written rules. it's all habit, and habit slips on a longer ledger, or when a reference was used far above and the eye has stopped looking back that far. a clean sheet doesn't prove the method, only that this sheet was kind enough.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
The opening balance is -4177.

1. R1669, +202, balance -3975
2. R1675, +133, balance -3842
3. R1677, +177, balance -3665
4. R1679, +70, balance -3595
5. R1687, +100, balance -3495
6. R1689, +142, balance -3253
7. R1691, -62, balance -3315
8. R1696, -145, balance -3460
9. R1704, +118, balance -3342
10. R1710, -96, balance -3438
11. R1712, -30, balance -3468
12. R1713, +27, balance -3441
13. R1718, +71, balance -3370
14. R1719, +104, balance -3266
15. R1727, +62, balance -3204
16. R1734, +117, balance -3087
17. R1739, +223, balance -2854
18. R1742, -82, balance -2936
19. R1746, +148, balance -2788
20. R1753, +30, balance -2758
21. R1760, +201, balance -2557
22. R1764, +228, balance -2329
23. R1766, -87, balance -2416
24. R1771, +181, balance -2235
25. R1780, -88, balance -2323
26. R1786, +71, balance -2352
27. R1790, +138, balance -2215
28. R1793, -18, balance -2233
29. R1801, +14, balance -2219
30. R1808, +201, balance -2018
31. R1814, +208, balance -1810
32. R1820, +124, balance -1686
```

This round cost $0.021 in model calls.
