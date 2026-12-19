# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-19 UTC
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
| DEGRADED |  177 |   95.3 | 25.4% | 0.606 | 0.3 |      173 | 11.1% |  18.5% | 0.7× | 27.4% |   0.1561 |
|      ALL |  285 |   67.2 | 31.6% | 0.651 | 0.4 |      281 | 20.0% |  32.7% | 1.0× | 31.9% |   0.1957 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 3.0% | 0.036 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   42 |   32.8 | 0.0% | 0.014 | 0.0 |       42 |    - |   0.0% |    - | 0.0% |   0.0238 |
| DEGRADED |  177 |   95.3 | 0.0% | 0.011 | 0.0 |      173 |    - |   0.0% |    - | 0.0% |   0.0405 |
|      ALL |  285 |   67.2 | 0.7% | 0.017 | 0.0 |      281 | 50.0% |   5.9% | 8.3× | 0.4% |   0.0605 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   66 |   13.4 | 1.5% | 0.621 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   42 |   32.8 | 0.0% | 0.551 | 0.0 |       42 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  177 |   95.3 | 0.0% | 0.507 | 0.0 |      173 |    - |   0.0% |    - | 0.0% |   0.0058 |
|      ALL |  285 |   67.2 | 0.4% | 0.540 | 0.0 |      281 | 0.0% |   0.0% |    - | 0.4% |   0.0178 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 100.0% | 0.876 | 1.0 |        2 | 0.0% |      - |    - | 100.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.523 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   71.8 | 7.7% | 0.456 | 0.1 |       22 | 0.0% |   0.0% |    - | 10.0% |   0.0909 |
|      ALL |   31 |   64.0 | 12.9% | 0.489 | 0.2 |       27 | 0.0% |   0.0% |    - | 16.0% |   0.0741 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 0.0% | 0.002 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.003 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   71.8 | 0.0% | 0.001 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   64.0 | 0.0% | 0.001 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |   13.4 | 0.0% | 0.517 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    3 |   29.6 | 0.0% | 0.432 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   26 |   71.8 | 0.0% | 0.425 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   64.0 | 0.0% | 0.432 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available