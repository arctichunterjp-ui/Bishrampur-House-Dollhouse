# Bishrampur Twin House — V2 exterior upgrade

## Implemented in this source package

- Kept the existing lightweight Canvas-based renderer and its projection, camera, pointer/touch, room hit-testing and drawing pipeline.
- Preserved Exterior / First floor / Ground floor views.
- Preserved room labels, furniture visibility, sun azimuth slider, orbit/zoom/pan and room selection.
- Added a restrained contemporary facade-detail layer: entrance canopy, dark vertical feature piers, floor/plinth bands, warm timber accent, parapet coping and a downpipe.
- Added a roof-detail visibility toggle with a service walkway, solar-array perimeter rails, stair-headroom landing trim and a visual equipment plinth.
- Added a night-mode toggle that changes the sky, site palette and face-lighting response.
- Kept the reserved plot (the model's y=36..72 zone) as open ground; it is explicitly rendered as undeveloped land.
- Kept the current GitHub Pages deployment structure (`docs/index.html`). No external libraries or network dependencies were added.

## Important geometry validation note

The selected project brief identifies each twin unit as **18 ft × 50 ft**. The live mesh in the supplied source does not currently implement that exact footprint: its main house geometry is built with local x coordinates from 11 to 50 (39 ft) and y coordinates from 0 to 18 (18 ft), while the site model has an east-west 50 ft axis and a north-south 36 ft developed/36 ft reserved split. The 11 ft west-side strip also contains service-yard and outdoor-toilet geometry.

The V2 visual upgrade deliberately does **not** stretch or move the floor-plan mesh to force a 50 ft dimension. Doing so would distort room dimensions, furniture clearances, openings, stairs and service-yard relationships. The 18 × 50 ft target is recorded as the selected design intent, but exact geometry reconciliation remains a separate architectural task requiring an approved dimensioned plan (including whether the 11 ft service strip is part of or outside the building footprint).

The README and on-screen note continue to identify the project as conceptual. This model is not a construction drawing; a licensed local engineer must verify survey dimensions, setbacks, structure, solar layout, drainage and code compliance.

## How to publish

1. Keep a copy of the current live repository as the V1 backup.
2. Review this V2 package locally.
3. Replace the repository contents with this package only after review, keeping the existing `docs/` publishing source.
4. Commit and push to the existing GitHub Pages branch.
5. Test the published URL on desktop and Android, especially the original floor views and touch controls.

## Controls added

- **Modern facade** — toggles the new facade-detail geometry in Exterior view.
- **Roof details** — toggles the rooftop walkway, rails, landing trim and equipment plinth in Exterior view.
- **Night mode** — switches the environment palette and reduces the directional-light contribution.

---

## Later note — Dec 14 evening (Nepali Festival revision)

A new design direction was recorded the same day:

- External covered stairs preferred over internal stairs
- Deep east verandah (dalan) + courtyard emphasis on the reserved 10 dhur
- Stronger festival / guest readiness (Dashain, Tihar, outdoor cooking zone, flexible guest room)

Full room-by-room brief: [`NEPALI-FESTIVAL-REVISION.md`](NEPALI-FESTIVAL-REVISION.md)  
Updated project brief: [`PROJECT-BRIEF.md`](PROJECT-BRIEF.md)

The live V2 mesh and drawing code in `index.html` have **not** been changed yet. Geometry update for external stairs, verandah and courtyard is deferred to a future V3 pass so the current viewer remains stable.
