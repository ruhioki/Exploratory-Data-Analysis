<p align="center">
  <img src="assets/atlas-eda-banner.svg" alt="Atlas EDA animated banner" width="100%">
</p>

# Atlas EDA | Exploratory Data Analysis Studio

> 📊 **[🚀 LAUNCH THE LIVE ATLAS EDA APPLICATION → https://ruhioki.github.io/Exploratory-Data-Analysis/](https://ruhioki.github.io/Exploratory-Data-Analysis/)**

A modern, browser-based exploratory data analysis workspace for inspecting CSV datasets, understanding data quality, discovering distributions and relationships, and preparing clean exports.

## Features

- **CSV workspace:** Upload a local CSV or explore the built-in sales dataset. Drag and drop is supported.
- **Dataset preview:** Search across records, sort columns, paginate results, and inspect values.
- **Data-quality checks:** Completeness, missing cells, duplicate records, and a quick quality score.
- **Interactive charts:** Numeric distributions, category counts, scatter plots, and Pearson correlation heatmaps.
- **Automated findings:** Contextual summaries of missing data, duplicate rows, numeric variation, and categorical features.
- **Column profiles:** Detected types, unique values, completeness, numeric ranges, means, and more.
- **Descriptive statistics:** Count, mean, median, standard deviation, quartiles, minimum, maximum, and sum.
- **Cleaning tools:** Trim whitespace, normalize text case, fill missing values, remove duplicate rows, and undo recent changes.
- **Export:** Download the current dataset or descriptive statistics as CSV.
- **Responsive UI:** Dark-first design, light mode, animated SVG banner, and mobile-friendly layout.
- **Privacy-conscious:** CSV parsing and analysis run locally in your browser. Your dataset is not sent to a server.

## Getting started

1. Open the [live application](https://ruhioki.github.io/Exploratory-Data-Analysis/).
2. Load the sample dataset or upload a CSV file.
3. Choose columns and explore the visualizations.
4. Review the quality panel, automated findings, and column profiles.
5. Apply cleaning actions as needed and export your result.

You can also run it locally by opening `index.html` in a modern browser. No package installation or build step is required.

## Deployment

GitHub Pages deployment is automated using the workflow in `.github/workflows/deploy-pages.yml`.

To enable it, open **Settings → Pages** in the repository and select **GitHub Actions** as the build and deployment source. Each push to `main` then triggers deployment.

## Technology

- HTML5, CSS, and vanilla JavaScript
- Canvas-based interactive charts
- SVG animation
- GitHub Actions and GitHub Pages

## Repository

[View the source code](https://github.com/ruhioki/Exploratory-Data-Analysis)

---

Built as a hands-on data analysis portfolio project.
