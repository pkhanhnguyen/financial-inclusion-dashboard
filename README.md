# Financial Inclusion Dashboard

**Live Demo:** https://pkhanhnguyen.github.io/financial-inclusion-dashboard/

**Source Code:** https://github.com/pkhanhnguyen/financial-inclusion-dashboard

An interactive dashboard for exploring financial access and usage across economies, demographic groups, and survey years using World Bank data. It supports policy analysis, financial research, and market exploration through coordinated geographic, historical, and demographic comparisons.

## Getting started

1. Download and extract the project ZIP, or clone the repository.
2. Keep all source files together in the same directory.
3. Open `index.html` in Chrome or Edge.

No installation, build step, server, API key, or internet connection is required for the charts. External data-source links require internet access. A desktop browser is recommended.

## Usage

### Filters and summary statistics

Select a region, country, survey year, financial indicator, and demographic comparison. The dashboard supports account ownership, digital payments, formal saving, and formal borrowing, with comparisons between women and men or the poorest 40% and richest 60%.

Four summary cards display the overall indicator rate, demographic gap, change through 2024, and number of countries with available data. Rates are expressed as percentages; gaps and changes are expressed in percentage points.

### Global access map (Graph 01)

- Hover over a country to inspect its value.
- From the global overview, click a country to focus its geographic region and apply a geographic filter where available. A subsequent click selects a country.
- Income filters remain active during geographic navigation.
- When the map is manually zoomed, clicking selects a country directly and preserves the viewport.
- Double-click to restore the current geographic overview.

### Inclusion over time (Graph 02)

- View overall and demographic rates across all available survey years, regardless of the selected year filter.
- Select a country to examine its history or view unweighted country averages for the selected region.
- Hover over data points to inspect values and compare demographic trends.

### Indicator relationships (Graph 03)

- Choose two distinct financial indicators for the X and Y axes.
- Each point represents an economy with observations for both indicators in the selected survey year.
- Hover over a point to inspect values or click to select the corresponding country.

Graphs 02 and 03 use adaptive axes. Double-click or use the chart reset button to restore their calculated ranges.

### Demographic access gaps (Graph 04)

- Rank comparable economies by overall financial access or absolute demographic gap.
- Switch between grouped bars (fixed 0–100% scale) and dumbbell plots (focused scale).
- Choose a visible window of 10, 20, or 30 economies. This changes the number displayed, not the set of eligible economies.
- Use the mouse wheel, slider, or arrow buttons to browse the ranked list.
- Click a bar or dot to select a country.

### Navigation

Country selections are linked across views. The country dropdown, demographic chart, and scatterplot select countries directly. Use **Expand** to enlarge a chart and **Escape** or **Close** to return to the dashboard. **Reset filters** restores the initial settings. The information button provides data sources and methodology.

## Data and methodology

The embedded country-level observations are extracted from the [World Bank Global Findex Database 2025](https://www.worldbank.org/en/publication/globalfindex) CSV. The dashboard includes survey waves from 2011, 2014, 2017, 2021, and 2024; the limited 2022 wave is excluded.

| Indicator | Source variable |
| --- | --- |
| Account ownership | `account_t_d` |
| Made or received digital payments | `g20_any` |
| Formal saving | `fin17a_17a1_d` |
| Formal borrowing | `fin22a_22a1_22g_d` |

- Missing observations are not imputed.
- Aggregates are unweighted country means, not population-weighted estimates. Coverage can differ by year and indicator.
- The summary demographic gap is signed (men minus women, or richest 60% minus poorest 40%); gap rankings use absolute differences.
- Historical change uses matched country observations at the indicator's baseline and 2024.

## Project structure

```text
.
├── index.html      # Dashboard interface and chart containers
├── styles.css      # Styling and viewport layout
├── dashboard.js    # Filtering, ranking, calculations, charts and linked interactions
├── data.js         # Country-level observations and offline geographic boundaries
├── plotly.min.js   # Bundled Plotly.js v3.3.1 library
└── README.md       # Project documentation
```

## Third-party components

- [Plotly.js](https://plotly.com/javascript/) — MIT license; bundled notices retained in `plotly.min.js`.
- [Natural Earth](https://www.naturalearthdata.com/) — public-domain geographic data.
- [World Bank](https://www.worldbank.org/) — source attribution is provided above and in the dashboard information dialog.

## Contributors

Khanh Nguyen, Han Dang, and Anh Tran.

