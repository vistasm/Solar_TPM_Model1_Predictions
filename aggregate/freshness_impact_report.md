# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-17 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.6% HIGHER than DEGRADED (11.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.3× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.3× the overall rate (0.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 42.4% | 0.730 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   42 |   32.8 | 40.5% | 0.721 | 0.6 |       42 | 17.6% |  50.0% | 1.2× | 38.9% |   0.1429 |
| DEGRADED |  175 |   94.6 | 25.7% | 0.608 | 0.3 |      171 | 11.1% |  18.5% | 0.7× | 27.8% |   0.1579 |
|      ALL |  283 |   66.5 | 31.8% | 0.653 | 0.5 |      279 | 20.0% |  32.7% | 1.0× | 32.1% |   0.1971 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   42 |   32.8 | 0.0% | 0.014 | 0.0 |       42 |    - |   0.0% |    - | 0.0% |   0.0238 |
| DEGRADED |  175 |   94.6 | 0.0% | 0.011 | 0.0 |      171 |    - |   0.0% |    - | 0.0% |   0.0409 |
|      ALL |  283 |   66.5 | 0.7% | 0.017 | 0.0 |      279 | 50.0% |   5.9% | 8.2× | 0.4% |   0.0609 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   42 |   32.8 | 0.0% | 0.551 | 0.0 |       42 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  175 |   94.6 | 0.0% | 0.510 | 0.0 |      171 |    - |   0.0% |    - | 0.0% |   0.0058 |
|      ALL |  283 |   66.5 | 0.4% | 0.542 | 0.0 |      279 | 0.0% |   0.0% |    - | 0.4% |   0.0179 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 100.0% | 0.876 | 1.0 |        2 | 0.0% |      - |    - | 100.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.523 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   60.3 | 7.7% | 0.471 | 0.1 |       22 | 0.0% |   0.0% |    - | 10.5% |   0.1364 |
|      ALL |   31 |   54.3 | 12.9% | 0.502 | 0.2 |       27 | 0.0% |   0.0% |    - | 16.7% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 0.0% | 0.002 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.003 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   60.3 | 0.0% | 0.001 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   54.3 | 0.0% | 0.001 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 0.0% | 0.517 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.432 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   60.3 | 0.0% | 0.442 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   54.3 | 0.0% | 0.446 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available