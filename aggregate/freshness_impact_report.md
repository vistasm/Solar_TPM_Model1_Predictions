# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-11 UTC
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
|       OK |   41 |   32.9 | 41.5% | 0.722 | 0.6 |       40 | 17.6% |  50.0% | 1.2× | 41.2% |   0.1500 |
| DEGRADED |  170 |   95.2 | 25.9% | 0.609 | 0.3 |      167 | 11.4% |  18.5% | 0.7× | 27.9% |   0.1617 |
|      ALL |  277 |   66.5 | 32.1% | 0.655 | 0.5 |      273 | 20.2% |  32.7% | 1.0× | 32.6% |   0.2015 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   41 |   32.9 | 0.0% | 0.014 | 0.0 |       40 |    - |   0.0% |    - | 0.0% |   0.0250 |
| DEGRADED |  170 |   95.2 | 0.0% | 0.011 | 0.0 |      167 |    - |   0.0% |    - | 0.0% |   0.0419 |
|      ALL |  277 |   66.5 | 0.7% | 0.018 | 0.0 |      273 | 50.0% |   5.9% | 8.0× | 0.4% |   0.0623 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   41 |   32.9 | 0.0% | 0.553 | 0.0 |       40 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  170 |   95.2 | 0.0% | 0.513 | 0.0 |      167 |    - |   0.0% |    - | 0.0% |   0.0060 |
|      ALL |  277 |   66.5 | 0.4% | 0.545 | 0.0 |      273 | 0.0% |   0.0% |    - | 0.4% |   0.0183 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    3 |   11.8 | 66.7% | 0.828 | 0.7 |        3 | 0.0% |      - |    - | 66.7% |   0.0000 |
|       OK |    3 |   30.7 | 0.0% | 0.521 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   25 |   54.4 | 12.0% | 0.485 | 0.1 |       22 | 33.3% |  25.0% | 1.8× | 11.1% |   0.1818 |
|      ALL |   31 |   48.0 | 16.1% | 0.522 | 0.2 |       27 | 20.0% |  25.0% | 1.4× | 17.4% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    3 |   11.8 | 0.0% | 0.002 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   30.7 | 0.0% | 0.003 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   25 |   54.4 | 0.0% | 0.001 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   48.0 | 0.0% | 0.001 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    3 |   11.8 | 0.0% | 0.537 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   30.7 | 0.0% | 0.468 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   25 |   54.4 | 0.0% | 0.473 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   48.0 | 0.0% | 0.478 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available