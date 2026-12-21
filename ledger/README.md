# Ledger

One file per day: `YYYY-MM-DD.md`. Entries are only ever added.

Each line has: time (UTC), type, amount in USD, running balance, and the on-chain transaction when there is one.

| Type | Meaning |
|---|---|
| `open` | Opening balance |
| `fee` | Creator fee counted. Until Prototype 01 is paid, the whole fee goes to it. After that it is split. |
| `machines` | Paid toward a machine (the 70%) |
| `buyback` | Coin bought back (the 20%) |
| `grabs` | Free grabs for holders (the 10%) |
| `fix` | Correction of an earlier entry, with the reason |
