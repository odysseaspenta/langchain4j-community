# RAG benchmark: filtered profile, ArcadeDB 26.12.1

| Run | |
|---|---|
| Started / finished | 2026-12-09T17:58:00.396928582Z / 2026-12-09T19:24:27.997655893Z |
| Machine | Intel(R) Core(TM) i7-9700K CPU @ 3.60GHz, 4 cores, 47.0 GiB RAM |
| JVM | 21.0.13.1 (OpenJDK 64-Bit Server VM 21.0.13.1+2-1-24.04.1-Ubuntu), max heap 8.0 GiB |
| Git | 4a2c0398dcd216bc4da44ed8e0d6a9756bfa4e9b (dirty), store module modified |
| Dataset | nq, seed 42, k = 100, 3 repetition(s) |
| Embeddings | bge-small-en-v1.5, query embedding p50 5.44 ms (not included below) |

## Load

| Target | Tier | Loaded | Load s | Docs/s | Time to searchable s | Disk MiB | Live heap MiB | Peak heap MiB (incl. garbage) | Server peak MiB |
|---|---|---|---|---|---|---|---|---|---|
| arcadedb-embedded | smoke | 100,000 / 100,000 | 14.4 | 6,931.1 | 19.8 | 341 | 401 | 4,899 | – |
| arcadedb-remote | smoke | 100,000 / 100,000 | 36.7 | 2,721.4 | 27.3 | 332 | 90 | 9,642 | 4,678 |

arcadedb-remote (smoke): arcadedata/arcadedb:26.12.1, server CPUs 4-7, heap 4g, client CPUs 0-3, query timeout 25000 ms. Time to searchable = until a probe query succeeds and the server is idle (embedded: forced graph build).

## Scenarios

| Tier | Target | Scenario | nDCG@10 | Recall@10 | Recall@100 | MRR@10 | ANN R@10 | ANN R@100 | p50 ms | p95 ms | p99 ms | Cold p50 ms | Failed | Empty | Skipped | Short | efSearch |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| smoke | arcadedb-embedded | dense | 0.8549 | 0.9436 | 0.9812 | 0.8357 | 0.9929 | 0.9835 | 2.42 | 3.00 | 3.23 | 2.50 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | 1.0000 | 1.0000 | 12.36 | 13.79 | 15.27 | 12.41 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-10 | 0.0878 | 0.0872 | 0.0879 | 0.0998 | 1.0000 | 1.0000 | 21.22 | 23.43 | 24.60 | 21.27 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | dense-filtered-50 | 0.4597 | 0.4830 | 0.4919 | 0.4829 | 0.9915 | 0.9732 | 2.52 | 3.11 | 3.32 | 2.53 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | – | – | 27.52 | 31.41 | 34.48 | 28.16 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-10 | 0.0871 | 0.0872 | 0.0879 | 0.0991 | – | – | 33.94 | 39.99 | 42.34 | 33.99 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-embedded | hybrid-filtered-50 | 0.4621 | 0.4854 | 0.4944 | 0.4853 | – | – | 13.19 | 15.57 | 16.58 | 13.20 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense | 0.8498 | 0.9382 | 0.9765 | 0.8308 | 0.9923 | 0.9833 | 19.30 | 22.54 | 24.03 | 19.63 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | 1.0000 | 1.0000 | 28.19 | 30.36 | 32.13 | 28.36 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-10 | 0.0878 | 0.0872 | 0.0879 | 0.0998 | 1.0000 | 1.0000 | 36.16 | 38.83 | 41.36 | 36.18 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | dense-filtered-50 | 0.4602 | 0.4837 | 0.4926 | 0.4832 | 0.9963 | 0.9902 | 47.66 | 52.11 | 59.50 | 47.03 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-1 | 0.0069 | 0.0063 | 0.0063 | 0.0087 | – | – | 31.49 | 34.15 | 36.46 | 52.30 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-10 | 0.0868 | 0.0872 | 0.0879 | 0.0988 | – | – | 39.95 | 42.83 | 45.53 | 39.96 | 0 | 0 | 0 | 0.0% | store default |
| smoke | arcadedb-remote | hybrid-filtered-50 | 0.4593 | 0.4839 | 0.4931 | 0.4818 | – | – | 50.64 | 53.83 | 57.39 | 50.60 | 0 | 0 | 0 | 0.0% | store default |

Latency is the median across repetitions of each repetition's percentile; the cold pass runs first and doubles as warm-up. Full details: `result.json`.

Data: BEIR (Thakur et al., 2021), Natural Questions (Kwiatkowski et al., 2019), CC BY-SA.
