# Mumbai Drive (Stage 1)
Run: `python3 -m http.server 8000` in this folder, then open http://localhost:8000
Three.js loads from a CDN, so you need internet.

Deploy: GitHub Pages (push files, Settings > Pages > deploy from branch), Netlify (drag the folder onto app.netlify.com/drop),
Vercel (`npx vercel`, framework "Other"). No build step.

Not built yet: Rapier physics (driving is custom arcade physics), traffic signals, pedestrians, passengers/money/fuel,
missions beyond reaching the Gateway, parking, garage, full map screen, weather, Sea Link and other areas, other drivable vehicles.
