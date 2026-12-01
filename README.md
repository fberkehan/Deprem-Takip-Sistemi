# Deprem-Takip-Sistemi

A single-page web app that lists recent earthquakes in Turkey and shows each one on an embedded map.

## Overview

The page fetches earthquake events from the public AFAD earthquake API for the last 24 hours and renders them as a table (location, date/time, depth, magnitude). Selecting a row opens a panel with an embedded Google Map of the epicentre and a short, magnitude-based description. The web page was also packaged as an Android APK (`depremtest.apk`, a test build included in this repository).

## Features

- Fetches the most recent events from the AFAD `apiv2/event/filter` endpoint (through a CORS proxy) and shows location, date/time, depth and magnitude.
- Click a row to open a popup with an embedded Google Maps view of the epicentre.
- Magnitude-based labels with short guidance text (light / strong / dangerous).
- Quick filter buttons to narrow the table by magnitude range.
- Dark mode toggle and a loading indicator.
- Link to call the emergency number (112) from the page.

## Tech stack

- HTML, CSS, vanilla JavaScript (`fetch`)
- [Halfmoon](https://www.gethalfmoon.com/) UI framework, jQuery, animate.css (loaded from CDNs)
- AFAD earthquake API, Google Maps embed

## Getting started

1. Clone the repository.
2. Open `deprem.html` in a browser (an internet connection is required for the API, CDNs and map).
3. Note: the app requests data through a public CORS proxy that may require opt-in or may no longer be available. If the table stays empty, replace the proxy URL in `main.js` (`fetchDeprems`) with your own backend or proxy.

## Project structure

```
deprem.html      Page markup
main.js          Data fetching, table rendering, filters, map popup, dark mode
style.css        Styling
depremtest.apk   Android test build of the page
```

## Notes

This is an early project from 2023, kept here for reference.
