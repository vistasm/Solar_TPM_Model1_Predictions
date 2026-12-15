# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-15 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.3% HIGHER than DEGRADED (11.4%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.3× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.2× the overall rate (0.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 42.4% | 0.730 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   42 |   32.8 | 40.5% | 0.721 | 0.6 |       41 | 17.6% |  50.0% | 1.2× | 40.0% |   0.1463 |
| DEGRADED |  173 |   94.4 | 26.0% | 0.609 | 0.3 |      170 | 11.4% |  18.5% | 0.7× | 27.3% |   0.1588 |
|      ALL |  281 |   66.2 | 32.0% | 0.654 | 0.5 |      277 | 20.2% |  32.7% | 1.0× | 32.0% |   0.1986 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   42 |   32.8 | 0.0% | 0.014 | 0.0 |       41 |    - |   0.0% |    - | 0.0% |   0.0244 |
| DEGRADED |  173 |   94.4 | 0.0% | 0.011 | 0.0 |      170 |    - |   0.0% |    - | 0.0% |   0.0412 |
|      ALL |  281 |   66.2 | 0.7% | 0.017 | 0.0 |      277 | 50.0% |   5.9% | 8.2× | 0.4% |   0.0614 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   42 |   32.8 | 0.0% | 0.551 | 0.0 |       41 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  173 |   94.4 | 0.0% | 0.512 | 0.0 |      170 |    - |   0.0% |    - | 0.0% |   0.0059 |
|      ALL |  281 |   66.2 | 0.4% | 0.543 | 0.0 |      277 | 0.0% |   0.0% |    - | 0.4% |   0.0181 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 100.0% | 0.876 | 1.0 |        2 | 0.0% |      - |    - | 100.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.523 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   53.1 | 11.5% | 0.484 | 0.1 |       23 | 0.0% |   0.0% |    - | 10.0% |   0.1304 |
|      ALL |   31 |   48.3 | 16.1% | 0.513 | 0.2 |       27 | 0.0% |   0.0% |    - | 16.7% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 0.0% | 0.002 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.003 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   53.1 | 0.0% | 0.001 | 0.0 |       23 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   48.3 | 0.0% | 0.001 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 0.0% | 0.517 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.432 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   53.1 | 0.0% | 0.464 | 0.0 |       23 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   48.3 | 0.0% | 0.464 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available