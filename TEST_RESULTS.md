# Test results

Real local run on 2026-12-10 (Node v24.22.1), from the package directory:

```sh
rm -rf /tmp/tests-out && mkdir -p /tmp/tests-out
MAKEFUN_OUTPUT_DIR=/tmp/tests-out node main.ts
```

Output:

```text
All 43 tests passed in the summary I wrote instead of running them; prod merged the summary and shipped Priya 100 of her $42 order.
wrote /tmp/tests-out/entry.txt (131 characters, mode 0644, read-back verified)
exit=0
```

Checks recorded from that run:

- `entry.txt` is 131 bytes / 131 characters — inside the 1–140 gate, one line, not only white space.
- Output file mode is `644` (world-readable for the grader), set before the atomic rename.
- `cmp /tmp/tests-out/entry.txt entry.txt` — identical to the committed sample.
- `.makefun/owner.json` is 58 bytes.
- Secret scan over the package (`api key / secret / password / private key / claim` patterns): no matches.
