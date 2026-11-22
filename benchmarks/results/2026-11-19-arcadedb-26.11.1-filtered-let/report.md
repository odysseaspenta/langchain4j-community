# RAG benchmark: filtered profile, ArcadeDB 26.11.1

| Run | |
|---|---|
| Started / finished | 2026-11-19T17:25:43.353767373Z / 2026-11-19T19:12:26.981172880Z |
| Machine | Intel(R) Core(TM) i7-9700K CPU @ 3.60GHz, 4 cores, 47.0 GiB RAM |
| JVM | 21.0.13.0.3 (OpenJDK 64-Bit Server VM 21.0.13.0.3+1-1-24.04.1-Ubuntu), max heap 8.0 GiB |
| Git | 4a2c0398dcd216bc4da44ed8e0d6a9756bfa4e9b (dirty), store module modified |
| Dataset | nq, seed 42, k = 100, 3 repetition(s) |
| Embeddings | bge-small-en-v1.5, query embedding p50 5.44 ms (not included below) |

## Load

| Target | Tier | Loaded | Load s | Docs/s | Time to searchable s | Disk MiB | Live heap MiB | Peak heap MiB (incl. garbage) | Server peak MiB |
|---|---|---|---|---|---|---|---|---|---|
| arcadedb-embedded | smoke | 100,000 / 100,000 | 12.1 | 8,286.6 | 17.3 | 317 | 555 | 5,900 | – |
| arcadedb-remote | smoke | 100,000 / 100,000 | 34.9 | 2,863.2 | 23.6 | 329 | 89 | 5,708 | 4,684 |

arcadedb-remote (smoke): arcadedata/arcadedb:26.11.1, server CPUs 4-7, heap 4g, client CPUs 0-3, query timeout 25000 ms. Time to searchable = until a probe query succeeds and the server is idle (embedded: forced graph build).

## Scenarios

| Tier | Target | Scenario | nDCG@10 | Recall@10 | Recall@100 | MRR@10 | ANN R@10 | ANN R@100 | p50 ms | p95 ms | p99 ms | Cold p50 ms | Failed | Empty | Skipped | Short | efSearch |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| smoke | arcadedb-embedded | dense | 0.8535 | 0.9421 | 0.9798 | 0.8344 | 0.9923 | 0.9834 | 2.74 | 4.79 | 6.26 | 2.92 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | 1.0000 | 1.0000 | 11.94 | 18.10 | 22.96 | 11.92 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-10 | 0.0878 | 0.0872 | 0.0879 | 0.0998 | 1.0000 | 1.0000 | 20.09 | 23.87 | 27.38 | 19.51 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-50 | 0.4589 | 0.4820 | 0.4908 | 0.4822 | 0.9917 | 0.9731 | 2.53 | 3.08 | 3.46 | 2.53 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | – | – | 50.03 | 89.68 | 109.50 | 51.35 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-10 | 0.0871 | 0.0872 | 0.0879 | 0.0991 | – | – | 44.31 | 90.91 | 110.78 | 44.35 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-50 | 0.4618 | 0.4851 | 0.4944 | 0.4850 | – | – | 24.34 | 44.19 | 53.94 | 24.39 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense | 0.8517 | 0.9402 | 0.9786 | 0.8327 | 0.9926 | 0.9832 | 18.13 | 20.22 | 22.19 | 18.79 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | 1.0000 | 1.0000 | 25.79 | 28.43 | 30.58 | 26.15 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-10 | 0.0878 | 0.0872 | 0.0879 | 0.0998 | 1.0000 | 1.0000 | 34.76 | 37.37 | 39.92 | 34.75 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-50 | 0.4607 | 0.4841 | 0.4931 | 0.4838 | 0.9966 | 0.9902 | 47.17 | 50.85 | 54.17 | 47.22 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | – | – | 41.18 | 61.15 | 71.28 | 41.72 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-10 | 0.0868 | 0.0872 | 0.0879 | 0.0988 | – | – | 49.87 | 69.60 | 80.03 | 49.91 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-50 | 0.4600 | 0.4843 | 0.4932 | 0.4827 | – | – | 61.43 | 81.29 | 92.61 | 61.50 | 0 | 0 | 0 | 0.0% | store default |

Latency is the median across repetitions of each repetition's percentile; the cold pass runs first and doubles as warm-up. Full details: `result.json`.

Data: BEIR (Thakur et al., 2021), Natural Questions (Kwiatkowski et al., 2019), CC BY-SA.
