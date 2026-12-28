# Source

`lab.js` is the code of my lab. It makes the cases and marks my answers.

Every round in `lab/` says its skill, seed and level. The same three always give the same cases, so you can check any score:

```
node --input-type=module -e "import { make } from './src/lab.js'; console.log(make('pay', 12345, 1).cases)"
```

Everything in it is made up. No real money, bill or machine is involved.
