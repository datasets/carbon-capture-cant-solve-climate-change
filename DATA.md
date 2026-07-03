# How to re-get this data

CSV links not linked directly on page — found by scraping/inspecting the article page's
network requests / embedded JS for calls to ProPublica's static asset host.

Pattern: `https://static.propublica.org/projects/graphics/2026-ccs-explainer/01_data/<DATE>_<name>.csv`

Steps to refresh:
1. Open https://projects.propublica.org/why-carbon-capture-cant-solve-climate-change/
2. View page source / devtools network tab, filter for `static.propublica.org` + `.csv`
3. Grab the four CSV URLs (dated filenames — dates may change if ProPublica updates data)
4. Download and drop into `data/`, update filenames + README if dates changed
