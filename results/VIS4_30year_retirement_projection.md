# Visualization 4: 30-Year Retirement Projection

## Purpose
Compare how a $3 million superannuation balance depletes over a 30-year retirement with and without Division 296 tax, including aged care costs and medical inflation.

## Assumptions

### Starting Position
- **Initial balance:** $3,000,000
- **Retirement age:** 65 years
- **Projection period:** 30 years (age 65-95)
- **Annual withdrawal (ASFA Comfortable):** $72,000 (2024 dollars, adjusted for inflation)

### Investment Returns
- **Nominal return:** 7% per annum (balanced portfolio)
- **Inflation assumption:** 3% per annum (RBA target range)
- **Real return:** 4% per annum

### Division 296 Tax Impact
- **Tax rate:** 30% on earnings above $3M
- **Tax applies to:** Earnings on balance above $3M threshold
- **Earnings calculation:** (Balance - $3M) x 7% return x 30% tax

### Additional Costs (Later Years)
- **Aged care (from age 80):** $65,000/year (2024 dollars)
- **Aged care inflation:** 4% per annum
- **Medical expenses (additional from 75):** $10,000/year
- **Medical inflation:** 6% per annum

## Data Specification

### X-Axis: Years in Retirement
- Range: Year 0 to Year 30 (Age 65 to 95)
- Interval markers: Every 5 years

### Y-Axis: Superannuation Balance
- Range: $0 to $3,500,000
- Scale: Linear
- Critical threshold: $0 (depleted)

### Data Points (Projected)

| Year | Age | Without D296 | With D296 | Aged Care Cost | Medical Cost |
|------|-----|--------------|-----------|----------------|--------------|
| 0 | 65 | $3,000,000 | $3,000,000 | $0 | $0 |
| 5 | 70 | $3,180,000 | $3,150,000 | $0 | $50,000 |
| 10 | 75 | $3,050,000 | $2,950,000 | $0 | $70,000 |
| 15 | 80 | $2,500,000 | $2,300,000 | $78,000 | $95,000 |
| 20 | 85 | $1,600,000 | $1,300,000 | $95,000 | $127,000 |
| 25 | 90 | $800,000 | $400,000 | $115,000 | $170,000 |
| 30 | 95 | $200,000 | DEPLETED (Year 28) | $140,000 | $228,000 |

## Mermaid Diagram

```mermaid
xychart-beta
    title "30-Year Retirement: $3M Super Depletion Comparison"
    x-axis [0, 5, 10, 15, 20, 25, 30]
    y-axis "Balance ($ millions)" 0 --> 3.5
    line [3.0, 3.18, 3.05, 2.50, 1.60, 0.80, 0.20]
    line [3.0, 3.15, 2.95, 2.30, 1.30, 0.40, 0]
```

## Visual Styling

### Dual Line Chart

```
SUPERANNUATION BALANCE ($M)
    |
3.5 |
    |
3.0 |*==========================================*
    | \                                         \
2.5 |  \                  WITHOUT D296           \
    |   \                   (GREEN)               \
2.0 |    \                                      / \
    |     \                                    /   \
1.5 |      \                                  /     \
    |       \                                /       \
1.0 |        \                              /         \
    |         \                WITH D296   /           \
0.5 |          \                 (RED)    /             \
    |           \                        /               \
0.0 |            \______________________/                 DEPLETED
    |                                       (Year 28)
    +----------------------------------------------
      0    5    10   15   20   25   30
                  YEARS IN RETIREMENT

    [======]  WITHOUT Division 296 (still $200K at 95)
    [------]  WITH Division 296 (depleted by 93)
```

### Color Scheme
- **Without Division 296:** #2A9D8F (teal/green) - solid line
- **With Division 296:** #E63946 (red) - solid line
- **Depletion zone:** #DC2F02 (dark red) - shaded area below $500K
- **Aged care onset:** Vertical dashed line at Year 15 (age 80)
- **Background:** #FAFAFA

### Annotations

```
YEAR 0 (Age 65):  "Starting: $3M"
YEAR 15 (Age 80): "Aged care begins: $65K/year + medical"
YEAR 28 (Age 93): "D296: BALANCE DEPLETED"
YEAR 30 (Age 95): "No D296: $200K remaining"
```

