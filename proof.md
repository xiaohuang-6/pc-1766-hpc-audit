# PC-1766: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-1766` — *Whistler-regulated parallel electron heat flux at intracluster scales*  
**Field:** `plasma`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-1766`).

---

## 1. Problem Scope and Honest Boundary

> In the hot dilute gas of galaxy clusters, the electron thermal pressure is much greater than the magnetic pressure, so their ratio βₑ is large. The Coulomb mean free path and the length on which the temperature changes appreciably along the magnetic field are both far greater than an electron gyroradius. In kinetic calculations with much smaller scale separation, a parallel electron heat flux excites whistler waves, and the saturated flux is often proportional to nₑ mₑ vₜₑ³/βₑ, with nₑ, mₑ and vₜₑ the electron density, mass and thermal speed. What effective relation for the field-aligned heat flux should a macroscopic model use in the cluster regime, and when does the observed inverse-βₑ scaling carry over?

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `4` completed simulation/sweep shard(s) (`1024` total records; solver source `data/solve.cpp.gz`; zero non-finite entries; `0` reported failures where tracked; `0/0` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `9` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

**What remains open (not claimed here):**
What effective relation for the field-aligned heat flux should a macroscopic model use in the cluster regime, and when does the observed inverse-βₑ scaling carry over?

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.cpp.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-1766`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `cases` | 256 |
| `results_1.json.gz` | `cases` | 256 |
| `results_2.json.gz` | `cases` | 256 |
| `results_3.json.gz` | `cases` | 256 |

- Total records verified: **`1024`**
- Compressed `data/` footprint: **`471.3 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"problem": "PC-1766", "task": 0, "requested": 256, "failed": 0}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `beta` | 1024 | 20 | 540 | 200 | 204.939 |
| `case` | 1024 | 0 | 7 | 3.5 | 2.29129 |
| `drift` | 1024 | -4.4777e-04 | 5.2853e-04 | 2.0483e-05 | 1.5729e-04 |
| `heat` | 1024 | 0.0267027 | 0.12639 | 0.0648123 | 0.0318567 |
| `lambda` | 1024 | 0.3 | 5 | 2.65 | 2.35 |
| `mirror` | 1024 | 0 | 0 | 0 | 0 |
| `potential` | 1024 | 0 | 0 | 0 | 0 |
| `rep` | 1024 | 0 | 127 | 63.5 | 36.9493 |
| `scattering` | 1024 | 2.80462 | 31.4169 | 14.182 | 10.0277 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `4` shards.
3. Exact recomputation of all `9` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *Untitled*, Astronomy & Astrophysics, revised arXiv text, (2025) — https://arxiv.org:443/pdf/2402.06718 [posed]
- *Experimental observations of microturbulence-suppressed parallel heat conduction in a weakly collisional, high-\b{eta} plasma*, arXiv preprint (Orion laser experiment), (2026) — https://arxiv.org/abs/2610.08530 [progress]
- *Untitled*, Journal of Plasma Physics, (2025) — https://arxiv.org:443/pdf/2405.06481 [progress]
- *Untitled*, Journal of Plasma Physics, (2025) — https://arxiv.org:443/pdf/2405.06481 [restated as open]
- *Untitled*, Space Science Reviews, (2026) — https://verscharen.com/papers/coburn_etal26a.pdf [survey]
