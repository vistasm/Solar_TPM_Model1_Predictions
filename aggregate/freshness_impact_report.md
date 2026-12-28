# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-28 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.6% HIGHER than DEGRADED (11.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.4× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.5× the overall rate (0.3%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 42.4% | 0.730 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   42 |   32.8 | 40.5% | 0.721 | 0.6 |       42 | 17.6% |  50.0% | 1.2× | 38.9% |   0.1429 |
| DEGRADED |  183 |  102.5 | 25.7% | 0.603 | 0.3 |      179 | 11.1% |  18.5% | 0.7× | 26.3% |   0.1508 |
|      ALL |  291 |   72.2 | 31.6% | 0.649 | 0.4 |      287 | 20.0% |  32.7% | 1.0× | 31.0% |   0.1916 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   42 |   32.8 | 0.0% | 0.014 | 0.0 |       42 |    - |   0.0% |    - | 0.0% |   0.0238 |
| DEGRADED |  183 |  102.5 | 0.0% | 0.011 | 0.0 |      179 |    - |   0.0% |    - | 0.0% |   0.0391 |
|      ALL |  291 |   72.2 | 0.7% | 0.017 | 0.0 |      287 | 50.0% |   5.9% | 8.4× | 0.4% |   0.0592 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   42 |   32.8 | 0.0% | 0.551 | 0.0 |       42 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  183 |  102.5 | 0.0% | 0.502 | 0.0 |      179 |    - |   0.0% |    - | 0.0% |   0.0056 |
|      ALL |  291 |   72.2 | 0.3% | 0.536 | 0.0 |      287 | 0.0% |   0.0% |    - | 0.4% |   0.0174 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    1 |   11.0 | 100.0% | 0.845 | 1.0 |        1 | 0.0% |      - |    - | 100.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.523 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |  129.2 | 16.7% | 0.509 | 0.2 |       20 | 0.0% |   0.0% |    - | 10.5% |   0.0500 |
|      ALL |   28 |  114.3 | 17.9% | 0.522 | 0.2 |       24 | 0.0% |   0.0% |    - | 13.0% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    1 |   11.0 | 0.0% | 0.000 | 0.0 |        1 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.003 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |  129.2 | 0.0% | 0.001 | 0.0 |       20 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  114.3 | 0.0% | 0.001 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    1 |   11.0 | 0.0% | 0.510 | 0.0 |        1 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.432 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |  129.2 | 0.0% | 0.380 | 0.0 |       20 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  114.3 | 0.0% | 0.390 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available