# Asynchronous map-layer operations

Turning OpenStreetMap's Map Data overlay on or off could block the browser while Leaflet added or removed many features. I worked across the Leaflet OSM plugin and the website to let the browser handle input during layer operations and show feedback while data was being fetched. [My merged website PR #5009](https://github.com/openstreetmap/openstreetmap-website/pull/5009)

## Scheduling, cancellation and controls

In the plugin, I added an opt-in asynchronous mode that schedules individual layer additions and removals with timers on the browser's main thread. Yielding between operations gives the browser opportunities to handle input. XML parsing and layer creation still run synchronously. [My merged scheduling PR #38](https://github.com/openstreetmap/leaflet-osm/pull/38) - [Layer implementation](https://github.com/openstreetmap/leaflet-osm/blob/8fd130e5c3a2319cb582bd701dd6e610fd59ba1b/leaflet-osm.js)

During website review, Anton Khorev showed that repeatedly toggling Map Data could queue alternating adds and removals. I added `cancelLoading` to clear the pending timers from layer iteration. The website checkbox calls it before applying the user's latest choice. I also added a spinner to the Map Data label for the fetch, with cleanup when the request settles or the checkbox is cleared. The spinner tracks the request phase. [Toggle review](https://github.com/openstreetmap/openstreetmap-website/pull/5009#issuecomment-2369641597) - [My merged cancellation PR #47](https://github.com/openstreetmap/leaflet-osm/pull/47) - [Checkbox handler](https://github.com/openstreetmap/openstreetmap-website/blob/fce21d925354c8bbd84c6a9d5c85ddc6963d42aa/app/assets/javascripts/leaflet.layers.js) - [Fetch and spinner](https://github.com/openstreetmap/openstreetmap-website/blob/fce21d925354c8bbd84c6a9d5c85ddc6963d42aa/app/assets/javascripts/index/layers/data.js)

## Validation and trade-offs

I added plugin tests for asynchronous layer creation, feature metadata, and styles. For the cancellation and checkbox sequence, my validation was manual testing through the website integration. [Plugin tests](https://github.com/openstreetmap/leaflet-osm/blob/8fd130e5c3a2319cb582bd701dd6e610fd59ba1b/test/osm_test.js) - [Cancellation test notes](https://github.com/openstreetmap/leaflet-osm/pull/47)

Scheduling made the page more responsive during heavy rendering, at the cost of more time to finish drawing in the local comparisons I reported. Drawing progressively could also produce a visible flash. In separate merged work, `deevroman` sped up feature preparation by replacing repeated membership scans with lookups by node ID. [Rendering discussion](https://github.com/openstreetmap/openstreetmap-website/pull/5009#issuecomment-2736676415) - [Data processing PR #43](https://github.com/openstreetmap/leaflet-osm/pull/43)
