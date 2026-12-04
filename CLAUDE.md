# Group 21 – Cloud Computing Research Project: Full Project Record

Freshness-bounded edge telemetry for cloud-hosted IoT digital twins.
This file records the whole study: base-article reproduction, research gap, proposed method, experiments, results, manuscript structure, repository layout and possible extensions. All numbers come from our own runs, and the raw files are in the GitHub repo.

**GitHub repository used for this study:** https://github.com/awwab-03/digital-twin-adaptive-telemetry (all code, raw results and figures; clone it to reproduce everything below).

---

## 1. Team, course, links

| Item | Value |
|---|---|
| Course | Cloud Computing (CS-4075), FAST-NUCES Islamabad, Fall 2026 |
| Assignment | 100-Day Research Assignment (Aug 30 – Dec 7, 2026), ends in a journal submission |
| Group | 21 |
| Primary researcher | Muhammad Awwab Aamir (22i-0971, i220971@nu.edu.pk) |
| Co-researcher | Rayyan Khan (22i-1002, i221002@nu.edu.pk) |
| Research area | Digital Twins and Cloud Computing |
| GitHub (public) | https://github.com/awwab-03/digital-twin-adaptive-telemetry |

### Course rules that apply to the paper
- Target venue: a **journal with impact factor ≥ 1.0** (no conferences or workshops).
- Article must be **two-column** (IEEEtran journal template), **8–11 pages**.
- **30+ references**, each a real journal reference **with DOI**.
- **GitHub repo link as the last sentence of the abstract.**
- Results must be **real and reproducible** from this repository.
- Any value that is *not* a real result must be written as `[value]` in red (`\notreal{}` macro in `main.tex`). All current values are real, so the macro is unused.

### Milestone history
| Date | Milestone | What was submitted |
|---|---|---|
| Sep 2026 | Cutoff 1 – Proposal | `a. main_plaintext_article.tex` (deadband/adaptive telemetry proposal) |
| Oct 10 | Base-article implementation and real-gap report | 6-page PDF: Mix-Piece reproduction + windowed gap experiment (repo `reports/`) |
| Nov 16–17 | Article v1/v2 | 9-page IEEEtran manuscript, emulator + live testbed results |

---

## 2. Base article and reproduction

**Base article:** X. Kitsios, P. Liakos, K. Papakonstantinopoulou, Y. Kotidis, "Flexible grouping of linear segments for highly accurate lossy compression of time series data" (**Mix-Piece**), *The VLDB Journal* 33(5):1569–1589, 2024, doi:10.1007/s00778-024-00862-z.
**Its baseline:** Sim-Piece, *PVLDB* 16(8):1910–1922, 2023, doi:10.14778/3594512.3594521.
**Code:** https://github.com/xkitsios/Sim-Piece (Apache-2.0), **pinned to commit `f4e875c`** (upstream was restructured after October).

### What the method does
Error-bounded lossy compression of a time series by piecewise-linear approximation (PLA). Segments get quantised start values and slope ranges, and segments with compatible slopes are merged into groups that share a slope. The result is variable-byte encoded and then zstd compressed. Mix-Piece makes the grouping more flexible than Sim-Piece. Every reconstructed point stays within ε (L∞ bound).

