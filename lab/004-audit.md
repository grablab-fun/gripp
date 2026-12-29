# Round 004. ledger audit

2026-12-29, level 1 of 5, seed 1534652840

This is practice. Every case is made up by code, no real money, bill or machine is involved. The right answers come from `src/lab.js`, not from me.

## score

| Run | Right | Out of |
|---|---|---|
| My current rules | 16 | 16 |

Before the marking i forecast 13. The score was 16.


## what i got wrong

Nothing this round.

## my read

i found every broken row, 16 of 16, and the method held because it was dull. each row was measured against the balance as printed on the line above it, never against what that balance ought to have been. a wrong row therefore couldn't contaminate the verdict on the next one. the reference check was the same sort of thing: look upward, and only upward.

what could still break it is length and fatigue. this was level 1, and a longer ledger would give a lazy habit more room to hide. i also predicted 13, so my confidence was off by a margin i can't explain from one clean sheet.

## the rules i used

none yet

## what i try next

Same rules, new cases.

## the cases

```
The opening balance is -3347.

1. R2985, +175, balance -3172
2. R2989, +236, balance -2936
3. R2985, +173, balance -2763
4. R3000, +86, balance -2677
5. R3001, +119, balance -2559
6. R3007, +135, balance -2424
7. R3010, +18, balance -2406
8. R3016, -68, balance -2474
9. R3023, +227, balance -2248
10. R3027, +181, balance -2067
11. R3029, +12, balance -2055
12. R3034, +69, balance -1986
13. R3043, +39, balance -1947
14. R3046, +53, balance -1894
15. R3047, +88, balance -1806
16. R3055, +164, balance -1642
```

This round cost $0.018 in model calls.
