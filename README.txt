Mini Environmental Monitoring Web GIS  (Assignment No. 3 - Lab)

Files
- index.html          : page structure
- style.css           : styling
- app.js              : OpenLayers map + Open-Meteo API logic
- API_Request_URL.txt : API URL used
- screenshot.png      : (apni screenshot yahan rakhein)

How to run
1. Folder ko VS Code mein kholein.
2. index.html par right-click -> "Open with Live Server"
   (ya direct browser mein double-click).
3. Internet zaroori hai (OpenLayers CDN, OpenStreetMap tiles, Open-Meteo API).

Locations badalne ke liye app.js ke upar LOCATIONS array edit karein.

Extra features
- Search bar (Open-Meteo Geocoding API): koi bhi jagah search karein, map wahan jaata hai aur uska weather popup mein aata hai.
- Base maps: Street (OpenStreetMap), Terrain (OpenTopoMap), Satellite (Esri) - map ke upar right corner ke buttons se switch karein.
