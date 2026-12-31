# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-31 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (35.7%) is 24.8% HIGHER than DEGRADED (10.9%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (3.0%) is 4.4× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (1.5%) is 4.4× the overall rate (0.3%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   67 |   13.4 | 41.8% | 0.725 | 0.7 |       66 | 35.7% |  45.5% | 1.1× | 40.9% |   0.3333 |
|       OK |   43 |   32.7 | 41.9% | 0.726 | 0.6 |       42 | 17.6% |  50.0% | 1.2× | 38.9% |   0.1429 |
| DEGRADED |  184 |  104.2 | 25.5% | 0.602 | 0.3 |      182 | 10.9% |  18.5% | 0.7× | 26.5% |   0.1484 |
|      ALL |  294 |   73.0 | 31.6% | 0.648 | 0.4 |      290 | 19.8% |  32.7% | 1.0× | 31.1% |   0.1897 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   67 |   13.4 | 3.0% | 0.035 | 0.0 |       66 | 50.0% |  11.1% | 3.7× | 1.8% |   0.1364 |
|       OK |   43 |   32.7 | 0.0% | 0.013 | 0.0 |       42 |    - |   0.0% |    - | 0.0% |   0.0238 |
| DEGRADED |  184 |  104.2 | 0.0% | 0.011 | 0.0 |      182 |    - |   0.0% |    - | 0.0% |   0.0385 |
|      ALL |  294 |   73.0 | 0.7% | 0.017 | 0.0 |      290 | 50.0% |   5.9% | 8.5× | 0.4% |   0.0586 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   67 |   13.4 | 1.5% | 0.617 | 0.0 |       66 | 0.0% |   0.0% |    - | 1.6% |   0.0606 |
|       OK |   43 |   32.7 | 0.0% | 0.548 | 0.0 |       42 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  184 |  104.2 | 0.0% | 0.502 | 0.0 |      182 |    - |   0.0% |    - | 0.0% |   0.0055 |
|      ALL |  294 |   73.0 | 0.3% | 0.535 | 0.0 |      290 | 0.0% |   0.0% |    - | 0.4% |   0.0172 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    1 |    8.8 | 0.0% | 0.393 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 33.3% | 0.703 | 0.3 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |  144.0 | 16.7% | 0.512 | 0.2 |       22 | 0.0% |   0.0% |    - | 14.3% |   0.0455 |
|      ALL |   28 |  126.5 | 17.9% | 0.528 | 0.2 |       24 | 0.0% |   0.0% |    - | 13.0% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    1 |    8.8 | 0.0% | 0.000 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 0.0% | 0.003 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |  144.0 | 0.0% | 0.001 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  126.5 | 0.0% | 0.001 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    1 |    8.8 | 0.0% | 0.314 | 0.0 |        0 |    - |      - |    - |   - |        - |
|       OK |    3 |   26.1 | 0.0% | 0.405 | 0.0 |        2 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   24 |  144.0 | 0.0% | 0.375 | 0.0 |       22 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  126.5 | 0.0% | 0.376 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available