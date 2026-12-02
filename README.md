# Algerian Wilayas Dashboard

An interactive geographic and statistical visualization dashboard built with ArcGIS Maps SDK for JavaScript and D3.js. The project explores how coordinated visualizations can help users compare population and unemployment indicators across selected Algerian wilayas.

## Overview

Developed as an educational GIS and information visualization project, the dashboard combines an interactive map with three selectable charts. Users can explore geographic locations, compare indicators, and interact with visual elements while maintaining a consistent selection across views.

## Features

- **Interactive map:** displays nine wilayas as colored geographic markers, with popups containing their statistical information. Main map zoom is limited to levels 5–13.
- **Bar chart:** compares population or unemployment, with rounded bars, value labels and animated updates.
- **Pie chart:** displays population distribution among the nine wilayas, with white radial percentage labels, a clickable legend and drag-and-drop slice reordering.
- **Bubble chart:** represents indicator values through proportional bubble areas. D3 force simulation provides draggable bubbles, repulsion, collision avoidance and gentle attraction toward the center.
- **Linked selection:** selecting a wilaya highlights its corresponding marker and chart elements. Selecting a chart element also zooms the map to its location.
- **Geographic magnifying lens (loupe):** an optional circular second map view magnifies the geographic area under the cursor, from 2× to 8×. Its diameter adapts to the map size (42% of the smaller dimension, capped at 320 px).
- **Consistent colors:** D3's Tableau 10 categorical palette assigns the same color to each wilaya across all views. A contrasting outline identifies the selected wilaya.
- **Responsive layout:** displays the map alongside one selected chart on desktop and stacks the panels on smaller screens, with a minimum layout width of 360 px.

## Technologies

| Technology | Purpose |
| --- | --- |
| HTML5 | Dashboard structure |
| CSS3 | Styling and responsive layout |
| JavaScript (ES modules) | Interaction, state and synchronization |
| ArcGIS Maps SDK for JavaScript 5.2 | Geographic map, markers and magnifying lens |
| D3.js 7.9.0 | Charts, scales, drag behavior and force simulation |
| SVG | Rendering statistical visualizations |

## Dataset

The dataset is embedded directly in the HTML file. It contains nine wilayas: Algiers, Oran, Constantine, Annaba, Tlemcen, Bejaia, Setif, Ghardaia and Batna.

Each record contains:

| Field | Description |
| --- | --- |
| `wilaya` | Wilaya name |
| `longitude` | Approximate city-center longitude |
| `latitude` | Approximate city-center latitude |
| `population` | Illustrative population in millions |
| `unemployment` | Illustrative unemployment rate in percent |

**Data disclaimer:** Population and unemployment values are illustrative teaching data, not official statistics. Coordinates are approximate city-center locations, not administrative boundaries. The pie chart represents only the population of the nine included wilayas, not the total population of Algeria.

## Getting started

### Requirements

- A modern web browser with WebGL support.
- An internet connection to load the ArcGIS SDK, basemap and D3.js from their external services.
- A local HTTP server for development (such as VS Code Live Server or Python).

No npm installation, database or backend server is required.

### Run locally

1. Place `ArcGIS_D3_Final_Polished.html` in your project folder and rename it to `index.html`.
2. Open the folder in VS Code.
3. Open `index.html` using the Live Server extension.

Alternatively, if Python is installed, run the following command from the project folder:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## How to use

1. Select a chart from the **Choose a chart** menu: Bar chart, Population pie chart or Bubble chart.
2. For the bar or bubble chart, choose Population or Unemployment. The pie chart always represents population because unemployment rates are not additive.
3. Click a map marker, bar, pie slice, legend item or bubble to select a wilaya.
4. Drag a pie slice onto another slice to change its arrangement without changing its value.
5. Drag and release bubbles to interact with the force simulation.
6. Enable **Show magnifying lens (loupe)** and move the cursor over the map. Adjust the magnification slider as needed.

## Project structure

After renaming the HTML file for deployment:

```text
algerian-wilayas-dashboard/
├── index.html    # HTML, CSS, JavaScript and embedded dataset
└── README.md     # Project documentation
```

The application uses a shared `selectedWilaya` state and a shared ordinal color scale to coordinate the map and charts. The geographic loupe uses a second ArcGIS MapView at a higher magnification, rather than enlarging markers alone.

## Deployment with GitHub Pages

1. Create a GitHub repository and upload `index.html` and `README.md` to its root.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Once deployment finishes, open the URL displayed in GitHub Pages settings. It typically follows `https://<username>.github.io/<repository-name>/`.

## Limitations

- The application covers nine selected wilayas and uses illustrative statistical data.
- The geographic lens provides localized magnification rather than continuous mathematical fisheye distortion.
- Tableau 10 is retained for consistent categorical colors; full color-vision accessibility has not been validated.
- External libraries and basemap services require network access and may be subject to provider terms or access requirements.
- Live browser rendering and interactions should be tested before submission or deployment.

## References

- [ArcGIS Maps SDK for JavaScript](https://developers.arcgis.com/javascript/latest/)
- [D3.js documentation](https://d3js.org/)
- [D3 categorical color schemes](https://d3js.org/d3-scale-chromatic/categorical)
- [D3 force simulation](https://d3js.org/d3-force)
- [D3 drag behavior](https://d3js.org/d3-drag)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