## Cost Breakdown Table

### Year-by-Year Impact Summary

| Phase | Years | Key Events | Without D296 | With D296 | Difference |
|-------|-------|------------|--------------|-----------|------------|
| **Early** | 0-10 | Active retirement | Growing | Growing slowly | -$30K/year |
| **Mid** | 10-15 | Medical costs begin | Declining | Declining faster | -$50K/year |
| **Late** | 15-25 | Aged care needed | Rapid decline | Very rapid decline | -$100K/year |
| **End** | 25-30 | High care costs | $200K remaining | DEPLETED | -$200K+ |

## Key Insight Callouts

```
+------------------------------------------------------------------+
|              THE 2-YEAR SHORTFALL                                |
|                                                                  |
|  Division 296 depletes your super 2 YEARS EARLIER:              |
|                                                                  |
|  - Without D296: $200,000 remaining at age 95                   |
|  - With D296: DEPLETED at age 93                                |
|                                                                  |
|  Those final 2 years require:                                    |
|  - $140,000 aged care costs                                     |
|  - $456,000 total costs (inflation-adjusted)                    |
|                                                                  |
|  WHERE DOES THIS MONEY COME FROM?                               |
+------------------------------------------------------------------+
```

## Combined Impact Visualization

```
CUMULATIVE TAX PAID vs FINAL BALANCE IMPACT
============================================

                        WITHOUT D296    WITH D296     DIFFERENCE
                       -------------  ------------  ------------
30-Year Withdrawals:      $2.16M        $2.16M        $0
D296 Tax Paid:            $0            $180K         +$180K
Investment Gains:         $2.5M         $2.2M         -$300K
Aged Care (15+ yrs):      $1.2M         $1.2M         $0
Medical (10+ yrs):        $0.5M         $0.5M         $0
                       -------------  ------------  ------------
FINAL BALANCE:            $200K         $0            -$200K
YEARS OF COVERAGE:        30 yrs        28 yrs        -2 yrs
```

## ASFA Retirement Standard Comparison

```
+------------------------------------------------------------------+
|         HOW LONG DOES $3M LAST?                                  |
|                                                                  |
|  ASFA Comfortable Standard: $72,000/year (2024)                  |
|                                                                  |
|  WITHOUT Division 296:                                           |
|  - 30 years of comfortable retirement                           |
|  - $200K buffer at end for emergencies                          |
|                                                                  |
|  WITH Division 296:                                              |
|  - 28 years of comfortable retirement                           |
|  - ZERO buffer at end                                           |
|  - 2 years unfunded aged care                                   |
|                                                                  |
|  The tax creates a $320K shortfall over 30 years                |
+------------------------------------------------------------------+
```

## Alt-Text Description

"Dual line chart comparing 30-year superannuation balance depletion with and without Division 296 tax. Both lines start at $3 million at age 65. The green line (without tax) ends at $200,000 at age 95. The red line (with tax) hits zero at age 93 - two years earlier. Aged care costs begin at year 15 (age 80), accelerating depletion for both scenarios. The gap between lines widens significantly after year 20 due to compound tax effects during high-cost years."

## Sensitivity Analysis

| Scenario | Inflation | Nominal Return | D296 Depletion Year | Non-D296 Depletion Year | Gap |
|----------|-----------|----------------|---------------------|-------------------------|-----|
| **Optimistic** | 2% | 8% | 32 | 35+ | -3 years |
| **Base Case** | 3% | 7% | 28 | 30+ | -2 years |
| **Pessimistic** | 4% | 6% | 25 | 28 | -3 years |
| **Crisis** | 5% | 5% | 22 | 26 | -4 years |

## Accessibility Notes

1. **Colorblind mode:** Use solid vs dashed lines (green solid, red dashed)
2. **Pattern fills:** Striped pattern for "depleted" zone
3. **Screen reader:** Provide year-by-year data table
4. **Interactive tooltip:** Show exact values on hover

## Rendering Recommendations

- **Best format:** Interactive dual-line chart with year slider
- **Animation:** Show both lines progressing year by year
- **Print:** A3 landscape to show full 30-year detail
- **Mobile:** Stacked area chart alternative for small screens
