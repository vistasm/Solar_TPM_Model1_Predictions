# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2027-01-02 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 25.1% HIGHER than DEGRADED (10.6%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (2.9%) is 4.3× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.3× the overall rate (0.3%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   69 |   13.2 | 42.0% | 0.721 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   43 |   32.7 | 41.9% | 0.726 | 0.6 |       42 | 17.6% |  50.0% | 1.2× | 38.9% |   0.1429 |
| DEGRADED |  184 |  104.2 | 25.5% | 0.602 | 0.3 |      184 | 10.6% |  18.5% | 0.7× | 26.8% |   0.1467 |
|      ALL |  296 |   72.6 | 31.8% | 0.648 | 0.4 |      292 | 19.6% |  32.7% | 1.0× | 31.2% |   0.1884 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   69 |   13.2 | 2.9% | 0.034 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   43 |   32.7 | 0.0% | 0.013 | 0.0 |       42 |    - |   0.0% |    - | 0.0% |   0.0238 |
| DEGRADED |  184 |  104.2 | 0.0% | 0.011 | 0.0 |      184 |    - |   0.0% |    - | 0.0% |   0.0380 |
|      ALL |  296 |   72.6 | 0.7% | 0.017 | 0.0 |      292 | 50.0% |   5.9% | 8.6× | 0.4% |   0.0582 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   69 |   13.2 | 1.5% | 0.611 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   43 |   32.7 | 0.0% | 0.548 | 0.0 |       42 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  184 |  104.2 | 0.0% | 0.502 | 0.0 |      184 |    - |   0.0% |    - | 0.0% |   0.0054 |
|      ALL |  296 |   72.6 | 0.3% | 0.534 | 0.0 |      292 | 0.0% |   0.0% |    - | 0.4% |   0.0171 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    3 |    7.3 | 33.3% | 0.538 | 0.3 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 33.3% | 0.703 | 0.3 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   22 |  148.5 | 18.2% | 0.525 | 0.2 |       22 | 0.0% |      - |    - | 18.2% |   0.0000 |
|      ALL |   28 |  120.2 | 21.4% | 0.546 | 0.2 |       24 | 0.0% |      - |    - | 16.7% |   0.0000 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    3 |    7.3 | 0.0% | 0.001 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 0.0% | 0.003 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   22 |  148.5 | 0.0% | 0.001 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  120.2 | 0.0% | 0.001 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    3 |    7.3 | 0.0% | 0.381 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 0.0% | 0.405 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   22 |  148.5 | 0.0% | 0.374 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  120.2 | 0.0% | 0.378 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available