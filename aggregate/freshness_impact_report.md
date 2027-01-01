# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2027-01-01 UTC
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
|    FRESH |   68 |   13.3 | 41.2% | 0.719 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   43 |   32.7 | 41.9% | 0.726 | 0.6 |       42 | 17.6% |  50.0% | 1.2× | 38.9% |   0.1429 |
| DEGRADED |  184 |  104.2 | 25.5% | 0.602 | 0.3 |      183 | 10.6% |  18.5% | 0.7× | 26.9% |   0.1475 |
|      ALL |  295 |   72.8 | 31.5% | 0.647 | 0.4 |      291 | 19.6% |  32.7% | 1.0× | 31.4% |   0.1890 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   68 |   13.3 | 2.9% | 0.035 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   43 |   32.7 | 0.0% | 0.013 | 0.0 |       42 |    - |   0.0% |    - | 0.0% |   0.0238 |
| DEGRADED |  184 |  104.2 | 0.0% | 0.011 | 0.0 |      183 |    - |   0.0% |    - | 0.0% |   0.0383 |
|      ALL |  295 |   72.8 | 0.7% | 0.017 | 0.0 |      291 | 50.0% |   5.9% | 8.6× | 0.4% |   0.0584 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   68 |   13.3 | 1.5% | 0.614 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   43 |   32.7 | 0.0% | 0.548 | 0.0 |       42 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  184 |  104.2 | 0.0% | 0.502 | 0.0 |      183 |    - |   0.0% |    - | 0.0% |   0.0055 |
|      ALL |  295 |   72.8 | 0.3% | 0.534 | 0.0 |      291 | 0.0% |   0.0% |    - | 0.4% |   0.0172 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |    7.8 | 0.0% | 0.373 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 33.3% | 0.703 | 0.3 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   23 |  146.7 | 17.4% | 0.517 | 0.2 |       22 | 0.0% |   0.0% |    - | 19.1% |   0.0455 |
|      ALL |   28 |  123.8 | 17.9% | 0.527 | 0.2 |       24 | 0.0% |   0.0% |    - | 17.4% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |    7.8 | 0.0% | 0.000 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 0.0% | 0.003 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   23 |  146.7 | 0.0% | 0.001 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  123.8 | 0.0% | 0.001 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    2 |    7.8 | 0.0% | 0.363 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 0.0% | 0.405 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   23 |  146.7 | 0.0% | 0.375 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  123.8 | 0.0% | 0.377 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available