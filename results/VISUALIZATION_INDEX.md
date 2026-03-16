# Division 296 Super Tax Visualization Suite

## Overview

This document provides a comprehensive index of all visualizations created for the Division 296 superannuation tax research project. Each visualization includes detailed specifications, Mermaid diagrams, color schemes, and accessibility notes.

## Quick Reference

| # | Visualization | File | Purpose |
|---|--------------|------|---------|
| 1 | Bracket Creep Timeline | VIS1_bracket_creep_timeline.md | Shows exponential growth in affected Australians |
| 2 | Balance Distribution | VIS2_balance_distribution.md | Where $3M sits in super balance distribution |
| 3 | Phantom Wealth Tax | VIS3_phantom_wealth_tax.md | Effective real tax rates at various inflation levels |
| 4 | 30-Year Projection | VIS4_30year_retirement_projection.md | Super depletion with/without Division 296 |

## Key Messages

### 1. Bracket Creep Effect
- **2025:** ~80,000 Australians affected (0.5%)
- **2055:** ~650,000 Australians affected (4%+)
- **Cause:** $3M threshold not indexed to inflation

### 2. Balance Distribution Reality
- **Median balance:** $200,000
- **Threshold:** $3,000,000
- **Gap:** 15x the median balance
- **Affected today:** Only top 0.5%

### 3. Phantom Wealth Problem
- **At 2% inflation:** 30% nominal = 42% real tax rate
- **At 5% inflation:** 30% nominal = 105% real tax rate
- **Above 5%:** Tax exceeds 100% of real gains

### 4. Retirement Shortfall
- **Without D296:** $200K remaining at age 95
- **With D296:** Depleted at age 93
- **Shortfall:** 2 years of unfunded aged care

## Color Scheme (Consistent Across All)

| Element | Color | Hex Code | Usage |
|---------|-------|----------|-------|
| **Danger/Impact** | Red | #E63946 | Affected zones, warning lines |
| **Safe/Good** | Teal | #2A9D8F | Without-tax scenarios, median |
| **Warning** | Amber | #F4A261 | Gradient transitions |
| **Neutral** | Blue | #457B9D | Reference lines, data bars |
| **Background** | Off-white | #FAFAFA | Chart backgrounds |
| **Text** | Dark blue | #1D3557 | Titles, labels |

## Mermaid Quick Reference

All visualizations use Mermaid xychart-beta syntax for consistency:

```mermaid
xychart-beta
    title "Chart Title"
    x-axis [data points]
    y-axis "Label" range
    line [values]
```

## Accessibility Compliance

All visualizations include:
- Alt-text descriptions (150-200 words)
- Data tables preceding charts
- Colorblind-friendly patterns
- High contrast ratios (>4.5:1)
- Screen reader compatible structure

## Recommended Rendering Stack

**Interactive:**
- D3.js or Chart.js for web
- Plotly for data exploration

**Static:**
- Mermaid.live for quick renders
- SVG export for print

**Animation:**
- Framer Motion for React
- D3 transitions

## Usage Notes

1. Each visualization file is self-contained
2. Mermaid code can be copy-pasted into any Mermaid renderer
3. Color values are hex codes for easy implementation
4. Data tables can be imported into spreadsheet software

## Data Sources

- ATO Superannuation Statistics
- APRA Quarterly Bulletins
- ASFA Retirement Standard (2024)
- RBA Inflation Data

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2026-03-16 | 1.0 | Initial visualization suite |

---

*Generated for Division 296 Super Tax Research Project*