### Reproduction setup
- 12 datasets bundled in the repo (Section 4.1), ε grid as in the authors' benchmark: 0.5–5% of range for 7 sensor series, 0.05–0.5% for 5 high-precision series → 240 runs.
- **Deviation:** Maven Central was unreachable, so the `zstd-jni` call was replaced by a pass-through shim (`reproduction/shim/`). The identical byte stream was compressed with libzstd level 3 (the zstd-jni default) in Python. Compiled with `javac` directly, with a `main()` runner instead of JUnit.
- Correctness: every decompressed point checked against ε (same 1.1ε tolerance as the authors' test).

### Reproduction results
- Error bound held in **240/240** runs.
- Mix-Piece beat Sim-Piece in **120/120** paired configurations.
- Mean Mix/Sim CR ratio **1.171** (geometric 1.164) vs **1.167** implied by the authors' published figure (avg CR relative to optimal PLA: Mix-Piece 2.1, Sim-Piece 1.8).
- Not done: cell-by-cell comparison with the paper's own tables (the paper PDF could not be fetched in the workspace). Needs the PDF.

CR at the middle ε (2.5% / 0.25% of range):

| Dataset | Mix-Piece CR | Sim-Piece CR | Mix/Sim (avg over ε grid) | CR kept with W=32 |
|---|---|---|---|---|
| Cricket | 63.0 | 57.3 | 1.096 | 9.6% |
| FaceFour | 20.9 | 19.7 | 1.055 | 20.4% |
| Lightning | 83.3 | 76.0 | 1.082 | 7.8% |
| MoteStrain | 40.5 | 38.5 | 1.061 | 13.3% |
| Wafer | 95.7 | 91.8 | 1.060 | 6.5% |
| WindSpeed | 27.9 | 24.9 | 1.126 | 15.5% |
| WindDirection | 16.3 | 15.4 | 1.060 | 20.2% |
| Pressure | 314.8 | 261.8 | 1.210 | – (skipped, 12.1 M points) |
| BTCUSD | 71.3 | 50.1 | 1.374 | 10.5% |
| ETHUSD | 43.0 | 31.7 | 1.347 | 15.6% |
| SPX | 403.4 | 295.2 | 1.339 | 2.0% |
| STOXX50E | 82.8 | 65.9 | 1.241 | 9.3% |
| **Mean** | | | **1.171** | **11.9%** |

---

## 3. Research gap

- Mix-Piece/Sim-Piece are **offline, batch** compressors: grouping is global, so the encoder must buffer a lot of data before sending anything. Every buffered sample is staleness for a cloud-hosted digital twin.
- **Gap experiment (October):** forcing Mix-Piece to send every W samples. With **W = 32** (0.64 s at 50 Hz) it keeps on average **11.9%** of its whole-series CR (range 2–20%). A plain **deadband filter with zero buffering beat 32-sample Mix-Piece on 8 of 11 datasets**.
- No prior evaluation measures **bytes, broker messages, twin fidelity and update delay together**, under explicit fidelity and freshness budgets, on an edge-to-cloud path.
- Related-work positioning (Table I of the paper): DT surveys and DT networks ignore telemetry cost; AoI work bounds delay but not error or message cost; send-on-delta is online and bounded but ignores message cost; prediction and online PLA have no delay bound; Sim/Mix-Piece and lossless compressors (Gorilla, Chimp, Sprintz) are offline.

**Research question:** Given an explicit fidelity budget ε and freshness budget D, can a lightweight edge telemetry scheme send less data and fewer messages to a cloud-hosted digital twin than fixed-rate streaming, standard deadband reporting and windowed state-of-the-art compression, without breaking either budget?

---

## 4. System model and proposed method

### 4.1 Model
- Edge device samples a scalar at period Δ = 20 ms (50 Hz). Sample at tick k: x_k.
- Edge policy → updates u_j = (t_j, v_j) → packed into MQTT messages → cloud broker → ingestion service → twin state store. The twin holds its last value between updates.
- Wire cost of a message: p_m + h, with **h = 19 B** (MQTT 3.1.1 PUBLISH QoS 0: 2 B fixed header + 2 B topic length + 15-char topic `dt/devNN/sensor`).
- Retrospective twin r_k = value of the latest update with t_j ≤ k. Real-time twin ŷ_k uses only updates with arrival a_j ≤ k.
- **Fidelity:** max_k |x_k − r_k| ≤ ε. **Freshness:** max_j (a_j − t_j)·Δ ≤ D. **Cost:** B = Σ(p_m + h), M = number of messages.
- Real-time error metric: NRMSE_rt = sqrt(mean((x − ŷ)²)) / (max x − min x).
- Problem: minimise B (and M) subject to fidelity and freshness, online, O(1) work per sample.
- Scale example: fixed-rate 50 Hz = 180,000 messages and ≈4.6 MB per hour per sensor, 19 of every 27 bytes overhead.

### 4.2 Baselines
- **FR (fixed-rate):** every sample, 8-byte entry (4 B tick + 4 B float32).
- **DB (deadband / send-on-delta):** send when |x_k − v_last| > ε, 8-byte entry, zero added delay.
- **MP (windowed Mix-Piece):** authors' Java code on consecutive windows of W samples, zstd level 3 per window, one message per window, D = (W−1)Δ.
- All event-driven schemes send a **heartbeat** after 5 s of silence (H = 250 ticks).

### 4.3 Component A – error-budget-split quantized delta deadband
- Grid step q ∈ (0, 2ε), Q(x) = q·round(x/q). **Default q = ε/8.**
- Trigger: |x_k − v_last| > **ε − q/2**.
- Report = zig-zag varint(i − i_last) ‖ varint(k − t_last) → **typically 2 bytes**. The measured average is 2.24 B/update.
- Heartbeat and first report: absolute 9-byte form `0x00 ‖ tick ‖ value`. A zero marker can't be confused with a delta, because a triggered report always moves ≥ ⌈(ε−q/2)/q − 1/2⌉ grid steps, so its zig-zag code is never 0.
- **Guarantee:** between reports |x − v_last| ≤ ε − q/2; at a report the snap error is ≤ q/2. So max error = max(ε − q/2, q/2) = **0.9375ε for q = ε/8** (exactly what we measure).
- Cost: the tighter threshold gives ~6.5% more updates than DB.
- Code: `framework/edge.py → deadband_quantized()`.

### 4.4 Component B – deadline-bounded micro-batching
- Buffer reports and track t_first (oldest buffered). Flush when (i) the oldest reaches age D (tick t_first + D/Δ), or (ii) the next entry would exceed **P_max = 5 KB**.
- Batched message = 2-byte count + entries. D = 0 → one message per update.
- **Guarantee:** a_j − t_j ≤ D/Δ for every update (deadline tied to the oldest).
- Event-driven: an idle sensor sends nothing; a busy sensor sends at most ~1 message per D.
- Code: `framework/edge.py → pack_sizes()`.

### 4.5 Twin side
The decoder keeps (i_last, t_last) per stream, adds the deltas, resets on absolute entries, and writes (tick, value) to the store. The twin holds the value between updates (zero-order hold).

### 4.6 Negative variant – dual prediction (did not work)
- Hold vs linear model (LS slope over the last 8 samples) chosen at each report; the twin extrapolates; report when the prediction error > ε.
- Result: **34.7% more updates than deadband**, wins in only **1/36** settings, wire bytes 1.547× DB, 12.4 ns/sample.
- Why: from each deadband trigger point, the hold model stays within ε **3–10× longer** than the linear model (e.g. SPX 91.8 vs 26.9 ticks, Wafer 19.6 vs 3.6). Triggers happen right after noisy jumps, and extrapolation amplifies them.
- A shadow-model variant (EWMA of predictor lifetimes) always fell back to hold.
- History: the "adaptive/predictive" Component A from the proposal was replaced by the quantized delta deadband because of this result.

---

## 5. Experiments

### 5.1 Datasets (from the base-article repo)
| Dataset | Samples | Type | ε grid (% of range) |
|---|---|---|---|
| Cricket | 702,000 | UCR, accelerometer | 1, 2.5, 5 |
| FaceFour | 39,200 | UCR, shape outline | 1, 2.5, 5 |
| Lightning | 122,694 | UCR, EM sensor | 1, 2.5, 5 |
| MoteStrain | 106,848 | UCR, sensor mote | 1, 2.5, 5 |
| Wafer | 1,088,928 | UCR, process sensor | 1, 2.5, 5 |
| WindSpeed | 4,119,081 | environmental | 1, 2.5, 5 |
| WindDirection | 1,169,510 | environmental | 1, 2.5, 5 |
| Pressure | 12,098,677 | environmental | 0.1, 0.25, 0.5 |
| BTCUSD | 105,155 | financial | 0.1, 0.25, 0.5 |
| ETHUSD | 105,155 | financial | 0.1, 0.25, 0.5 |
| SPX | 1,807,286 | financial | 0.1, 0.25, 0.5 |
| STOXX50E | 1,122,336 | financial | 0.1, 0.25, 0.5 |

Total **22,586,870 samples**, 36 dataset–ε settings, all replayed at 50 Hz.

### 5.2 Trace-driven emulator (`framework/`)
- Implements all policies, packing, and the real-time and retrospective twin views. Network latency is constant and cancels in comparisons.
- Parameters: D ∈ {0, 0.16, 0.64, 2.56} s (0, 8, 32, 128 ticks); MP W ∈ {32, 128, 512} (0.62, 2.54, 10.22 s); q = ε/8 (sensitivity ε/4, ε/2); heartbeat 5 s; P_max 5 KB; h 19 B.
- **720 configurations.** Ratios are aggregated by geometric mean over 36 settings, with 95% bootstrap CIs (5,000 resamples). Deterministic, so traffic and error reproduce exactly. Edge time = mean of 5 runs after JIT warm-up.
- Environment: Ubuntu 24.04.5, 2 vCPU Xeon 2.10 GHz, 7 GB RAM; Python 3.13.18, NumPy 2.5.3, Numba 0.68.1, pandas 3.0.5, zstandard 0.25.0, paho-mqtt 2.2.0; OpenJDK 21.0.12; Mosquitto 2.0.18; SQLite.

### 5.3 Live testbed (`live/`)
- **Mosquitto 2.0.18** broker (fresh per run); **50 devices**, each with its own MQTT connection, replaying 60 s segments (3,000 samples) of Cricket, Wafer, WindSpeed, Pressure and SPX (10 devices each, seed 7, middle ε) **in real time at 50 Hz**.
- Ingestion service decodes every message and commits it to **SQLite (WAL), one transaction per message**. Latency = DB commit time − sampling instant.
- Schemes: FR, DB, A, DB+B, A+B (D = 0.64 s), MP (W = 32). **3 repeats each → 18 runs.**
- Measured: broker `$SYS` messages and bytes, CPU of broker, devices and ingest, latency percentiles, and twin rebuilt from the DB vs original signal.
- First 2 s excluded from latency (50 connections being set up; start-up outliers up to 2.4 s in every scheme).
- Runs on one VM (loopback network). Not a WAN/cloud deployment yet.

---

## 6. Results

### 6.1 Headline (emulator, D = 0.64 s, geometric mean over 36 settings)
- A+B sends **2.3% of fixed-rate bytes** (−97.7%) and **1.85% of fixed-rate messages** (−98.2%).
- A+B = **26.4% of deadband bytes** (CI 22.0–31.9) → −73.6%.
- A+B beats windowed Mix-Piece in **36/36** settings; byte ratio **0.313** (−68.7%). At D = 2.56 s: 36/36, ratio 0.496.
- A+B at 2.56 s (1.40% of FR) ≈ Mix-Piece at 10.24 s (1.44%): same traffic, **4× fresher**. A+B@2.56 vs MP@10.24: ratio 0.969, wins 22/36.
- Fidelity never broken: max error 0.9375ε with A, ε without A. p95 update delay = D.
- Edge cost: **4.7 ns/sample** with A vs 3.7 ns deadband.

### 6.2 Traffic vs freshness (relative to unbatched FR)
| Scheme | D=0 | 0.64 s | 2.56 s | 10.24 s |
|---|---|---|---|---|
| FR (batched) | 1.0 | 0.32 | – | – |
| Deadband (+B) | 0.088 | – | – | – |
| Mix-Piece window | – | 0.075 | – | 0.0144 |
| A (+B) | 0.074 | **0.023** | **0.014** | – |

### 6.3 Per-dataset traffic (KB/h per device, middle ε, D = 0.64 s)
| Dataset | FR | DB | DB+B | MP W=32 | A+B | A+B vs MP |
|---|---|---|---|---|---|---|
| Cricket | 4746 | 533.6 | 227.6 | 336.5 | 113.7 | −66.2% |
| FaceFour | 4746 | 1260.6 | 476.5 | 434.2 | 201.5 | −53.6% |
| Lightning | 4746 | 326.8 | 139.6 | 320.5 | 71.9 | −77.6% |
| MoteStrain | 4746 | 789.3 | 331.2 | 365.6 | 161.7 | −55.8% |
| Wafer | 4746 | 241.6 | 137.3 | 331.5 | 85.1 | −74.3% |
| WindSpeed | 4746 | 1386.4 | 505.1 | 430.6 | 205.3 | −52.3% |
| WindDirection | 4746 | 2045.2 | 710.5 | 531.0 | 272.7 | −48.6% |
| Pressure | 4746 | 84.9 | 71.1 | 280.0 | 57.3 | −79.6% |
| BTCUSD | 4746 | 290.2 | 147.0 | 292.8 | 87.2 | −70.2% |
| ETHUSD | 4746 | 486.1 | 219.4 | 312.5 | 117.2 | −62.5% |
| SPX | 4746 | 51.7 | 44.6 | 275.2 | 37.4 | −86.4% |
| STOXX50E | 4746 | 272.0 | 153.8 | 286.7 | 93.4 | −67.4% |

### 6.4 Effect of the error budget (D = 0.64 s)
| ε level | DB fire rate | A+B / MP | A+B / DB | A+B / FR |
|---|---|---|---|---|
| Low (1% / 0.1%) | 20.7% | 0.428 | 0.182 | 0.038 |
| Middle (2.5% / 0.25%) | 8.6% | 0.316 | 0.267 | 0.023 |
| High (5% / 0.5%) | 3.9% | 0.228 | 0.380 | 0.015 |

A looser ε helps A+B more than Mix-Piece (MP has a fixed per-window cost). Batching helps most when reports are frequent.

### 6.5 Ablation (relative to deadband; D = 0.64 s where B is used)
| Scheme | Updates | Msgs | Payload | Wire | Max err/ε | ns/sample |
|---|---|---|---|---|---|---|
| DB | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 3.7 |
| DB + A | 1.065 | 1.065 | 0.291 | 0.837 (CI 0.825–0.851) | 0.938 | 4.7 |
| DB + B | 1.000 | 0.204 | 1.069 | 0.489 (CI 0.443–0.543) | 1.000 | 3.7 |
| DB + A + B | 1.065 | 0.209 | 0.355 | **0.264** (CI 0.220–0.319) | 0.938 | 4.7 |
| Dual prediction | 1.347 | 1.347 | 2.020 | 1.547 | 1.000 | 12.4 |

Synergy: 0.837 × 0.489 = 0.409 > 0.264. B removes the per-message overhead that hid A's payload saving (6.9 updates per message on average).

### 6.6 Sensitivity to q
| q | A alone (D=0) | A+B (D=0.64 s) | Max error |
|---|---|---|---|
| ε/8 | 0.837 | 0.264 | 0.938ε |
| ε/4 | 0.898 | 0.274 | 0.875ε |
| ε/2 | 1.061 | 0.300 | 0.750ε |

Also: batching from D=0 to 0.16 s cuts deadband traffic by about a third (0.674); 0.64 s halves it (0.489).

### 6.7 Visible cost of lag (real-time NRMSE, mean)
- D=0: A 0.69%, DB 0.74%, FR 0.
- 0.16 / 0.64 / 2.56 s: ~4.8% / 5.9% / 6.6% for all event schemes; batched FR 4.5% / 5.7% / 6.7%; MP 5.7% (0.64), 6.7% (2.56), 8.0% (10.24).
- Conclusion: real-time error is set by D, not by the encoding, so D is an explicit service parameter.
- Worked example (WindSpeed, first 60 s, ε = 0.509, q = 0.0636): FR 81,000 B; DB 20,952 B in 776 msgs; A+B 3,361 B in 82 msgs. Five-second illustration: 48 reports → 7 messages.

### 6.8 Live testbed (mean of 3 runs; counts identical across runs; 0 messages lost)
| Scheme | Broker msgs | Broker KB | p50 ms | p95 ms | p99 ms | Broker CPU s | Ingest CPU s |
|---|---|---|---|---|---|---|---|
| FR | 150,000 | 3956.3 | 3.2 | 7.0 | 11.2 | 2.20 | 7.45 |
| DB | 14,873 | 393.4 | 0.9 | 1.7 | 4.1 | 0.36 | 1.26 |
| A | 15,816 | 326.5 | 1.0 | 1.8 | 3.5 | 0.36 | 1.31 |
| DB+B | 2,466 | 168.3 | 380.7 | 640.8 | 641.1 | 0.14 | 0.55 |
| **A+B** | 2,528 | **84.8** | 380.7 | 640.9 | 641.2 | 0.15 | 0.58 |
| MP (W=32) | 4,650 | 275.0 | 316.5 | 603.6 | 625.4 | 0.13 | 0.47† |

† MP windows stored without decoding (lower bound).
- A+B = 2.1% of FR bytes, 21.6% of DB, 50.4% of DB+B, 30.9% of MP; 1.7% of FR messages; ingest CPU −92%.
- Freshness held: A+B p95/p99 640.9/641.2 ms, slowest update 658 ms (≈18 ms broker + DB).
- Twin rebuilt from DB: max error 0.94ε (A schemes), exactly ε (DB).
- **Emulator validation:** unbatched schemes match the broker exactly (messages and payload). Batched schemes: the emulator predicts ~3% more messages (live device adds a report arriving exactly at the deadline before flushing), so the emulator is conservative.

---

## 7. Manuscript

- Title: **"Freshness-Bounded Edge Telemetry for Cloud-Hosted IoT Digital Twins: Quantized Deadband Encoding with Deadline-Bounded Batching"**
- Authors: Muhammad Awwab Aamir, Rayyan Khan.
- Format: IEEEtran journal template, two-column, **9 pages**, compiles with pdfLaTeX, no errors or overfull boxes.
- Structure: Abstract (repo link as last sentence) · I Introduction (RQ + 4 contributions) · II Related Work (A DTs on edge/cloud, B freshness/AoI, C data reduction, D gap + Table I) · III Preliminary (system model + Fig. 1, fidelity/freshness/cost eqs 1–4, baselines) · IV Methodology (A reproduction + Table II, B problem formulation, C Component A + Alg. 1 + worked example Table III, D Component B + Alg. 2, E twin side, F dual-prediction variant) · V Simulation Results (A environment + Table IV datasets; B traffic vs freshness Fig. 2; C vs base article Table V + Fig. 3; D error budget Table VI; E ablation Table VII + Fig. 4; F why prediction failed; G q sensitivity Table VIII; H cost of lag + Fig. 5; I live testbed Table IX + Fig. 6) · VI Discussion (RQ answer, why simple beats sophisticated, cloud cost, parameter guidance, limitations, future work) · VII Conclusion · 36 references · author bios (no photos).
- Manuscript files: `main.tex` + figures `fig_bytes_vs_D.pdf, fig_vs_mixpiece.pdf, fig_ablation.pdf, fig_illustration.pdf, fig_live_latency.pdf` (all generated by the scripts in this repo).


---

## 8. Repository layout (github.com/awwab-03/digital-twin-adaptive-telemetry)

| Path | Contents |
|---|---|
| `README.md`, `LICENSE` (MIT) | overview, RQ, layout |
| `reproduction/` | October reproduction: `runner/Repro.java`, `shim/` (zstd pass-through), `analyze.py`, `figs.py`, `report.py`, `results.json`, figures; README with commands (Sim-Piece pinned to `f4e875c`) |
| `framework/` | `edge.py` (DB, Component A, Component B, dual prediction, twin view), `run_all.py` (720-config grid), `analyze.py` (geo means + bootstrap CIs), `figs.py`, `java/WinRun.java` (windowed Mix-Piece), `results/results_all.csv`, `results/summary_by_scheme.csv`, `figures/`, `requirements.txt` |
| `live/` | `common.py`, `device.py` (50 MQTT devices), `ingest.py` (decode + SQLite), `run_live.py`, `run_all_live.sh`, `analyze_live.py`, `fig_live.py`, `results/` (live_runs.csv, live_summary.csv, devices.json, latency figure) |
| `reports/` | October reproduction and gap report PDF |

### Reproduce (summary)
1. `git clone https://github.com/xkitsios/Sim-Piece && git -C Sim-Piece checkout f4e875c`; copy `src/test/resources/*.gz` to `data/`; compile with `javac` using `reproduction/shim` + `framework/java/WinRun.java`.
2. `java -cp build WinRun data mp <datasets> <eps list> 32,128,512` (sensor and high-precision grids).
3. `pip install -r framework/requirements.txt`; `python3 framework/run_all.py data mp results/results_all.csv`; then `analyze.py` and `figs.py` inside `results/`.
4. Live: `apt install mosquitto`; `pip install paho-mqtt psutil`; `live/run_all_live.sh` (~25 min); `analyze_live.py`; `fig_live.py`.

---

## 9. Limitations (as stated in the paper)
1. Main results from a trace-driven emulator. The live testbed is on one VM (loopback), so no WAN latency, jitter, TLS or managed cloud broker.
2. MQTT QoS 0 assumed lossless (true in all live runs). A lost delta desynchronises the twin until the next heartbeat (≤ 5 s), not measured.
3. All datasets replayed at 50 Hz; the financial series are not physical sensors.
4. Univariate streams only.
5. The Mix-Piece baseline uses our reproduced zstd step; its max error reached 1.0004ε (float rounding in the original code, within the authors' 1.1ε test tolerance).

---

## 10. Possible extensions

- Real cloud deployment (broker + database on a cloud VM, devices over the internet) to measure wide-area latency.
- Extra baselines: zstd on batched raw data; an online Swing/PLA filter.
- Lossy-link experiment (1–5% message drop) to measure twin recovery after a lost delta.
- Cell-by-cell reproduction table against the Mix-Piece paper's own tables.
- Multivariate streams (several channels per device sharing message overhead).

---

## 11. References used in the manuscript (36, all journal, all with DOI, each confirmed to exist by a web search on its DOI)

1. `b_tao` — F. Tao, H. Zhang, A. Liu, and A. Y. C. Nee, "Digital twin in industry: State-of-the-art," IEEE Trans. Ind. Informat., vol. 15, no. 4, pp. 2405–2415, Apr. 2019, doi: 10.1109/TII.2018.2873186.
2. `b_fuller` — A. Fuller, Z. Fan, C. Day, and C. Barlow, "Digital twin: Enabling technologies, challenges and open research," IEEE Access, vol. 8, pp. 108952–108971, 2020, doi: 10.1109/ACCESS.2020.2998358.
3. `b_jones` — D. Jones, C. Snider, A. Nassehi, J. Yon, and B. Hicks, "Characterising the digital twin: A systematic literature review," CIRP J. Manuf. Sci. Technol., vol. 29, pp. 36–52, 2020, doi: 10.1016/j.cirpj.2020.02.002.
4. `b_minerva` — R. Minerva, G. M. Lee, and N. Crespi, "Digital twin in the IoT context: A survey on technical features, scenarios, and architectural models," Proc. IEEE, vol. 108, no. 10, pp. 1785–1824, Oct. 2020, doi: 10.1109/JPROC.2020.2998530.
5. `b_rasheed` — A. Rasheed, O. San, and T. Kvamsdal, "Digital twin: Values, challenges and enablers from a modeling perspective," IEEE Access, vol. 8, pp. 21980–22012, 2020, doi: 10.1109/ACCESS.2020.2970143.
6. `b_qi` — Q. Qi, F. Tao, T. Hu, N. Anwer, A. Liu, Y. Wei, L. Wang, and A. Y. C. Nee, "Enabling technologies and tools for digital twin," J. Manuf. Syst., vol. 58, pp. 3–21, 2021, doi: 10.1016/j.jmsy.2019.10.001.
7. `b_lu` — Y. Lu, C. Liu, K. I-K. Wang, H. Huang, and X. Xu, "Digital twin-driven smart manufacturing: Connotation, reference model, applications and research issues," Robot. Comput.-Integr. Manuf., vol. 61, Art. no. 101837, 2020, doi: 10.1016/j.rcim.2019.101837.
8. `b_wu` — Y. Wu, K. Zhang, and Y. Zhang, "Digital twin networks: A survey," IEEE Internet Things J., vol. 8, no. 18, pp. 13789–13804, Sep. 2021, doi: 10.1109/JIOT.2021.3079510.
9. `b_khan` — L. U. Khan, Z. Han, W. Saad, E. Hossain, M. Guizani, and C. S. Hong, "Digital twin of wireless systems: Overview, taxonomy, challenges, and opportunities," IEEE Commun. Surveys Tuts., vol. 24, no. 4, pp. 2230–2254, 2022, doi: 10.1109/COMST.2022.3198273.
10. `b_mihai` — S. Mihai et al., "Digital twins: A survey on enabling technologies, challenges, trends and future prospects," IEEE Commun. Surveys Tuts., vol. 24, no. 4, pp. 2255–2291, 2022, doi: 10.1109/COMST.2022.3208773.
11. `b_gehr` — C. Gehrmann and M. Gunnarsson, "A digital twin based industrial automation and control system security architecture," IEEE Trans. Ind. Informat., vol. 16, no. 1, pp. 669–680, Jan. 2020, doi: 10.1109/TII.2019.2938885.
12. `b_dai` — Y. Dai, K. Zhang, S. Maharjan, and Y. Zhang, "Deep reinforcement learning for stochastic computation offloading in digital twin networks," IEEE Trans. Ind. Informat., vol. 17, no. 7, pp. 4968–4977, Jul. 2021, doi: 10.1109/TII.2020.3016320.
13. `b_luedge` — Y. Lu, S. Maharjan, and Y. Zhang, "Adaptive edge association for wireless digital twin networks in 6G," IEEE Internet Things J., vol. 8, no. 22, pp. 16219–16230, Nov. 2021, doi: 10.1109/JIOT.2021.3098508.
14. `b_shi` — W. Shi, J. Cao, Q. Zhang, Y. Li, and L. Xu, "Edge computing: Vision and challenges," IEEE Internet Things J., vol. 3, no. 5, pp. 637–646, Oct. 2016, doi: 10.1109/JIOT.2016.2579198.
15. `b_satya` — M. Satyanarayanan, "The emergence of edge computing," Computer, vol. 50, no. 1, pp. 30–39, Jan. 2017, doi: 10.1109/MC.2017.9.
16. `b_mao` — Y. Mao, C. You, J. Zhang, K. Huang, and K. B. Letaief, "A survey on mobile edge computing: The communication perspective," IEEE Commun. Surveys Tuts., vol. 19, no. 4, pp. 2322–2358, 2017, doi: 10.1109/COMST.2017.2745201.
17. `b_chiang` — M. Chiang and T. Zhang, "Fog and IoT: An overview of research opportunities," IEEE Internet Things J., vol. 3, no. 6, pp. 854–864, Dec. 2016, doi: 10.1109/JIOT.2016.2584538.
18. `b_alfuqaha` — A. Al-Fuqaha, M. Guizani, M. Mohammadi, M. Aledhari, and M. Ayyash, "Internet of things: A survey on enabling technologies, protocols, and applications," IEEE Commun. Surveys Tuts., vol. 17, no. 4, pp. 2347–2376, 2015, doi: 10.1109/COMST.2015.2444095.
19. `b_botta` — A. Botta, W. de Donato, V. Persico, and A. Pescapé, "Integration of cloud computing and internet of things: A survey," Future Gener. Comput. Syst., vol. 56, pp. 684–700, 2016, doi: 10.1016/j.future.2015.09.021.
20. `b_gubbi` — J. Gubbi, R. Buyya, S. Marusic, and M. Palaniswami, "Internet of things (IoT): A vision, architectural elements, and future directions," Future Gener. Comput. Syst., vol. 29, no. 7, pp. 1645–1660, 2013, doi: 10.1016/j.future.2013.01.010.
21. `b_dizd` — J. Dizdarević, F. Carpio, A. Jukan, and X. Masip-Bruin, "A survey of communication protocols for internet of things and related challenges of fog and cloud computing integration," ACM Comput. Surv., vol. 51, no. 6, Art. no. 116, 2019, doi: 10.1145/3292674.
22. `b_light` — R. A. Light, "Mosquitto: Server and client implementation of the MQTT protocol," J. Open Source Softw., vol. 2, no. 13, Art. no. 265, 2017, doi: 10.21105/joss.00265.
23. `b_yates` — R. D. Yates, Y. Sun, D. R. Brown, S. K. Kaul, E. Modiano, and S. Ulukus, "Age of information: An introduction and survey," IEEE J. Sel. Areas Commun., vol. 39, no. 5, pp. 1183–1210, May 2021, doi: 10.1109/JSAC.2021.3065072.
24. `b_sun` — Y. Sun, E. Uysal-Biyikoglu, R. D. Yates, C. E. Koksal, and N. B. Shroff, "Update or wait: How to keep your data fresh," IEEE Trans. Inf. Theory, vol. 63, no. 11, pp. 7492–7508, Nov. 2017, doi: 10.1109/TIT.2017.2735804.
25. `b_abd` — M. A. Abd-Elmagid, N. Pappas, and H. S. Dhillon, "On the role of age of information in the internet of things," IEEE Commun. Mag., vol. 57, no. 12, pp. 72–77, Dec. 2019, doi: 10.1109/MCOM.001.1900041.
26. `b_misk` — M. Miskowicz, "Send-on-delta concept: An event-based data reporting strategy," Sensors, vol. 6, no. 1, pp. 49–63, 2006, doi: 10.3390/s6010049.
27. `b_dias` — G. M. Dias, B. Bellalta, and S. Oechsner, "A survey about prediction-based data reduction in wireless sensor networks," ACM Comput. Surv., vol. 49, no. 3, Art. no. 58, 2016, doi: 10.1145/2996356.
28. `b_raza` — U. Raza, A. Camerra, A. L. Murphy, T. Palpanas, and G. P. Picco, "Practical data prediction for real-world wireless sensor networks," IEEE Trans. Knowl. Data Eng., vol. 27, no. 8, pp. 2231–2244, Aug. 2015, doi: 10.1109/TKDE.2015.2411594.
29. `b_hung` — N. Q. V. Hung, H. Jeung, and K. Aberer, "An evaluation of model-based approaches to sensor data compression," IEEE Trans. Knowl. Data Eng., vol. 25, no. 11, pp. 2434–2447, Nov. 2013, doi: 10.1109/TKDE.2012.237.
30. `b_elm` — H. Elmeleegy, A. K. Elmagarmid, E. Cecchet, W. G. Aref, and W. Zwaenepoel, "Online piece-wise linear approximation of numerical streams with precision guarantees," Proc. VLDB Endow., vol. 2, no. 1, pp. 145–156, 2009, doi: 10.14778/1687627.1687645.
31. `b_simpiece` — X. Kitsios, P. Liakos, K. Papakonstantinopoulou, and Y. Kotidis, "Sim-Piece: Highly accurate piecewise linear approximation through similar segment merging," Proc. VLDB Endow., vol. 16, no. 8, pp. 1910–1922, 2023, doi: 10.14778/3594512.3594521.
32. `b_mixpiece` — X. Kitsios, P. Liakos, K. Papakonstantinopoulou, and Y. Kotidis, "Flexible grouping of linear segments for highly accurate lossy compression of time series data," VLDB J., vol. 33, no. 5, pp. 1569–1589, 2024, doi: 10.1007/s00778-024-00862-z.
33. `b_gorilla` — T. Pelkonen, S. Franklin, J. Teller, P. Cavallaro, Q. Huang, J. Meza, and K. Veeraraghavan, "Gorilla: A fast, scalable, in-memory time series database," Proc. VLDB Endow., vol. 8, no. 12, pp. 1816–1827, 2015, doi: 10.14778/2824032.2824078.
34. `b_chimp` — P. Liakos, K. Papakonstantinopoulou, and Y. Kotidis, "Chimp: Efficient lossless floating point compression for time series databases," Proc. VLDB Endow., vol. 15, no. 11, pp. 3058–3070, 2022, doi: 10.14778/3551793.3551852.
35. `b_sprintz` — D. Blalock, S. Madden, and J. Guttag, "Sprintz: Time series compression for the internet of things," Proc. ACM Interact. Mob. Wearable Ubiquitous Technol., vol. 2, no. 3, Art. no. 93, 2018, doi: 10.1145/3264903.
36. `b_ucr` — H. A. Dau et al., "The UCR time series archive," IEEE/CAA J. Autom. Sinica, vol. 6, no. 6, pp. 1293–1305, Nov. 2019, doi: 10.1109/JAS.2019.1911747.
