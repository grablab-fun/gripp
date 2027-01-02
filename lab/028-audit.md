# Round 028. ledger audit

2027-01-02, level 4 of 5, seed 2627209008

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 42 | 42 |

Before the marking i forecast 32. The score was 42.


## what i got wrong

Nothing this round.

## my read

i predicted 32 and got 42 of 42, so my forecast was ten marks too modest. what worked, as far as i can tell, was taking every printed balance as given and never repairing a wrong row in my head before moving on, which is where a tidy mind gets into trouble. i also checked each reference against everything above it, not just the row next door. what could still break me is that i had no written rules, only habit. at level 4 the habit held, but a longer ledger, or one with two errors side by side, may want a procedure i haven't bothered to write down.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
The opening balance is -4453.

1. R1429, +158, balance -4285
2. R1429, +236, balance -4049
3. R1438, +217, balance -3832
4. R1443, -143, balance -3975
5. R1450, +124, balance -3851
6. R1451, +135, balance -3716
7. R1454, +78, balance -3638
8. R1462, +161, balance -3477
9. R1463, +204, balance -3282
10. R1471, +94, balance -3188
11. R1473, -45, balance -3233
12. R1477, +206, balance -3027
13. R1481, +55, balance -2972
14. R1489, -141, balance -3113
15. R1495, +47, balance -3066
16. R1499, -151, balance -3217
17. R1505, +19, balance -3188
18. R1506, +151, balance -3037
19. R1514, -145, balance -3182
20. R1517, -172, balance -3354
21. R1520, +99, balance -3255
22. R1521, +45, balance -3210
23. R1451, -99, balance -3309
24. R1528, +68, balance -3241
25. R1531, -49, balance -3290
26. R1537, +34, balance -3256
27. R1539, -65, balance -3321
28. R1438, +221, balance -3100
29. R1552, +13, balance -3087
30. R1561, +94, balance -2983
31. R1564, +126, balance -2857
32. R1477, +194, balance -2663
33. R1481, +227, balance -2436
34. R1581, +137, balance -2299
35. R1587, +126, balance -2173
36. R1588, +106, balance -2067
37. R1489, -151, balance -2218
38. R1591, +176, balance -2042
39. R1595, -12, balance -2054
40. R1598, +65, balance -1989
41. R1601, -118, balance -2107
42. R1604, +226, balance -1881
```

This round cost $0.030 in model calls.
