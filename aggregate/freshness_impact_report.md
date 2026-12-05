# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-05 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.1% HIGHER than DEGRADED (11.6%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.1× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.1× the overall rate (0.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 42.4% | 0.730 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   40 |   33.1 | 42.5% | 0.728 | 0.6 |       40 | 17.6% |  50.0% | 1.2× | 41.2% |   0.1500 |
| DEGRADED |  165 |   96.9 | 26.7% | 0.615 | 0.3 |      161 | 11.6% |  19.2% | 0.7× | 28.1% |   0.1615 |
|      ALL |  271 |   67.2 | 32.8% | 0.659 | 0.5 |      267 | 20.4% |  33.3% | 1.0× | 32.9% |   0.2022 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   40 |   33.1 | 0.0% | 0.014 | 0.0 |       40 |    - |   0.0% |    - | 0.0% |   0.0250 |
| DEGRADED |  165 |   96.9 | 0.0% | 0.012 | 0.0 |      161 |    - |   0.0% |    - | 0.0% |   0.0435 |
|      ALL |  271 |   67.2 | 0.7% | 0.018 | 0.0 |      267 | 50.0% |   5.9% | 7.8× | 0.4% |   0.0637 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   40 |   33.1 | 0.0% | 0.558 | 0.0 |       40 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  165 |   96.9 | 0.0% | 0.517 | 0.0 |      161 |    - |   0.0% |    - | 0.0% |   0.0062 |
|      ALL |  271 |   67.2 | 0.4% | 0.548 | 0.0 |      267 | 0.0% |   0.0% |    - | 0.4% |   0.0187 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.5 | 66.7% | 0.837 | 0.7 |        6 | 0.0% |   0.0% |    - | 80.0% |   0.1667 |
|       OK |    4 |   34.5 | 50.0% | 0.720 | 0.8 |        4 | 50.0% | 100.0% | 2.0× | 33.3% |   0.2500 |
| DEGRADED |   21 |   66.1 | 14.3% | 0.505 | 0.1 |       17 | 50.0% |  25.0% | 2.1× | 7.7% |   0.2353 |
|      ALL |   31 |   51.4 | 29.0% | 0.597 | 0.3 |       27 | 25.0% |  33.3% | 1.1× | 28.6% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.5 | 0.0% | 0.008 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   34.5 | 0.0% | 0.029 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   21 |   66.1 | 0.0% | 0.001 | 0.0 |       17 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   51.4 | 0.0% | 0.006 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.5 | 0.0% | 0.572 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   34.5 | 0.0% | 0.575 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   21 |   66.1 | 0.0% | 0.496 | 0.0 |       17 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   51.4 | 0.0% | 0.521 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available