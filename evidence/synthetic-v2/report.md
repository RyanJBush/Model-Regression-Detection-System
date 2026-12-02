# Model regression report: `regression_detected`

- **Decision:** `regression_detected` (exit code 1)
- **Reason:** mean paired macro\_recall delta at k=3 is -1/20, exactly -0.05; the boundary passes \(policy synthetic-v2\). Group 'ten-relevant-documents': regression\_detected, mean paired delta -1/10, threshold -0.05.

## Policy

- version `synthetic-v2`, method `bm25`, metric `macro_recall`, k=3, absolute tolerance `0.05`
- policy file sha256 `cdde46b494828ebd8cf33e80a5f85e1c4958053bf369983ffc87095db0abba74`
- note: fixture-only tolerance; real tolerance and baseline approval are pending

## Compared runs

| side | run_id | file | file sha256 | code fingerprint sha256 | git |
|---|---|---|---|---|---|
| baseline | `813a82f53efc225ec25248c6030b4e73` | `fixtures/synthetic-v1/baseline.run.json` | `e09c06922c7670e7c679f3906426c806a0aa97d57970bb3822a67fc8b4a7af43` | `4411897436698a094a9c6d015b1c8cedd06bfd4226d730b91dbfb4c8f66a115c` | `{"available": false, "reason": "synthetic fixture"}` |
| candidate | `0dcc7f4d0968b617b3fa51f783b38891` | `fixtures/synthetic-v1/candidate_boundary.run.json` | `8bba44b3db4eeaed353dcd99a3334a9a633fa045952ca601443a374905608e4f` | `50e3a8d5ca6e321deb6ac452b09bd76df10e82d1e5d188871ab922a88fd9dc54` | `{"available": false, "reason": "synthetic fixture"}` |

- baseline sha256 pinned to `e09c06922c7670e7c679f3906426c806a0aa97d57970bb3822a67fc8b4a7af43`: verified

## Counts

- total queries 3, scored 2, unscored 1

## Aggregate (macro_recall @ 3)

- baseline mean: 13/20 (0.650000)
- candidate mean: 3/5 (0.600000)
- mean delta: -1/20 (-0.050000)
- block when below: -1/20 (-0.050000) (strict)

## Query group

- group: `ten-relevant-documents`
- required queries: `q01`
- mean delta: -1/10 (-0.100000)
- block when below: -1/20 (-0.050000)
- overall passed: True, group passed: False

## Largest drops

| query | baseline | candidate | delta |
|---|---|---|---|
| `q01` | 3/10 (0.300000) | 1/5 (0.200000) | -1/10 (-0.100000) |

## Per-query deltas (scored)

| query | baseline | candidate | delta |
|---|---|---|---|
| `q01` | 3/10 (0.300000) | 1/5 (0.200000) | -1/10 (-0.100000) |
| `q02` | 1 (1.000000) | 1 (1.000000) | 0 (0.000000) |

## Unscored queries (excluded from both means)

- `q08`: status `no_judged_relevant`, recall null on both sides

## Informational

- bm25 overall latency (not used in the decision): `{"baseline": {"median_ns": 102000.0, "n": 3, "p95_ns": 103000.0}, "candidate": {"median_ns": 112000.0, "n": 3, "p95_ns": 113000.0}}`

## Reproduce

```bash
python -m mrds --baseline fixtures/synthetic-v1/baseline.run.json --candidate fixtures/synthetic-v1/candidate_boundary.run.json --policy fixtures/synthetic-v2/policy.json --out-dir evidence/synthetic-v2 --baseline-sha256 e09c06922c7670e7c679f3906426c806a0aa97d57970bb3822a67fc8b4a7af43 --policy-sha256 cdde46b494828ebd8cf33e80a5f85e1c4958053bf369983ffc87095db0abba74
```
