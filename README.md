# CAT4 Results Dashboard

A simple, standalone HTML dashboard for visualizing CAT4 (Cognitive Abilities Test) results. No installation or build step required — just open in a browser.

## Screenshots

### Report View
![Report View](screenshots/report-view.png)

View individual score breakdowns with visual bars showing performance relative to national average.

### Radar View
![Radar View](screenshots/radar-view.png)

Compare multiple children's cognitive profiles on a radar chart.

---

## Quick Start

1. Open `demo-cat4-dashboard.html` in any modern browser
2. Use the toggle buttons to switch between Report View and Radar View
3. Click on a child's name to view their individual scores

---

## Customizing Your Children's Data

Edit the `CAT4_CHILDREN` array at the top of the HTML file:

```html
<script>
  window.CAT4_CHILDREN = [
    {
      name: "Sophie",
      color: "#ec4899",
      verbal: 128,
      quantitative: 115,
      nonVerbal: 121,
      spatial: 112
    },
    {
      name: "Oliver",
      color: "#0ea5e9",
      verbal: 118,
      quantitative: 131,
      nonVerbal: 125,
      spatial: 129
    }
  ];
</script>
```

### Adding More Children

Simply add another object to the array:

```javascript
window.CAT4_CHILDREN = [
  { name: "Sophie", color: "#ec4899", verbal: 128, quantitative: 115, nonVerbal: 121, spatial: 112 },
  { name: "Oliver", color: "#0ea5e9", verbal: 118, quantitative: 131, nonVerbal: 125, spatial: 129 },
  { name: "Emma",   color: "#10b981", verbal: 115, quantitative: 122, nonVerbal: 118, spatial: 120 }
];
```

### Changing Names

Update the `name` field:

```javascript
{ name: "Your Child's Name", ... }
```

### Changing Scores

Update any of the four score fields. Valid scores range from **70 to 150**:

| Field | Description |
|-------|-------------|
| `verbal` | Verbal Reasoning score |
| `quantitative` | Quantitative Reasoning score |
| `nonVerbal` | Non-Verbal Reasoning score |
| `spatial` | Spatial Reasoning score |

The **Mean SAS** is calculated automatically.

### Changing Colors

Update the `color` field with any hex color code:

```javascript
{ name: "Sophie", color: "#ec4899", ... }  // pink
{ name: "Oliver", color: "#0ea5e9", ... }  // sky blue
```

#### Suggested Colors

| Color | Hex Code |
|-------|----------|
| Pink | `#ec4899` |
| Sky Blue | `#0ea5e9` |
| Green | `#10b981` |
| Purple | `#8b5cf6` |
| Orange | `#f97316` |
| Teal | `#14b8a6` |
| Rose | `#f43f5e` |
| Indigo | `#6366f1` |

---

## Understanding the Scores

### Standard Age Score (SAS)

- **National Average**: 100
- **Standard Deviation**: 15

### Score Interpretation

| SAS Range | Level | Stanine | Percentile |
|-----------|-------|---------|------------|
| ≥127 | Very High | 9 | 97%+ |
| 119-126 | High | 7-8 | 78-96% |
| 89-118 | Average | 4-6 | 23-77% |
| <89 | Below Average | 1-3 | <23% |

### The Four Batteries

| Battery | Measures |
|---------|----------|
| **Verbal** | Vocabulary, language concepts, verbal reasoning |
| **Quantitative** | Number sequences, mathematical reasoning |
| **Non-Verbal** | Problem solving with shapes and patterns |
| **Spatial** | Mental manipulation of 2D/3D shapes |

---

## Technical Notes

- Uses React 18 + Babel Standalone (compiles JSX in browser)
- Styled with Tailwind CSS
- No build step or server required
- Works offline after first load (CDN scripts are cached)

---

## Generating Screenshots

To capture screenshots for documentation:

1. Open the dashboard in Chrome
2. Press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows)
3. Type "screenshot" and select "Capture full size screenshot"
4. Save to `screenshots/` folder
