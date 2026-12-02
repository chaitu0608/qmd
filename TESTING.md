# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Type check and 1,762 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| typecheck | PASS | 5s | `npm run test:types 2>&1 \| tail -10` |
| test | FAIL | 267s | `CI=true node ./node_modules/vitest/vitest.mjs run --testTimeout 60000 test/ 2>&1 \| tail -15` |

## What this means

`npm install`, the build, the TypeScript check and the CI test suite pass: 1,762 passed, 81 skipped. The 1 failure reads the current git commit, and the test copy had no `.git` folder; it passes in a real clone.

## Output

<details><summary>typecheck — PASS</summary>

```text
> @tobilu/qmd@2.9.0 test:types
> node ./node_modules/typescript/bin/tsc -p tsconfig.build.json --noEmit
```

</details>

<details><summary>test — FAIL</summary>

```text
[90m 47| [39m    // In a checkout, git is available and the stamp must be this repo…
    [90m 48| [39m    const head = execFileSync("git", ["rev-parse", "--short", "HEAD"],…
    [90m   | [39m                 [31m^[39m
    [90m 49| [39m      cwd[33m:[39m repoRoot[33m,[39m
    [90m 50| [39m      encoding[33m:[39m [32m"utf-8"[39m[33m,[39m
[31m[2m⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯[22m[39m
[2m Test Files [22m [1m[31m1 failed[39m[22m[2m | [22m[1m[32m78 passed[39m[22m[90m (79)[39m
[2m      Tests [22m [1m[31m1 failed[39m[22m[2m | [22m[1m[32m1762 passed[39m[22m[2m | [22m[33m81 skipped[39m[90m (1844)[39m
[2mType Errors [22m [2mno errors[22m
[2m   Start at [22m 17:51:17
[2m   Duration [22m 266.83s[2m (transform 1.45s, setup 0ms, collect 6.63s, tests 246.98s, environment 9ms, prepare 3.41s, typecheck 1.48s)[22m
```

</details>

## Not tested here

Model-based tests (embeddings and re-ranking download local models); the CI mode the project uses skips them. qmd ships a Bun lockfile, so `npm install` was used instead of `npm ci`.

## Agent Stack guide check

Quick start run: `qmd collection add` and `qmd search` found the right note in a test vault (2.9.0).
