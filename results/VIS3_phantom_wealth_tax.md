# Visualization 3: Phantom Wealth Tax Rate Chart

## Purpose
Demonstrate how inflation can push the effective real tax rate on Division 296 earnings above 100% of actual (real) gains, creating a "phantom wealth" tax that erodes capital even when there's no real increase in purchasing power.

## The Phantom Wealth Problem

**The Formula:**
```
Effective Real Tax Rate = Nominal Tax Rate / (Nominal Return - Inflation)

Example with 30% Division 296 tax:
- If nominal return = 8% and inflation = 2%:
  Real return = 6%
  Tax on nominal gain = 30% of 8% = 2.4%
  Effective real tax rate = 2.4% / 6% = 40%

- If nominal return = 7% and inflation = 5%:
  Real return = 2%
  Tax on nominal gain = 30% of 7% = 2.1%
  Effective real tax rate = 2.1% / 2% = 105%
```

## Data Specification

### X-Axis: Inflation Rate
- Range: 0% to 8%
- Interval: 2% increments
- Labels: "2% (Low)", "4% (Moderate)", "6% (High)", "8% (Crisis)"

### Y-Axis: Effective Real Tax Rate
- Range: 0% to 200%
- Critical threshold: 100% line (dashed red)
- Labels: "30%", "50%", "75%", "100% (All Real Gains)", "150%", "200%"

### Data Points (Assuming 7% Nominal Return)

| Inflation | Real Return | Nominal Tax (30% of 7%) | Effective Real Tax Rate |
|-----------|-------------|-------------------------|------------------------|
| 0% | 7.0% | 2.1% | 30.0% |
| 2% | 5.0% | 2.1% | 42.0% |
| 4% | 3.0% | 2.1% | 70.0% |
| 5% | 2.0% | 2.1% | 105.0% |
| 6% | 1.0% | 2.1% | 210.0% |
| 7% | 0.0% | 2.1% | INFINITE |
| 8% | -1.0% | 2.1% | TAX ON LOSS |

## Mermaid Diagram

```mermaid
xychart-beta
    title "Phantom Wealth: Effective Real Tax Rate vs Inflation"
    x-axis ["0%", "2%", "4%", "5%", "6%"] "Inflation Rate"
    y-axis "Effective Real Tax Rate on Gains" 0 --> 250
    line [30, 42, 70, 105, 210]
```

## Visual Styling

### Color Scheme
- **Effective tax line:** #E63946 (red) - curves upward exponentially
- **100% threshold line:** #DC2F02 (dark red) - dashed horizontal
- **Danger zone (above 100%):** Red gradient fill (#E63946 at 30% opacity)
- **Safe zone (below 100%):** Green tint (#2A9D8F at 10% opacity)
- **Nominal 30% reference:** #457B9D (blue) - horizontal dotted line
- **Background:** #FAFAFA

### Critical Zone Markers

```
           EFFECTIVE REAL TAX RATE
                    |
  250% |                                    * (6% inflation)
       |                                  /
  200% |                                /
       |                              /
  150% |                            /
       |                          /
  100% |--- --- --- --- --- ---*--- --- ---  [ALL REAL GAINS TAXED]
       |                    /   (5% inflation = 105%)
   75% |                  /
       |                * (4% inflation)
   50% |              /
       |            /
   30% |----------*---------------------------------  [NOMINAL 30%]
       |        / (2% inflation)
    0% +-------+-------+-------+-------+-------+
         0%     2%     4%     5%     6%     8%
                    INFLATION RATE

  [/////]  DANGER ZONE: Tax exceeds 100% of real gains
  [:::::]  SAFE ZONE: Tax below 100% of real gains
```

## Key Insight Callouts

```
+------------------------------------------------------------------+
|              THE PHANTOM WEALTH PROBLEM                          |
|                                                                  |
|  At 5% inflation with 7% nominal returns:                        |
|                                                                  |
|  - Your real gain: 2%                                           |
|  - Tax on nominal gain: 30% of 7% = 2.1%                        |
|  - Effective real tax rate: 105%                                |
|                                                                  |
|  YOU PAY MORE IN TAX THAN YOUR ACTUAL WEALTH INCREASE           |
|                                                                  |
|  Result: Your purchasing power DECREASES even with positive     |
|  nominal returns. This is taxation of phantom wealth.           |
+------------------------------------------------------------------+
```

## Scenario Table

| Scenario | Inflation | Nominal Return | Real Return | Tax Paid | Net Real Return | Outcome |
|----------|-----------|----------------|-------------|----------|-----------------|---------|
| **Low Inflation** | 2% | 7% | 5% | 2.1% | 2.9% | Still gaining |
| **Moderate** | 4% | 7% | 3% | 2.1% | 0.9% | Minimal gain |
| **High** | 5% | 7% | 2% | 2.1% | -0.1% | **LOSING** |
| **Crisis** | 6% | 7% | 1% | 2.1% | -1.1% | **LOSING** |
| **Stagflation** | 8% | 7% | -1% | 2.1% | -3.1% | **DOUBLE LOSS** |

## Alt-Text Description

"Line chart showing how inflation dramatically increases the effective real tax rate of Division 296. The red curve starts at 30% with zero inflation but rises exponentially, crossing the 100% threshold at 5% inflation. In the danger zone (shaded red), taxpayers pay more than 100% of their real gains - effectively losing purchasing power despite positive nominal returns. The nominal 30% tax rate (blue dotted line) understates the true burden during inflationary periods."

## Mermaid Alternative: Area Chart Style

```mermaid
xychart-beta
    title "Division 296: Where Tax Exceeds Real Gains"
    x-axis ["0%", "2%", "4%", "5%", "6%"]
    y-axis "Real Tax Rate" 0 --> 250
    bar [30, 42, 70, 105, 210]
```

## Historical Context Box

```
+------------------------------------------------------------------+
|              AUSTRALIAN INFLATION HISTORY                        |
|                                                                  |
|  Recent inflation rates:                                         |
|  - 2021: 0.7% (historical low)                                  |
|  - 2022: 6.1% (in the danger zone!)                             |
|  - 2023: 5.4% (above the 100% threshold)                        |
|  - 2024: 3.8% (approaching warning zone)                        |
|                                                                  |
|  During 2022-2023, Division 296 would have taxed MORE than      |
|  100% of real gains for anyone with 7% returns.                 |
+------------------------------------------------------------------+
```

## Accessibility Notes

1. **Colorblind mode:** Use pattern fills (diagonal lines for danger zone)
2. **High contrast:** Red line on white background meets WCAG AA
3. **Screen reader:** Full data table must precede chart
4. **Animation:** Optional - show line animating up as "inflation increases"

## Rendering Recommendations

- **Primary format:** Interactive line chart with inflation slider
- **Static format:** SVG with annotated callouts
- **Animation:** Show effective rate climbing as inflation increases
- **Print:** Color print required; grayscale loses meaning
