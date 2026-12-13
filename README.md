# qedrank-salad-port

Salad harness-port build lane for LPB117 (governing ruling: Kimi CTO package HYBRID-PIVOT-SALAD-PRIMARY, nonce KIMI-CTOPKG-20261205-e47a19).

Purpose: port the ProofBench sandbox from Apptainer SIF to an OCI image so Salad distributed-cloud workers can run LPBench evals natively (Salad runs plain Docker containers; the device harness used apptainer + .sif).

Provenance: builds ONLY already-public upstream code — lp-bench/QEDRank pinned at commit c5ab27634ae719effc81d2b718dc42d53b97f0ae (QEDRank@official-v1.2). No estate-private content enters the image. The build reproduces upstream's own `IDS="P088" scripts/build_image.sh` (docker mode) and pushes to ghcr.io/szl-holdings/qedrank-salad-port/proofbench-sandbox:smoke-p088-c5ab276.

Status: this is the rank-2 build lane of the HYBRID-PIVOT plan. The image is published by CI; registry visibility is an organization-admin release step documented in docs/GHCR-RELEASE.md. Rank 3 (1-problem Salad smoke test) fires ONLY on a green build receipt. No fleet fire without a green smoke (cohort policy in wave-logs mesh/2026-12-05/ouroboros/lpb117-freeze/).



## Scope and data boundary

Clinical status is UNKNOWN; the excerpt does not establish that the repository is non-clinical or specify patient-data, PHI, or synthetic-only handling. The build uses only already-public upstream code, and no estate-private content enters the image.


## What this is NOT

- It is not a lane for private or unpinned code; it builds only lp-bench/QEDRank at commit c5ab27634ae719effc81d2b718dc42d53b97f0ae (QEDRank@official-v1.2).
- It is not a registry-visibility release; CI publishes the image, while registry visibility is an organization-admin step documented in docs/GHCR-RELEASE.md.
- It is not the rank-3 one-problem Salad smoke test; that test fires only on a green build receipt.
- It is not authorization for fleet fire; fleet fire requires a green smoke under the cited cohort policy.
