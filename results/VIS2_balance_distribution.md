# Visualization 2: Superannuation Balance Distribution Diagram

## Purpose
Show where the $3M threshold sits in the distribution of Australian superannuation balances, highlighting the gap between median balances and the affected population.

## Data Specification

### Distribution Percentiles (Approximate 2024 Data)

| Percentile | Balance | Description |
|------------|---------|-------------|
| 10th | $30,000 | Young/low-income workers |
| 25th | $80,000 | Early career |
| 50th (Median) | $200,000 | Mid-career average |
| 75th | $450,000 | Late career |
| 90th | $800,000 | High earners |
| 95th | $1,200,000 | Top 5% |
| 99th | $2,500,000 | Top 1% |
| 99.5th | $3,000,000 | **THRESHOLD** |
| 99.9th | $5,000,000+ | Ultra-high |

### Key Statistics
- **Median balance:** $200,000
- **Mean balance:** $380,000
- **Threshold:** $3,000,000
- **Gap (Median to Threshold):** $2,800,000 (14x median)

## Mermaid Diagram

```mermaid
xychart-beta
    title "Australian Superannuation Balance Distribution (2024)"
    x-axis ["10th", "25th", "50th", "75th", "90th", "95th", "99th", "99.5th", "99.9th"]
    y-axis "Balance ($)" 0 --> 5500000
    bar [30000, 80000, 200000, 450000, 800000, 1200000, 2500000, 3000000, 5000000]
```

## Histogram Representation (ASCII-style)

```
Super Balance Distribution with $3M Threshold
=============================================

$5M+  |                                    [0.1%] ▓▓
$4M   |
$3M   |------------------------------ [0.5%] ▓▓▓▓▓▓ <-- THRESHOLD
$2.5M |
$2M   |                    [0.5%] ▓▓▓▓
$1.5M |
$1M   |           [5%] ▓▓▓▓▓▓▓▓▓▓▓
$800K |      [5%] ▓▓▓▓▓▓▓▓▓▓
$600K |
$450K |   [15%] ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
$300K |
$200K | [25%] ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ <-- MEDIAN
$100K | [15%] ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
$50K  | [10%] ▓▓▓▓▓▓▓▓▓
$0    | [20%] ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
      +---------------------------------------
        0%     25%    50%    75%    100% of population

Legend: ▓ = Population segment
        <-- THRESHOLD marks the $3M cutoff (0.5% affected)
        <-- MEDIAN marks the $200K midpoint
```

## Visual Styling

### Color Scheme
- **Distribution bars:** #457B9D (medium blue)
- **Threshold marker:** #E63946 (warning red) with dashed line
- **Median marker:** #2A9D8F (teal)
- **Affected zone (top 0.5%):** #E63946 (red fill)
- **Background:** #FFFFFF (white)
- **Grid:** #F0F0F0 (light gray)

### Layout
```
+----------------------------------------------------------+
|                  SUPER BALANCE DISTRIBUTION               |
|                                                          |
|  [Full histogram with percentile markers]                |
|                                                          |
|  $3M ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ [0.5%]      |
|                                                          |
|  MEDIAN: $200K          THRESHOLD: $3M                   |
|  GAP: 14x median        AFFECTED: 80,000 accounts        |
|                                                          |
+----------------------------------------------------------+
```

## Key Insight Callouts

```
+------------------------+    +------------------------+
|    THE 0.5% REALITY    |    |    THE MEDIAN GAP      |
|                        |    |                        |
|  $3M threshold catches |    |  Average Australian:   |
|  only the top 0.5% of  |    |  $200,000 in super     |
|  super accounts TODAY  |    |                        |
|                        |    |  Threshold: $3,000,000 |
|  But bracket creep     |    |                        |
|  will grow this to     |    |  That's 15x more than  |
|  4%+ by 2055           |    |  the typical retiree   |
+------------------------+    +------------------------+
```

## Alt-Text Description

"Histogram showing Australian superannuation balance distribution. The median balance is $200,000 (shown in teal), while the Division 296 threshold of $3 million is marked in red at the 99.5th percentile. Only 0.5% of accounts (approximately 80,000) currently exceed the threshold, but this will grow significantly due to bracket creep. The gap between median and threshold is 15 times the typical balance."

## Comparative Table

| Metric | Value | Visual Representation |
|--------|-------|----------------------|
| Minimum | $0 | | (1px) |
| 25th percentile | $80,000 | |||| (5px) |
| **Median** | **$200,000** | ||||||||||| (13px) [TEAL] |
| 75th percentile | $450,000 | ||||||||||||||||||||||||||| (29px) |
| 90th percentile | $800,000 | ||||||||||||||||||||||||||||||||||||||||||||||||||| (53px) |
| 95th percentile | $1,200,000 | ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||| (80px) |
| 99th percentile | $2,500,000 | ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||| (167px) |
| **Threshold** | **$3,000,000** | |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||| [RED] (200px) |

## Accessibility Notes

1. **Screen readers:** Provide data table before chart
2. **Colorblind:** Use distinct patterns (solid bars vs. hatched for threshold)
3. **Keyboard navigation:** Tab through percentile values
4. **Text alternatives:** Full description in alt-text

## Rendering Recommendations

- **Best format:** Interactive histogram with hover tooltips
- **Static format:** SVG with embedded data table
- **Print:** Horizontal bar chart, A4 portrait
