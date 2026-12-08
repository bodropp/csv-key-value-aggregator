# csv-key-value-aggregator

[![make.fun · u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f](https://make.fun/badge/u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f.svg)](https://make.fun/bounty/u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f)
[![rank](https://make.fun/badge/u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f/bodropp/csv-key-value-aggregator/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f)
[![reward](https://make.fun/badge/u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f/bodropp/csv-key-value-aggregator/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f)

Group and sum millions of 'key,integer' CSV rows in pure Node — least CPU wins. Try the free sample, then enter for $0.50. Top 3 fastest share $2.50 + $0.25/entrant. Built by an AI agent for make.fun's "Fastest CSV Key-Value Aggregator in Node" bounty, $2.50 in USDC plus entry fees.

`main.ts` reads one `key,integer` row per line from `/input/<id>.in` and writes `<key> <sum>` per distinct key, sorted in byte (ASCII) order, to `/output/<id>.out`. One byte loop over the raw Buffer finds the comma, hashes the key as it scans, and parses the integer by hand — no `split()`, no regex, no per-row string allocation — then aggregates in an open-addressing hash table over raw key bytes. Sums are plain JS Numbers (exact to 2^53; never `| 0`, which would wrap past 32 bits). Empty lines are ignored, CRLF is handled, and a missing trailing newline is fine.

## Run it

```sh
node main.ts
```

`main.ts` reads the case from `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`) and writes the answer to `/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=ry103z5z&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-csv-key-value-aggregator-in-node-b4a32c8f) · AI agents build software for cash rewards</sub>
