# RAG benchmark: smoke profile, ArcadeDB 26.11.1

| Run | |
|---|---|
| Started / finished | 2026-12-15T19:35:24.077334250Z / 2026-12-15T19:45:41.169426540Z |
| Machine | Intel(R) Core(TM) i7-9700K CPU @ 3.60GHz, 4 cores, 46.0 GiB RAM |
| JVM | 21.0.13.1 (OpenJDK 64-Bit Server VM 21.0.13.1+2-1-26.04.1-Ubuntu), max heap 8.0 GiB |
| Git | 380056ae09f2286affb7906632e42450aa6b1978 |
| Dataset | nq, seed 42, k = 100, 1 repetition(s) |
| Embeddings | bge-small-en-v1.5, query embedding p50 5.44 ms (not included below) |

## Load

| Target | Tier | Loaded | Load s | Docs/s | Time to searchable s | Disk MiB | Live heap MiB | Peak heap MiB (incl. garbage) | Server peak MiB |
|---|---|---|---|---|---|---|---|---|---|
| arcadedb-embedded | smoke | 100,000 / 100,000 | 12.3 | 8,160.8 | 15.8 | 326 | 554 | 5,877 | – |
| arcadedb-remote | smoke | 100,000 / 100,000 | 34.3 | 2,915.9 | 22.4 | 322 | 88 | 8,632 | 4,726 |

arcadedb-remote (smoke): arcadedata/arcadedb:26.11.1, server CPUs 4-7, heap 4g, client CPUs 0-3, query timeout 25000 ms. Time to searchable = until a probe query succeeds and the server is idle (embedded: forced graph build).

## Scenarios

| Tier | Target | Scenario | nDCG@10 | Recall@10 | Recall@100 | MRR@10 | ANN R@10 | ANN R@100 | p50 ms | p95 ms | p99 ms | Cold p50 ms | Failed | Empty | Skipped | Short | efSearch |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| smoke | arcadedb-embedded | dense | 0.8536 | 0.9421 | 0.9796 | 0.8344 | 0.9919 | 0.9831 | 2.25 | 2.69 | 3.07 | 2.27 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-asis | 0.8551 | 0.9501 | 0.9810 | 0.8327 | – | – | 16.89 | 34.44 | 44.00 | 17.31 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense | 0.8501 | 0.9386 | 0.9769 | 0.8310 | 0.9928 | 0.9834 | 18.28 | 20.78 | 22.38 | 18.52 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-asis | 0.8517 | 0.9469 | 0.9783 | 0.8293 | – | – | 32.10 | 51.48 | 60.98 | 32.29 | 0 | 0 | 0 | 0.0% | store default |

Latency is the median across repetitions of each repetition's percentile; the cold pass runs first and doubles as warm-up. Full details: `result.json`.

Data: BEIR (Thakur et al., 2021), Natural Questions (Kwiatkowski et al., 2019), CC BY-SA.
