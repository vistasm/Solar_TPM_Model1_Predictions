# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-08 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.3% HIGHER than DEGRADED (11.4%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.2× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.2× the overall rate (0.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 42.4% | 0.730 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   40 |   33.1 | 42.5% | 0.728 | 0.6 |       40 | 17.6% |  50.0% | 1.2× | 41.2% |   0.1500 |
| DEGRADED |  168 |   95.5 | 26.2% | 0.612 | 0.3 |      164 | 11.4% |  18.5% | 0.7× | 28.5% |   0.1646 |
|      ALL |  274 |   66.6 | 32.5% | 0.657 | 0.5 |      270 | 20.2% |  32.7% | 1.0× | 33.0% |   0.2037 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   40 |   33.1 | 0.0% | 0.014 | 0.0 |       40 |    - |   0.0% |    - | 0.0% |   0.0250 |
| DEGRADED |  168 |   95.5 | 0.0% | 0.011 | 0.0 |      164 |    - |   0.0% |    - | 0.0% |   0.0427 |
|      ALL |  274 |   66.6 | 0.7% | 0.018 | 0.0 |      270 | 50.0% |   5.9% | 7.9× | 0.4% |   0.0630 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   40 |   33.1 | 0.0% | 0.558 | 0.0 |       40 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  168 |   95.5 | 0.0% | 0.515 | 0.0 |      164 |    - |   0.0% |    - | 0.0% |   0.0061 |
|      ALL |  274 |   66.6 | 0.4% | 0.547 | 0.0 |      270 | 0.0% |   0.0% |    - | 0.4% |   0.0185 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.6 | 60.0% | 0.828 | 0.6 |        5 | 0.0% |   0.0% |    - | 75.0% |   0.2000 |
|       OK |    3 |   34.3 | 33.3% | 0.678 | 0.7 |        3 | 0.0% |      - |    - | 33.3% |   0.0000 |
| DEGRADED |   23 |   52.9 | 13.0% | 0.489 | 0.1 |       19 | 33.3% |  25.0% | 1.6× | 13.3% |   0.2105 |
|      ALL |   31 |   44.4 | 22.6% | 0.562 | 0.3 |       27 | 14.3% |  20.0% | 0.8× | 27.3% |   0.1852 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.6 | 0.0% | 0.010 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   34.3 | 0.0% | 0.014 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   23 |   52.9 | 0.0% | 0.001 | 0.0 |       19 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.4 | 0.0% | 0.004 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   11.6 | 0.0% | 0.561 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   34.3 | 0.0% | 0.571 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   23 |   52.9 | 0.0% | 0.484 | 0.0 |       19 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   44.4 | 0.0% | 0.504 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available