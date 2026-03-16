# Visualization 1: Bracket Creep Timeline Chart

## Purpose
Demonstrate how the non-indexed $3M threshold captures exponentially more Australians over time due to compound growth in superannuation balances.

## Data Specification

### X-Axis: Years (2025-2055)
- Range: 30-year projection
- Interval markers: Every 5 years (2025, 2030, 2035, 2040, 2045, 2050, 2055)
- Format: YYYY

### Y-Axis: Estimated Affected Australians
- Range: 0 to 500,000
- Scale: Linear (alternatively logarithmic for dramatic effect)
- Format: Thousands (K)

### Data Points (Estimated)

| Year | Affected Australians | Cumulative Growth Factor |
|------|---------------------|-------------------------|
| 2025 | 80,000 | 1.0x |
| 2030 | 110,000 | 1.4x |
| 2035 | 160,000 | 2.0x |
| 2040 | 240,000 | 3.0x |
| 2045 | 350,000 | 4.4x |
| 2050 | 480,000 | 6.0x |
| 2055 | 650,000 | 8.1x |

**Growth Assumption:** 7% annual compound growth in super balances, threshold remains fixed at $3M.

## Mermaid Diagram

```mermaid
xychart-beta
    title "Division 296 Bracket Creep: Australians Captured by $3M Threshold (2025-2055)"
    x-axis [2025, 2030, 2035, 2040, 2045, 2050, 2055]
    y-axis "Affected Australians (thousands)" 0 --> 700
    line [80, 110, 160, 240, 350, 480, 650]
```

## Visual Styling

### Color Scheme
- **Line color:** #E63946 (Warning red)
- **Fill gradient:** #E63946 (top) to #F4A261 (bottom) - red to amber
- **Background:** #FAFAFA (off-white)
- **Grid lines:** #E0E0E0 (light gray)
- **Text:** #1D3557 (dark blue)

### Annotations
1. **2025 marker:** "First year: ~80,000 affected"
2. **2035 marker:** "Doubled to ~160,000 in 10 years"
3. **2055 marker:** "8x growth: ~650,000 affected"
4. **Threshold note:** "$3M threshold FIXED (no indexation)"

### Typography
- **Title:** 18px, bold, dark blue (#1D3557)
- **Axis labels:** 12px, regular, gray (#457B9D)
- **Annotations:** 10px, italic, red (#E63946)

## Alt-Text Description

"Line chart showing exponential growth in Australians affected by Division 296 super tax from 2025 to 2055. Starting at 80,000 people in 2025, the curve rises steeply to 650,000 by 2055 - an 8-fold increase. The $3M threshold remains fixed while super balances grow, capturing progressively more retirees over time."

## Key Insights Box

```
+--------------------------------------------------+
| BRACKET CREEEP EFFECT                            |
|                                                  |
| Without indexation, the $3M threshold acts like  |
| a wealth tax on long-term savers:                |
|                                                  |
| - 2025: 0.5% of accounts affected                |
| - 2055: ~4% of accounts projected affected       |
|                                                  |
| A teacher who started at 25 could hit $3M by 65  |
| just from steady employer contributions.         |
+--------------------------------------------------+
```

## Accessibility Notes

1. **Colorblind friendly:** Use patterns (dots, dashes) in addition to colors
2. **High contrast:** Ensure text-to-background ratio > 4.5:1
3. **Screen reader:** Data table should precede chart in HTML
4. **Motion:** No animation required for static specification

## Rendering Recommendations

- **Libraries:** D3.js, Chart.js, or Plotly for interactive versions
- **Static export:** SVG format preferred for scalability
- **Print:** PDF at 300 DPI, A4 landscape orientation
