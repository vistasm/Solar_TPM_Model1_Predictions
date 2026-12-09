# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-09 UTC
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
| DEGRADED |  169 |   95.3 | 26.0% | 0.611 | 0.3 |      165 | 11.4% |  18.5% | 0.7× | 28.3% |   0.1636 |
|      ALL |  275 |   66.6 | 32.4% | 0.656 | 0.5 |      271 | 20.2% |  32.7% | 1.0× | 32.9% |   0.2030 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   40 |   33.1 | 0.0% | 0.014 | 0.0 |       40 |    - |   0.0% |    - | 0.0% |   0.0250 |
| DEGRADED |  169 |   95.3 | 0.0% | 0.011 | 0.0 |      165 |    - |   0.0% |    - | 0.0% |   0.0424 |
|      ALL |  275 |   66.6 | 0.7% | 0.018 | 0.0 |      271 | 50.0% |   5.9% | 8.0× | 0.4% |   0.0627 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   40 |   33.1 | 0.0% | 0.558 | 0.0 |       40 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  169 |   95.3 | 0.0% | 0.514 | 0.0 |      165 |    - |   0.0% |    - | 0.0% |   0.0061 |
|      ALL |  275 |   66.6 | 0.4% | 0.546 | 0.0 |      271 | 0.0% |   0.0% |    - | 0.4% |   0.0185 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    4 |   11.7 | 75.0% | 0.847 | 0.8 |        4 | 0.0% |      - |    - | 75.0% |   0.0000 |
|       OK |    3 |   34.3 | 33.3% | 0.678 | 0.7 |        3 | 0.0% |      - |    - | 33.3% |   0.0000 |
| DEGRADED |   24 |   53.2 | 12.5% | 0.489 | 0.1 |       20 | 33.3% |  25.0% | 1.7× | 12.5% |   0.2000 |
|      ALL |   31 |   46.0 | 22.6% | 0.554 | 0.3 |       27 | 14.3% |  25.0% | 1.0× | 26.1% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    4 |   11.7 | 0.0% | 0.007 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   34.3 | 0.0% | 0.014 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |   53.2 | 0.0% | 0.001 | 0.0 |       20 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   46.0 | 0.0% | 0.003 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    4 |   11.7 | 0.0% | 0.556 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   34.3 | 0.0% | 0.571 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |   53.2 | 0.0% | 0.479 | 0.0 |       20 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   46.0 | 0.0% | 0.497 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available