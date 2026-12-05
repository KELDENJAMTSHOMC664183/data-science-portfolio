# Kelden Jamtsho - Data Science Portfolio

Live site: **https://keldenjamtshomc664183.github.io/data-science-portfolio/**

This repository holds the source of my data science portfolio website, published with GitHub Pages. The site introduces me, lists my technical skills and showcases three projects from CISC7204 Data Science and Data Visualization (University of Macau, 2026/2027 Semester 1).

## Featured projects

| Project | Type | Repository |
|---|---|---|
| The Power-Hungry World: Global Electricity Consumption Across Sectors (1990-2022) | Team semester project | [cisc7204-semester-project-power-hungry-world](https://github.com/KELDENJAMTSHOMC664183/cisc7204-semester-project-power-hungry-world) (copy of the team repository [UNCHIKIT/CISC7204-GroupG-SemesterProject-Team03](https://github.com/UNCHIKIT/CISC7204-GroupG-SemesterProject-Team03)) |
| Money and Happiness in America (1972-2024) | Assignment 01, pair work | [cisc7204-assignment01-money-happiness](https://github.com/KELDENJAMTSHOMC664183/cisc7204-assignment01-money-happiness) |
| Does Marriage Buy Happiness? (1972-2024) | Assignment 02, pair work | [cisc7204-assignment02-marriage-happiness](https://github.com/KELDENJAMTSHOMC664183/cisc7204-assignment02-marriage-happiness) |

## Repository structure

```text
.
├── index.html          # the portfolio page
├── assets/
│   ├── style.css       # site styling
│   └── img/            # project figures shown on the site
├── .nojekyll           # serve the files as-is (no Jekyll build)
└── README.md
```

## Run locally

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Deployment

GitHub Pages publishes the `main` branch from the repository root. Every push to `main` updates the live site within a minute or two.

## Responsible sharing

The site contains no passwords, API keys or restricted data. The figures were produced from public datasets (General Social Survey, World Bank, UN Statistics Division Energy Balance); each project repository credits its sources and states their usage terms.
