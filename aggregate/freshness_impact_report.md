# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-07 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.1% HIGHER than DEGRADED (11.6%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.2× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.1× the overall rate (0.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 42.4% | 0.730 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   40 |   33.1 | 42.5% | 0.728 | 0.6 |       40 | 17.6% |  50.0% | 1.2× | 41.2% |   0.1500 |
| DEGRADED |  167 |   95.8 | 26.4% | 0.613 | 0.3 |      163 | 11.6% |  18.5% | 0.7× | 27.9% |   0.1656 |
|      ALL |  273 |   66.7 | 32.6% | 0.658 | 0.5 |      269 | 20.4% |  32.7% | 1.0× | 32.7% |   0.2045 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   40 |   33.1 | 0.0% | 0.014 | 0.0 |       40 |    - |   0.0% |    - | 0.0% |   0.0250 |
| DEGRADED |  167 |   95.8 | 0.0% | 0.012 | 0.0 |      163 |    - |   0.0% |    - | 0.0% |   0.0429 |
|      ALL |  273 |   66.7 | 0.7% | 0.018 | 0.0 |      269 | 50.0% |   5.9% | 7.9× | 0.4% |   0.0632 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   40 |   33.1 | 0.0% | 0.558 | 0.0 |       40 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  167 |   95.8 | 0.0% | 0.516 | 0.0 |      163 |    - |   0.0% |    - | 0.0% |   0.0061 |
|      ALL |  273 |   66.7 | 0.4% | 0.547 | 0.0 |      269 | 0.0% |   0.0% |    - | 0.4% |   0.0186 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.6 | 60.0% | 0.828 | 0.6 |        5 | 0.0% |   0.0% |    - | 75.0% |   0.2000 |
|       OK |    4 |   34.5 | 50.0% | 0.720 | 0.8 |        4 | 50.0% | 100.0% | 2.0× | 33.3% |   0.2500 |
| DEGRADED |   22 |   53.6 | 13.6% | 0.492 | 0.1 |       18 | 50.0% |  25.0% | 2.2× | 7.1% |   0.2222 |
|      ALL |   31 |   44.4 | 25.8% | 0.575 | 0.3 |       27 | 28.6% |  33.3% | 1.3× | 23.8% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.6 | 0.0% | 0.010 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   34.5 | 0.0% | 0.029 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   22 |   53.6 | 0.0% | 0.001 | 0.0 |       18 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.4 | 0.0% | 0.006 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.6 | 0.0% | 0.561 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   34.5 | 0.0% | 0.575 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   22 |   53.6 | 0.0% | 0.487 | 0.0 |       18 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.4 | 0.0% | 0.510 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available