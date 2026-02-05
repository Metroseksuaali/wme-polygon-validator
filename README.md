# WME Polygon Validator

A userscript for Waze Map Editor that provides real-time validation of polygon geometry. It warns you immediately when a polygon becomes self-intersecting (invalid), helping you avoid save errors.

## Features

- Real-time detection of self-intersecting polygons
- Visual warning banner when invalid geometry is detected
- Red markers on the map showing exact intersection points
- Warnings automatically disappear when the geometry is fixed

## Installation

This script requires a userscript manager browser extension:

- [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Firefox, Edge, Safari, Opera)
- [Greasemonkey](https://www.greasespot.net/) (Firefox)
- [Violentmonkey](https://violentmonkey.github.io/) (Chrome, Firefox, Edge, Opera)

### Steps

1. Install one of the userscript managers listed above
2. Click on the userscript file (`wme-polygon-validator.user.js`) in this repository
3. Click "Raw" to view the raw file
4. Your userscript manager should prompt you to install it
5. Click "Install"
6. Open [Waze Map Editor](https://www.waze.com/editor) and start editing

## Usage

1. Select an area place (lake, park, building, etc.) in WME
2. Edit the polygon nodes
3. If the edges intersect each other:
   - A red warning banner appears at the top of the screen
   - Red dots appear on the map at intersection points
4. Fix the shape by moving nodes so edges don't cross

## License

MIT License - see [LICENSE](LICENSE) file for details.
