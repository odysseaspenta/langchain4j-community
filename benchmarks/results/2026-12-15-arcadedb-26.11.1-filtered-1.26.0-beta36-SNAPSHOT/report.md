# RAG benchmark: filtered profile, ArcadeDB 26.11.1

| Run | |
|---|---|
| Started / finished | 2026-12-15T19:45:52.275706631Z / 2026-12-15T21:28:11.071674099Z |
| Machine | Intel(R) Core(TM) i7-9700K CPU @ 3.60GHz, 4 cores, 46.0 GiB RAM |
| JVM | 21.0.13.1 (OpenJDK 64-Bit Server VM 21.0.13.1+2-1-26.04.1-Ubuntu), max heap 8.0 GiB |
| Git | 380056ae09f2286affb7906632e42450aa6b1978 |
| Dataset | nq, seed 42, k = 100, 3 repetition(s) |
| Embeddings | bge-small-en-v1.5, query embedding p50 5.44 ms (not included below) |

## Load

| Target | Tier | Loaded | Load s | Docs/s | Time to searchable s | Disk MiB | Live heap MiB | Peak heap MiB (incl. garbage) | Server peak MiB |
|---|---|---|---|---|---|---|---|---|---|
| arcadedb-embedded | smoke | 100,000 / 100,000 | 10.8 | 9,226.7 | 15.8 | 280 | 553 | 5,898 | – |
| arcadedb-remote | smoke | 100,000 / 100,000 | 34.3 | 2,913.1 | 22.2 | 321 | 89 | 8,663 | 4,637 |

arcadedb-remote (smoke): arcadedata/arcadedb:26.11.1, server CPUs 4-7, heap 4g, client CPUs 0-3, query timeout 25000 ms. Time to searchable = until a probe query succeeds and the server is idle (embedded: forced graph build).

## Scenarios

| Tier | Target | Scenario | nDCG@10 | Recall@10 | Recall@100 | MRR@10 | ANN R@10 | ANN R@100 | p50 ms | p95 ms | p99 ms | Cold p50 ms | Failed | Empty | Skipped | Short | efSearch |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| smoke | arcadedb-embedded | dense | 0.8529 | 0.9412 | 0.9789 | 0.8340 | 0.9925 | 0.9832 | 2.27 | 2.67 | 2.80 | 2.29 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | 1.0000 | 1.0000 | 11.43 | 12.47 | 13.27 | 11.63 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-10 | 0.0878 | 0.0872 | 0.0879 | 0.0998 | 1.0000 | 1.0000 | 19.40 | 20.32 | 21.42 | 19.41 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-50 | 0.4587 | 0.4819 | 0.4908 | 0.4819 | 0.9916 | 0.9730 | 2.41 | 2.83 | 2.97 | 2.41 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | – | – | 47.00 | 80.60 | 97.47 | 48.68 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-10 | 0.0871 | 0.0872 | 0.0879 | 0.0991 | – | – | 41.39 | 82.61 | 99.14 | 41.36 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-50 | 0.4615 | 0.4848 | 0.4941 | 0.4847 | – | – | 23.18 | 40.31 | 48.97 | 23.17 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense | 0.8503 | 0.9386 | 0.9770 | 0.8312 | 0.9925 | 0.9832 | 17.87 | 18.89 | 20.41 | 18.18 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | 1.0000 | 1.0000 | 25.21 | 27.28 | 29.92 | 25.38 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-10 | 0.0878 | 0.0872 | 0.0879 | 0.0998 | 1.0000 | 1.0000 | 34.21 | 35.68 | 38.74 | 34.22 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-50 | 0.4593 | 0.4828 | 0.4915 | 0.4823 | 0.9959 | 0.9901 | 46.09 | 48.76 | 52.57 | 46.14 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | – | – | 39.98 | 58.86 | 68.46 | 40.35 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-10 | 0.0868 | 0.0872 | 0.0879 | 0.0988 | – | – | 48.73 | 67.38 | 77.27 | 48.74 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-50 | 0.4584 | 0.4827 | 0.4919 | 0.4809 | – | – | 60.76 | 79.83 | 89.31 | 60.76 | 0 | 0 | 0 | 0.0% | store default |

Latency is the median across repetitions of each repetition's percentile; the cold pass runs first and doubles as warm-up. Full details: `result.json`.

Data: BEIR (Thakur et al., 2021), Natural Questions (Kwiatkowski et al., 2019), CC BY-SA.
