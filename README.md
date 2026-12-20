# routerun

RouteRun: a route planner for parcel delivery that works on your phone.

Paste all the addresses for the day once. It finds each one on the map (OpenStreetMap search), puts the stops in a short order (nearest neighbour, then 2-opt and or-opt improvement), and takes you through them one by one: navigate in Google Maps, then mark the stop delivered or not delivered. Progress is saved in the browser.

Everything is in `index.html` (Leaflet is bundled inside it). Open it through GitHub Pages or straight from a saved file in Chrome.
