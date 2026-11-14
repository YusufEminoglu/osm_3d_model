# Changelog

## [1.12.0] - 2026-11-14

- When every OpenStreetMap server asked during a run is busy (HTTP 5xx or a
  full queue), the run no longer ends in an error you have to retry by hand:
  it waits for the first server's rest to end (45 seconds after a busy
  answer), says so in the status line, and asks once more. Cancel stops the
  wait at once. A server that asked to slow down, refused the computer, did
  not answer or ran out of time on the query is still never retried.
- The address a failed download asks you to report a problem at, the
  repository button and "Star the plugin" line in the viewer, and the Referer
  sent to the OpenStreetMap servers now point to the public GitLab repository
  (https://gitlab.com/geophilo1/osm_3d_model). They pointed to a GitHub page
  that no longer opens for visitors.
- Run folders say what they take on disk. The runs live in your QGIS profile,
  which a roaming profile copies at every sign-in, so the Advanced section now
  says how much space the older runs take, **Delete old runs** asks "Delete 2
  older run folders (340 MB)?", and afterwards says how much it freed. It no
  longer counts a folder of your own in the runs folder as a run it would
  delete, which made it report one run as "could not be deleted", and it says
  up front when a run is kept because a layer of the open project reads it.
  Sizes just under a unit read "1.0 MB" or "1.0 GB", not "1024 KB".
- Opening the dialog again re-reads the runs folder, so the Advanced hint and
  the Reopen button match what is on disk after runs were added or removed
  while the dialog was closed. What an earlier delete could not remove
  completely is removed by the next click on **Delete old runs**, without
  asking again, and the status line says how much it freed.
- Buildings with an OpenStreetMap `height` but no roof tags are as tall as
  OSM says in the 3D viewer. The viewer put its default pitched roof on top of
  that height, which already includes the roof, so a building tagged 12 m
  stood 14 m tall; the roof now fits under the height (at most 30 percent of it) and
  the walls stop lower. Heights from level counts and roofs from OSM roof tags
  are unchanged.
- On Windows the viewer's local server now claims its port for itself. It
  used to allow address reuse, which on Windows lets a second program bind
  the very port the viewer listens on and answer the browser's requests for
  the viewer and your exported layers.

## [1.11.1] - 2026-11-13

- Source code and issue tracker links (repository, tracker) now point to the public GitLab repository: https://gitlab.com/geophilo1/osm_3d_model

## [1.11.0] - 2026-11-11

- Four new dynamic facade styles in the shared material catalogue: **Glass** (full-height curtain wall, used for towers of 12+ floors), **Townhouse** (narrow brick bays with shutters), **Loft** (large steel-framed windows over shops) and **Coastal** (white render, shutters and deep balconies). Auto mode uses Glass, Townhouse and Loft; Coastal is offered in the Style dock and QGIS Quick Style.

## [1.10.1] - 2026-11-04

- Unloading or updating the plugin, or closing QGIS, while an OpenStreetMap
  download or a place search is running can no longer freeze QGIS. The cancel
  used to be sent while the dialog was being taken down, and in rare cases the
  download thread and the QGIS window waited for each other forever (the same
  fault was found and fixed in OSM Quick 3D 0.52.0). The cancel is now sent
  only after the dialog is gone, and finished downloads clean up after
  themselves. A new check reproduces the old order and fails on 1.10.0.

## [1.10.0] - 2026-11-04

Start from a place name, watch the download and stop it, keep every run, and
take the city to Blender as a GLB model. The OpenStreetMap servers are now
asked the way their 2026 rules require.

### What you notice first

- **Start from a place.** Type a town, a neighbourhood or an address under
  **Find a place**, press Enter or **Search**, and pick one of up to five
  matches: the map centres on it, wide enough for the largest boundary. The
  search uses QGIS's own Nominatim geocoder. The model's boundary is drawn on
  the map while the dialog is open, and the area readout now measures that
  boundary; it measured the whole map view, so it could read 77 ha for a
  30.6 ha model. A map view wider than 50 km is refused with a hint to zoom in
  or search a place; 1.9.1 built a 150 ha circle in the open sea from the
  world view.
- **A wait you can read and stop.** While the data downloads, the status line
  names the server being asked, counts the seconds and says when a busy server
  is left for the next one. Cancel stops the download within two seconds, and
  a Cancel pressed before a request goes out sends nothing; it used to run on
  for up to a minute and end in a red error box. Esc and the
  window's close button, which were ignored during a run, now hide the dialog
  while the build continues, and the toolbar icon always brings it back.
- **Your work is kept.** Every run gets its own folder in the QGIS profile
  (`osm_3d_model/runs/<date>-<time>`), and the layers are written to a
  GeoPackage there and loaded from it, so they survive saving and reopening
  the project and updating the plugin. Before, they were temporary layers that
  came back empty when a saved project was reopened, and every run overwrote
  the previous export inside the plugin's own folder, which a plugin update
  deleted. **Open data folder** opens the run instead of the plugin's install
  folder, and **Reopen last viewer** opens the last run; before the first run
  that button reads **Open sample city**. **Delete old runs** removes the
  older run folders only when you click it and confirm; it keeps the newest
  run and any run a layer of the open project still reads from.
- **Summaries that say what happened.** A DEM or basemap that could not be
  used stays in the final summary instead of showing for a fraction of a
  second before "Export ready". The basemap underlay gets at most 20 seconds
  to draw while QGIS keeps redrawing its window, and a blank result is left
  out with a warning; with unreachable tiles it used to block QGIS for 65
  seconds and then publish a fully transparent image. A run built from the
  stored copy of an earlier download says how old the copy is and offers
  **Download fresh**; it used to say "Downloading". The summary counts
  OpenStreetMap trees apart from the trees the plugin plants in parks and
  woods (in one test area, 63 of 64 "OSM trees" were planted), and says how
  many building heights are estimated.
- **GLB export.** In the viewer's Export Studio, the format **3D model
  (GLB)** saves the city as a binary glTF (`.glb`) file in metres, which
  Blender, Rhino 8 and SketchUp 2025 or later import directly. It holds the
  static city on screen: buildings with their roofs (one object per OSM
  building), roads, sidewalks, paths and bike lanes, the ground and model base,
  greens and water, trees, street furniture and fences, in plain colours
  without textures. The origin is the ground at the centre of the study area,
  and the file records its coordinate system and the OpenStreetMap
  attribution. The sky, the lights and the moving cars, cyclists and
  pedestrians are left out. For 3D printing, convert the file to STL or 3MF
  first.

### Polite to the OpenStreetMap servers

- **A server rests after an error.** QGIS reports every 4xx and 5xx answer as
  a network error, so the plugin never saw the status and retried every error
  (429, 406, 403, 400, 502, 504) on the same server 1.2 seconds later: six
  requests in under four seconds per click. The 2026 Overpass rules ask for at
  least 30 seconds after a 429 or 406 and ban applications that keep getting
  429s. The status is now read even when QGIS reports an error. A server that
  answers 429 (too many requests) rests for a minute, one that refuses (403
  or 406) for an hour, a busy one (5xx) for 45 seconds and one that does not
  answer or cannot be reached for two minutes; the rest doubles while the
  server keeps failing, up to 15 minutes (a refusal stays at an hour). A
  query that runs out of time on the server rests that server for 30 seconds,
  without doubling. Requests to one server are at least a second apart. The
  rests, and the server that answered last, are kept in the QGIS settings, so
  they hold across QGIS sessions.
- **Which server is asked first.** The servers are overpass-api.de and
  overpass.private.coffee, asked in that order until one has delivered. A run
  sends one light query, and overpass.private.coffee did not answer at all on
  2 and 4 November 2026, so leading with it made every first run wait 55
  seconds. After that, the server that delivered last is asked first, also
  after QGIS restarts, so when overpass-api.de is busy and
  overpass.private.coffee answers, the next run starts there.
  overpass.kumi.systems is no longer asked: it is the same machine as
  overpass.private.coffee, so failing over to it asked a busy server twice.
- **One request per server per run.** The plugin sends each server one
  request per run. After a dropped connection, QGIS 4 asks the same server
  once more, 5 seconds later; QGIS 3 does not, because Qt 5 already re-sends a
  dropped request by itself, up to three more times, so 1 to 4 requests can
  reach a server there. With every server dropping the connection, a run now
  costs at most 8 requests on QGIS 3.44 and 4 on QGIS 4.2; it cost 24 and 6.
- **Bounded queries.** Queries carry `[maxsize:134217728]` (128 MiB) and a
  `[timeout]` matched to QGIS's own network timeout, so a transfer ends within
  55 seconds with a plain message, and it stops at once when you cancel or
  when the answer passes 128 MiB. Before, QGIS cut every request at 60 seconds
  and reported it as an empty success, so the user read "non-JSON response (0
  bytes): Expecting value"; with every server hanging, the dialog showed one
  unchanged line for three minutes.
- **The plugin names itself.** Every request carries the `Referer`
  `https://github.com/YusufEminoglu/osm_3d_model`, because QGIS replaces a
  plugin's own User-Agent. On QGIS 4.2 and later the plugin's name and
  version are also added to the User-Agent; QGIS 3.44 cannot do that.
- **Only complete answers are stored.** An empty answer, or one carrying a
  server remark (a query that ran out of time or memory), is never stored. An
  empty answer used to be stored for a week, so the next run sent nothing and
  blamed the area.
- **One failure message that explains.** A failed download names every server
  asked and what each one answered, with advice that fits the cause: wait for
  a busy server, check the connection or proxy, or choose a smaller area only
  when the area is the problem. It used to keep the last three failures, drop
  the first server, repeat the last one, show raw Qt error text and always
  advise a smaller area.

### A more faithful model

- **Roof tags no longer make buildings too tall.** OSM `height` includes the
  roof, but the viewer added its own roof on top of it, and `roof:levels` were
  added to the wall floors. Now the roof rise is taken off OSM `height` for
  the walls, never leaving less than 2 m of wall. The rise is `roof:height`,
  else `roof:levels` × 3 m, else, for a pitched `roof:shape`, 3 m or 0.3 × the
  height when that is less. A building with `height` and no roof tags at all
  keeps its full height for the walls, and the viewer still draws its default
  roof on top.
- **Half levels round up.** A height from levels is levels × 3 m, and 2.5
  levels now count as 3 (9 m); 1.9.1 rounded them down to 2.
- **Raised parts.** `min_height` and `building:min_level` lift the walls off
  the ground, for building parts over passages, bridges between buildings and
  overhangs; they were ignored.
- **Where each height came from.** Every building carries `height`,
  `roof_height`, `min_height` and `height_source` (`height`, `levels` or
  `default`) in the GeoJSON and the GeoPackage, and the run summary counts the
  estimated ones.
- A multipolygon island inside a hole (an island in a pond inside a park) is
  kept; it was lost. Proposed, abandoned and demolished roads and roads in
  tunnels are no longer drawn as surface roads, nor streams in culverts, and
  open building ways are no longer closed into polygons.
- One absurd `building:levels` or `height` value no longer sinks the whole
  export: levels are kept between 1 and 200, heights between 1 and 1000 m, and
  a value that is not a finite number is ignored.

### Legible and honest

- The Run button is white on a darker brand colour, 5.0:1; it was white on
  #b8978a, 2.68:1. Under Night Mapping the maximum area value read at about
  1.5:1 and the Advanced toggle at 1.53:1. Run, the maximum area value, the
  Advanced toggle and the place search box now read at 4.5:1 or more under
  the default, Night Mapping and Blend of Gray themes and on a dark desktop.
  Run and Cancel sit below the scrolling part of the dialog, so Run stays in
  view in a 1366 × 728 work area with Advanced open.
- Plain words in the dialog: "map view" instead of "canvas extent", no
  "Overpass mirrors" or engine names, and the status line and the summary
  name the UTM zone instead of a bare EPSG code.
- Every image and video export carries the OpenStreetMap attribution in a
  corner: PNG, JPEG, WebP, the image in PDF, SVG and HTML, the clipboard copy
  and video. The PDF also prints it as text under the image, and the GLB
  stores it in its metadata. Before, only the SVG and HTML pages mentioned it.
- The local viewer server checks the Host header, so a web page cannot read
  your basemap or DEM through DNS rebinding, and it no longer lists folders.
  It never follows a link or junction out of the folder it serves, and Delete
  old runs touches only the run folders the plugin made.
  When all 20 ports are busy, the summary says the viewer could not start and
  that the model was saved, instead of an error box after a successful build.
- Bug reports reach GitHub issues: the plugin's tracker link pointed to a
  GitLab page that returned 404.
- The QGIS Plugins listing describes the exports as they are: PDF and SVG
  pages hold a rendered image of the view, not drawings. It adds the search
  words threejs, 3d viewer, 3d visualization, extrusion, glb and blender.

### Fixed

- A new run no longer fails with "WinError 5" when one of the previous run's
  layer files is open in QGIS: every run writes to a new folder.
- Documentation: the README describes the 1.9.0 dynamic facades, its links to
  the sibling plugins point to their own repositories, the Quick start no
  longer shows a personal path, and `docs/index.html` forwards to the hosted
  manual instead of a page that no longer exists.

### Tests

- Every QGIS suite runs offline against fake servers on 127.0.0.1 and opens no
  browser or file manager.
- New suites for the Overpass rules, OSM fidelity, the dialog and the run
  folders. Run against 1.9.1, they fail for the reasons they name; only the
  checks of behaviour 1.9.1 already had pass there.
- The resilience suite no longer asserts the 1.2-second retry after a 429 as
  correct, and no longer stubs away the real status handling. Against 1.9.1,
  six of seven deliberately harmful code changes passed both old suites.

## [1.9.1] - 2026-10-27

- Hub listing text rewritten; author Geophilo; university affiliation removed; documentation links use the standard geophilo.com pages (manual.html, guide/); manual HTML no longer ships in the plugin package.

## [1.9.0] - 2026-10-26

- No Turkish anywhere: the unused Turkish language pack is removed (the viewer is English only), and so are the Turkish attribute aliases and keyword matching (the export carries raw OSM tags). Code identifiers are English, the building info card is English (TAKS/KAKS/Nizam rows removed), and the exported layers now live in `web/data/layers/` (was `yerlesim`).
- Dynamic facades (new default, Style > Facades), shared with PlanX 3D City: building walls get facade coordinates in window bays and floors, with a whole number of bays per wall restarting at every corner, so windows are never cut by a corner and rows sit on the real floors. Six styles (Apartment, Mixed-use, Modern, Office, Heritage, Brick) draw windows, frames, sills, reveals, shutters, balconies, shopfronts with signs, entrances and lobby glazing in the shader over a plaster, render, brick, stone or concrete material; each building varies its proportions, balconies, doors and blinds, and at night a share of its windows is lit. The style comes from the OSM building category and height; a facade attribute still wins. New test `tests/facade_check.mjs`, run in CI.
- One material catalogue for facades, roofs and surfaces, shared with PlanX 3D City (`web/src/material_catalogue.js`, kept identical in both; a test checks it), English names only. Facades: Apartment, MixedUse, Modern, Office, Heritage, Brick and the new Villa, Industrial (loading doors with roll-up shutters, strip windows) and Civic (round-headed windows and entrances) are dynamic; ApartmentTextureA–F and ModernTextureA–B are photo facades laid out on each wall's window grid. Roofs: ClayTile, Slate, Shingle, MetalSeam, Copper, Lead, Gravel, Green, Solar. Surfaces: Asphalt, Cobblestone and ConcretePaver (roads and walks), GraniteSlab, ConcreteSlab and GrassPaver (walks), Grass, Gravel, Sand, Earth and Water (block grounds). Style > Facades is now `Auto by function` (homes wear the apartment photo facades, low homes villas, other buildings the dynamic style of their type) or `Function styles`. Older names in saved settings, themes and QGIS attributes still load as the entry chosen for them (for example ResidentialA → ApartmentTextureA, CurtainWall → Office, TurkishTile → ClayTile, PlazaGranite → GraniteSlab). The drawn procedural facades and the unused facade.webp, facade2.webp and roof.webp are removed. The curated looks use the new names.
- `CITATION.cff` gives the Zenodo concept DOI, which always resolves to the newest archived version, instead of the first archived version (2026-06-18), and carries the current version.

## [1.8.1] - 2026-10-20

- Scoped all 19 QGIS and Qt enum references (`QgsWkbTypes.GeometryType`, `QgsMapLayerProxyModel.Filter`, `QgsUnitTypes.RenderUnit`, `QgsTask.Flag`, `Qgis.MessageLevel`, `QgsBlockingNetworkRequest.ErrorCode`, `QgsVectorFileWriter.WriterError`) so the QGIS Hub static Qt6 checker reports zero warnings while preserving identical QGIS 3 and QGIS 4 runtime performance and behavior.
- Normalized ZIP archive entry permissions to `0644` (non-executable) for all shipped files.

## [1.8.0] - 2026-10-20

- Volumetric 3D building massing modes: added `Auto Smart Massing` (default), `Podium + tower`, `Stepped tower`, `Courtyard block`, `Cantilever / pilotis`, and `Penthouse crown` modes selectable globally and per building function in the Style dock.
- Expanded architectural facade and roof catalogue: added `UrbanF`, `CurtainWall`, `NordicTimber`, `HeritageStone`, `AnatolianBrick`, `IndustrialLoft`, and `BrutalistConcrete` procedural facades plus `CopperPatina`, `GravelBallast`, and `LeadMansard` roof textures.

## [1.7.2] - 2026-09-16

- Redesign plugin icon to high-end 3D tactile brand design with circular teal pedestal, zero margin, and refreshed documentation links.

## [1.7.1] - 2026-08-28

- Convert the last 3 legacy PNG facade textures (UrbanB/C/D) to WebP, matching every other texture in the set. 194 KB saved (215 KB to 21 KB) with no visible quality loss (mean pixel difference under 2%).

## [1.7.0] - 2026-08-21

### Added

- **A GitHub link in the viewer toolbar.** The exported city now carries a repo
  button, and the help overlay a "Star the plugin on GitHub" line, so anyone the
  city is shown to can find the project.
- **The hectare readout follows the map canvas.** Zooming, panning or changing
  the project CRS now updates the "Canvas extent · ≈ N ha" estimate live; it only
  refreshed when the dialog opened or a radio button changed, so it routinely
  described a view the user had already left. When the extent is larger than the
  Max study area it says so — "clipped to 150 ha — zoom in to keep it all" —
  rather than showing a figure the export will not honour.

### Changed

- **Residential and Urban walls now dominate every reseed.** The photo-based
  Residential A–F and Urban A–E facades are what an exported city is judged on,
  so every reseed — an asset theme, a colour theme, a shuffled look — draws three
  Residential walls for each Urban one, using all six residential facades before
  any repeats. The flat procedural walls (CivicStone, CampusGlass,
  MediterraneanStucco, CoastalWhite) stay in the Style dock's per-function
  dropdown and remain the fallback; they simply no longer win a reseed.
- **Walk mode pace and gait, after real use.** Walking is 1.8 m/s (6.5 km/h)
  rather than the 1.4 m/s textbook mean, which read as sluggish in the viewer,
  and Shift runs at 3.6 m/s. Head movement is roughly 40% smaller — 1.3 cm
  vertical and 0.9 cm lateral.

### Fixed

- **Overpass downloads now use QGIS's own network stack.** They went through
  Python's `urllib`, which bypasses every network setting QGIS holds: the proxy,
  the TLS configuration and the certificate store. Behind a corporate proxy or
  with a pinned TLS version that surfaced as `SSL: WRONG_VERSION_NUMBER` and
  looked like the OSM servers were down. Ported from the sibling OSM Quick 3D
  plugin, where the same fix landed in v0.50.0.
- **A dropped connection or a 5xx is retried once on the same mirror** before
  moving on, which converts a large share of transient Overpass failures into
  successes. A permanent failure (a bad URL, a malformed body) is not retried, so
  an error still surfaces promptly. The final message names the mirrors that were
  tried and why each failed, instead of reporting only the last one.
- New headless coverage for the mirror/retry decisions against a stubbed
  transport: a success stops the search, a transient failure retries once, a
  permanent one does not, every mirror is tried at most twice, an Overpass
  `remark` fails over instead of being trusted, cancellation is honoured before
  the first request, and the downloader cannot silently drift back to `urllib`.

## [1.6.0] - 2026-08-21

### Changed

- **Walk mode is now a body, not a camera.** Everything vertical derives from one
  new setting — the walker's stature, 1.85 m by default — using standard
  anthropometry: the eyes sit at 93.6% of stature (1.73 m), and 60% when
  crouched. Scene & Sun gains a **Walk mode** section with body height, walking
  pace, solid buildings and head movement, and the walk HUD shows the live eye
  height and speed so you can see you are standing in the model rather than
  flying through it.
- **Human pace.** The walker used to accelerate to 9.2 m/s — 33 km/h, a car in a
  city. Pace 1.0 is now 1.4 m/s (5.0 km/h), the mean adult walking speed; Shift
  is a 3.3 m/s jog and crouching halves it.
- **Buildings are solid.** You can no longer walk through walls. Each horizontal
  axis is resolved separately, so a wall is slid along rather than bringing you
  to a dead stop in a corner. The check can be turned off in the dock.
- **Gait.** The head rises and falls twice per stride and sways once, both scaled
  by how fast the body is actually travelling — so standing still is perfectly
  still. Total travel is 2.2 cm vertical and 1.6 cm lateral: a cue, never a
  camera shake.
- **Entering walk mode lands you where you were looking** instead of wherever the
  orbit camera happened to hover, which from a wide overview was often hundreds
  of metres outside the model. Walk mode also takes a 72° field of view and hands
  the orbit one back on exit.
- **The walker stays on the model.** You could previously walk off the edge of
  the base into empty space.
- The plugin icon's artwork is enlarged to fill the tile edge to edge; it was
  sitting small and low with the whole upper half of the tile empty, which is
  what you actually saw at toolbar size.

### Fixed

- **Walk speed depended on your frame rate.** Friction was applied as
  `1 - k·dt`, so the same key press covered noticeably different ground at 30 fps
  and at 144 fps — invisible on the machine it was written on.
- **The walker never reached the speed the code intended.** Acceleration was a
  constant force fighting friction, so velocity settled wherever the two happened
  to balance (1.077 m/s with the current tuning) and the speed clamp above it
  never applied once. Velocity now ramps toward the wanted pace and reaches it.
- Crouching changed the walking speed but not the eye height in the handler that
  set it on entry, so entering walk mode crouched put the eyes at the standing
  height.

## [1.5.0] - 2026-08-21

### Added

- **Looks: one-click randomize.** A new dice button in the viewer toolbar (or the
  `L` key) applies one of ten hand-tuned compositions — colour palette, road and
  ground textures, roof type and massing, time of day, weather and fog, chosen
  together so each look reads the way it was designed to. It is a curated draw,
  not a random one: shuffling picks from the ten and never hands back the look
  already on screen. Layer visibility is deliberately never touched, so a look
  cannot switch heavy layers back on behind you.
- **Look gallery.** A new dock lists all ten looks with a four-stop palette
  swatch and a one-line description, so a look can also be picked deliberately
  instead of shuffled. The active look stays highlighted and survives a reload.
  The ten: Editorial Dusk, Nordic Snowfall, Harbor Morning, Golden
  Mediterranean, Neon Rain, Anime Noon, Violet Dawn, Desert Noon, Cartoon
  Playground and Vintage Postcard.
- **Cinematic tour.** The play button (or `T`) flies a five-shot, 35-second
  choreography — establishing orbit, district sweep, descent, street level and a
  golden-hour rise — with the sun advancing from morning to dusk along the way.
  The shots are expressed as fractions of the model's own extent, so the same
  tour frames a four-hectare courtyard and a 300-hectare district. Point Export
  Studio's recorder at it for a finished clip. A HUD shows the shot, the clock
  and a progress bar; the tour hands the camera, the field of view and the time
  of day back exactly as it found them when it ends, and any click, scroll,
  `Esc` or second press of `T` stops it early.

### Fixed

- **Unreadable dashboard panel in dark mode.** The v0.8.0 design-token refactor
  themed the panel surface but never reached the dashboard's contents, which
  still carried the hardcoded light-mode colours they were written with — dark
  slate body text on a dark navy panel, white metric cards punched into it, and
  a light-grey Area Statistics block. Every one of those colours is now a theme
  token, so the panel is legible in both themes; the six metric tiles moved from
  a ragged four-column grid to an even three-by-two.
- **Fog stayed daylight blue after dark.** The scene fog colour was a fixed
  daytime value, so any night or dusk scene with real fog was washed out by a
  bright haze that hid the whole city. Fog now tracks the sun through night,
  dusk and day.
- **Switching colour theme in the viewer did nothing.** Theme colours were always
  read from the export manifest first, which is right on load — the theme chosen
  in QGIS must win — but meant a theme changed at runtime kept the exported
  theme's roads, base and greens. The manifest now wins only on load.
- **Per-function building styles could drift from the colour theme.** They persist
  under their own key, so reopening an export after the theme moved on could
  leave every building painted in the previous theme's colours and roofs. They
  are now reseeded when none of them matches the active theme any more, while
  deliberate per-function edits are kept.

## [1.2.5] - 2026-08-09

- Add OpenStreetMap, tile-service and Overpass API notices alongside the existing
  Three.js and geotiff.js licenses.
- Record OpenStreetMap attribution metadata directly on the optional basemap layer.

## [1.2.4] - 2026-08-07

- Added online user manual link (https://yusufeminoglu.github.io/osm_3d_model/) and GitHub repository star call-to-action.

## [1.2.3] - 2026-08-07

- Expand reference manual 3x with theory, math, 10 DOI refs

## [1.2.2] - 2026-08-07

- Add floating Save as PDF button to reference manual

## [1.2.1] - 2026-08-07

- Add comprehensive academic reference manual

## [1.2.0] - 2026-07-24

- **Add OSM basemap to the map**: one click in the Study area card puts the live
  OpenStreetMap tile layer at the bottom of the layer tree, so an empty project
  can be navigated and framed before exporting. Clicking again reuses the layer
  instead of stacking copies, and when no basemap underlay has been chosen the
  same layer is offered to the 3D export as the ground texture.
- Fixed unreadable dialog text under QGIS 4 / Qt 6: the light card design relied
  on the inherited application palette for check-box, spin-box and label
  foregrounds, which could be light-on-light — so "Open the 3D viewer
  automatically after export" and the "Max study area" value were invisible.
  The dialog now pins its own light palette instead of inheriting one.
- Fixed the overlapping dialog under QGIS 4 when Advanced was opened: QGIS 4
  needs more height than QGIS 3 for the same content, and once the window hit
  the screen ceiling the layout compressed the cards into one another. The body
  now scrolls, so every control keeps its full size at any window height, and
  the window resizes itself to the content when Advanced opens or closes.
- The run button now shows the ampersand in "Create OSM layers & export 3D
  viewer" instead of swallowing it as a keyboard mnemonic.

## [1.1.3] - 2026-07-14

- Security and packaging hardening: resolved every remaining Bandit warning in
  the source code and removed the local scan-skip file, so the local security
  scan and the QGIS Plugin Hub scan now match with no configuration divergence.
- Replaced `try/except/pass` blocks with `contextlib.suppress`, swapped the
  tree-scatter random generator for a self-contained deterministic PRNG (keeping
  the "same area produces the same city" guarantee), and now open the exported
  data folder via the cross-platform Qt desktop service instead of a
  Windows-only shell call.

## [1.1.2] - 2026-07-12

- Keep viewer lighting stable during idle by removing activity-dependent SSAO, making it opt-in, and migrating saved settings.

## [1.1.1] - 2026-07-11

- Fix QGIS 4 export startup by resolving the QEventLoop input-exclusion flag through the PyQt5/PyQt6-compatible enum path.

## [1.1.0] - 2026-07-11

- Advanced Export Studio with high-resolution image, PDF, SVG, HTML and live video export; Pyramid roof fixes; Editorial Paper native QGIS styling; performance and security hardening.

### Release highlights

- Replaced the one-click screenshot tool with an advanced Export Studio. The web
  viewer now exports clean high-resolution PNG, JPEG, and WebP images; embedded
  SVG and self-contained HTML snapshots; A4 PDF presentation pages; and clipboard
  PNGs. Output presets cover the current viewport through 4K, with custom bounded
  dimensions and lossy-format quality controls.
- Added live canvas recording with runtime-detected WebM/MP4 codecs, selectable
  30/60 fps and bitrate, an elapsed-time indicator, and safe finalization. The
  exported media contains only the 3D scene, while camera movement, walk mode,
  traffic, weather, and solar animation continue live during recording.
- Split binary/document export assembly into a small tested module. CI now checks
  PDF xref offsets, safe SVG/HTML escaping, file-name sanitization, viewer syntax,
  and dead JavaScript declarations.
- Fixed the Pyramid roof option so the global Style-dock selection is applied to
  every building function instead of being silently replaced by automatic
  Flat/Gable roofs. Closed footprint rings are cleaned before meshing, concave
  buildings get a guaranteed interior apex, and OSM pyramidal/hipped/gabled/
  skillion aliases plus roof height tags are preserved and understood.
- Native QGIS output now arrives as a polished planning map based on the sibling
  OSM Quick 3D renderer: buildings and ground areas are categorized by function,
  roads are categorized by hierarchy with metric widths, water/trees/furniture
  have coordinated symbols, and the study-area base is correctly drawn last.
- Added Editorial Paper (warm/elegant) as the shared default map and web theme.
- Moved Overpass HTTP/cache work to a cancellable QGIS background task, keeping the
  dialog and QGIS interface responsive while public mirrors answer or time out.
- Hardened OSM ingestion: invalid/partial Overpass responses are never cached,
  cache writes are atomic, split or reversed relation members are stitched into
  valid rings, public-transport platforms are included, and roof levels augment
  both tagged and inferred building heights.
- Bounded exact-polygon requests by their real Overpass bounding box and reject
  circles that cannot fit inside the selected area instead of expanding them past
  the user's selection.
- Made GeoJSON, manifest, DEM, and basemap publication transactional; a failed run
  preserves the last working viewer data, stale optional rasters are removed, and
  DEM exports use a browser-sized compressed resolution.
- Repeated runs now replace one plugin-owned QGIS layer group rather than
  accumulating duplicate layers.
- Fixed the five reported Flake8 W503 findings and added repository CI for Python
  compilation, Flake8, Bandit medium/high findings, and viewer syntax.
- Reduced viewer GPU/CPU load with shared road, pedestrian, and vehicle resources,
  bounded traffic populations, debounced scene rebuilds, complete recursive GPU
  disposal, correctly resized post-processing, and screenshot capture without
  preserveDrawingBuffer.
- Fixed stale/misreported DEM loading, manifest/UI HTML escaping, local-server
  wildcard CORS exposure, and runtime version drift across metadata, manifests,
  User-Agent, and citation data.
- Replaced nine large PNG textures with visually equivalent full-resolution WebP
  assets (about 8.4 MB down to 1.5 MB) and removed unused game, legacy recorder, tour,
  tumulus/mosque renderers, legacy renderer, dummy GeoJSON, SVG, and vendor code.
  Model Studio no longer requests nonexistent bundled GLB files; uploaded custom
  tree and furniture models retain their procedural fallbacks.

## [1.0.1] - 2026-06-18

- docs: add CITATION.cff for Zenodo DOI integration

## [1.0.0] - 2026-06-12

- **Verified 1.0:** the complete pipeline — Overpass fetch with mirror fallback and disk cache, OSM parsing (buildings including multipolygon relations with holes, every road class, cycleways, pedestrian streets vs plaza areas, car parks, water areas and waterway ribbons, greens with deterministic tree scatter, street furniture nodes), all four boundary shapes with the area clamp, GeoJSON export, the viewer manifest, optional DEM warp, optional basemap render and the local viewer server — now runs end-to-end in a **real headless QGIS** on both QGIS 3.44 LTR and QGIS 4.0 as part of the release process (106 checks per version), alongside a GUI check of the dialog (17 checks per version) and headless-Chrome renders of the exported city (fresh profile, returning user with saved settings, and a themed export).
- **Faster clipping of dense areas:** the study boundary is GEOS-prepared once before the thousands of per-feature intersects/contains tests, so downloading large, feature-rich areas spends visibly less time clipping; tree scattering inside parks and forests uses the same prepared containment test.
- **Clip robustness:** when a feature only grazes the study boundary the intersection can come back as a mixed geometry collection carrying degenerate point/line slivers; only the parts matching the layer's geometry type are now kept, so no invisible degenerate features reach the export or the viewer.
- **Clearer Overpass errors:** when Overpass answers with zero elements but reports a server-side problem (query timeout, memory limit) in its `remark` field, the error message now includes that remark instead of only suggesting a different area.


## [0.18.0] - 2026-06-06

- **Five stylised look themes (final stable release):** the dialog's "Web theme" picker (and the viewer's `COLOR_THEMES` / builder's `_THEMES`) gain five playful palettes beside the five calm ones — **Anime** (bright cel-shaded pastels, light/coastal asset theme, ceramic roofs), **Cartoon** (bold primary buildings on dark roads, terracotta tile), **Pixar** (warm, friendly creams and oranges, Mediterranean assets, clay roofs), **Futuristic City** (dark neon base + cyan/violet glass towers, Dense-Urban assets, solar roofs) and **Classic Era** (vintage sepia stone, Civic-Heritage assets, terracotta tile). Each leans on the light, tintable procedural facades (so the building colour reads through the facade×colour multiply blend) and, like every theme, recolours the **3D content only** — buildings, roads, base/island, greens and roofs — never the viewer toolbar or panels. No schema bump (themes are export-driven; returning users keep their saved theme). This is the **final planned feature release**; the plugin is now considered stable.

## [0.17.0] - 2026-06-06

- **Per-building colour variation:** every building of a given function used to be drawn in the *exact* same shade, which reads as one flat artificial mass. Each building now gets a small (±7% HSL-lightness) variation, `jitterBuildingColor`, seeded by its own footprint centroid — so it is **deterministic** (the same area always looks identical, cache-safe), preserves hue & saturation (the active **web theme** still reads), and is **free** (wall materials are already created per building, so no extra draw calls or frame-rate cost). A block of housing or offices now reads as many individual buildings.

## [0.16.0] - 2026-06-06

- **Pedestrian squares & plazas:** pedestrian/footway *areas* (`highway=pedestrian`/`footway` with `area=yes`), town squares (`place=square`) and marketplaces are now drawn as flat paved **stone** ground (a new `pedestrian` block style, lighter than the asphalt of car parks). Previously a pedestrian area fell through to the road branch and was drawn as a thin **ring tracing its outline** instead of a filled square — a real correctness fix, not just new coverage. An ordinary `highway=pedestrian` way *without* `area=yes` is a pedestrian street and still renders as a road. Verified by the node `defaultBlockCategoryStyle` harness (pedestrian/plaza/square/marketplace → stone, never green or a road) and the qgis-stubbed routing test (a pedestrian *area* → blocks, a pedestrian *street* → roads).

## [0.15.0] - 2026-06-05

- **Car parks:** OSM `amenity=parking` areas are now downloaded and drawn as flat paved asphalt-grey ground (a new `parking` block style), a common part of real cities that was previously absent. They join the blocks layer as `landuse=parking`; the viewer checks `PARKING` **before** the green `PARK` rule (since `"PARKING".includes("PARK")`) so a car park never renders as a green park.
- **More complete green cover:** added orchards, vineyards, farmland, allotments, village greens, greenfield, grassland, heath, nature reserves, golf courses and commons to the download and to the viewer's green block styling, so mixed and edge-of-town areas read correctly instead of being skipped or coloured arbitrarily. Orchards, nature reserves and village greens are also tree-bearing, so they get scattered trees (v0.14.0). Verified with a node harness that evaluates the real `defaultBlockCategoryStyle` (parking → grey, all new types → green) plus the qgis-stubbed routing/scatter test.

## [0.14.0] - 2026-06-05

- **Planted parks, woods and forests:** wooded green areas (`leisure=park`/`garden`, `landuse=forest`/`grass`/`meadow`/`recreation_ground`/`cemetery`, `natural=wood`/`scrub`) are now planted with procedural trees scattered inside each polygon, at a density that suits the type (dense in forests, sparse on grass). OpenStreetMap usually maps these as plain areas with no individual tree points, so they used to render as flat green patches; they now read as genuinely wooded. The scatter is **globally capped** (≤500 trees) and **deterministic** (seeded by each polygon's footprint with a stable, process-independent integer — not Python's per-process string `hash`), so a re-run or a cache hit produces an identical city. Trees render through the existing instanced tree layer, so there is no viewer change and no measurable frame-rate cost.

## [0.13.0] - 2026-06-05

- **Water areas (new):** lakes, ponds, reservoirs, river polygons (riverbanks) and bays — OSM `natural=water`, `waterway=riverbank`, `landuse=reservoir`/`basin` — are now downloaded and drawn as flat blue water surfaces, clipped to the study boundary. They join the greens/blocks layer normalized to `natural=water`, which the viewer already styles as water, so no viewer change was needed. Previously only **linear** waterways (streams, narrow rivers) were shown, so any river, lake or coastline mapped as an *area* — the common case — was silently dropped.
- Fixed the export result message showing `r=None m` for rectangle and polygon boundaries; it now reports the footprint size, and water areas are folded into the waterways total in both the QGIS message bar and the dialog summary.

## [0.12.3] - 2026-06-05

- **New plugin icon:** the toolbar and Plugin Manager icon is now a crisp 256×256 PNG (an isometric flat-roofed 3D city on the salmon tile) that renders reliably in QGIS, replacing the SVG that could appear blank in some builds. The references in `metadata.txt`, `main_plugin.py` and `dialog.py` now point at `icons/icon.png` (regenerated by `scratch/make_osm_3d_model_icon.ps1`).

## [0.12.2] - 2026-06-05

- **Smarter roof shapes:** buildings no longer default to a pyramid roof on every block. House-like OSM building types (`house`, `detached`, `terrace`, `bungalow`, …) up to 3 levels get a pitched **gable** roof; everything else (apartments, commercial, industrial, civic, large blocks) gets a **flat** roof, which reads far more like a real city. An explicit OSM `roof_shape` tag, or a per-function roof shape set in the Style dock, still wins.

## [0.12.1] - 2026-06-05

- **Road widths by class:** roads are now drawn at a width matched to their OSM `highway` class (motorway/trunk/primary wide → service/track/footway narrow) instead of a flat 8 m on every road. The "Road width" control acts as a global multiplier (8 m = 1.0×). Roads with an explicit OSM `width` tag now use that real carriageway width (it was previously ignored because the manifest had no `road_width_field` mapping). Pedestrians follow the sidewalk edge of the actual road they walk along, so they no longer float on wide roads or stand in the carriageway on narrow ones.

## [0.12.0] - 2026-06-05

- **OSM download cache (new):** Overpass responses are cached on disk for a week, keyed by the exact area query. Re-running the same area — or just nudging a shape/theme option — reuses the cached data and skips the network entirely, which dodges the public Overpass API's frequent HTTP-429 rate limiting. A new "Clear OSM download cache" button in the dialog's Advanced section forces a fresh fetch.
- **Relation (multipolygon) coverage:** buildings, parks, forests and other green areas mapped as OSM *relations* are now imported. Previously only simple closed ways were read, so large building complexes with inner courtyards and relation-mapped parks/woods were silently dropped.

## [0.11.3] - 2026-06-04

- Reduced the model base buffer from 10 m to 5 m: the base/island now extends 5 m beyond the study boundary (was 10 m), for a tighter platform margin around the city.

## [0.11.2] - 2026-06-03

- Fixed traffic, cyclists and pedestrians moving too slowly (almost stopped) on some machines: their motion was tied to the frame rate, so it slowed whenever the frame rate dipped. Movement is now frame-rate-independent (calibrated to 60 fps), so speed stays consistent. The kerb sidewalks also no longer cast shadows (a flat ground strip casts none anyway), which restores some frame rate.

## [0.11.1] - 2026-06-03

- Sidewalk width now scales with the OSM road class, clamped to a realistic 0.5–2.5 m: wide along primary/secondary/pedestrian streets, narrow along service ways and paths (was a fixed 1.6 m on every road).

## [0.11.0] - 2026-06-03

- **Sidewalks on both sides:** procedural sidewalks are now raised kerbs with a curb face on both sides of every road, and use a double-sided material so a road's geometry winding can no longer cull the sidewalk on one side (the cause of sidewalks appearing on only one side). They are a touch wider and lighter for clarity.
- **Basemap underlay (new):** pick a basemap layer — raster, XYZ/satellite tiles, or vector — in the dialog's Advanced section and the plugin renders it to an image draped under the city, clipped to the study boundary.
- **New "Basemap & Texture" viewer panel:** style the basemap live — opacity, blend mode (Normal, Multiply, Screen, Add, Difference), brightness, contrast, saturation, tint, drape height, and whether it catches building shadows.

## [0.10.2] - 2026-06-03

- **Hotfix:** the browser viewer crashed with `persisted is not defined` and stayed stuck on an empty "Waiting for project metadata" scene for anyone whose browser had saved viewer settings from a previous session (most returning users). The colour-theme code added in 0.10.0 referenced a `persisted` variable that was scoped to a `try` block; it is now function-scoped, so the manifest theme applies without crashing. A first-time browser (empty localStorage) was unaffected, which is why automated testing — always run on a fresh profile — missed it.

## [0.10.1] - 2026-06-03

- Themes now read on the **buildings**, not just the base and roads: each non-default theme uses a set of light, tintable facades (limestone, stucco, glass, off-white) so the building colour palette shows through, and the building tints are a touch more saturated. The default **Plugin tones** theme is unchanged.

## [0.10.0] - 2026-06-03

- New **Web theme** option in the dialog sets the colour palette of the exported 3D city: Plugin tones (salmon & grey, default), Tinted gray + teal, Teal + salmon, Light purple + soft black, or Warm sand + slate.
- Themes recolour the city **content only** — buildings, roads, the base/island and its skirt, greens, and the roof texture — and never the viewer's toolbar or panels.
- The chosen theme is written into the export and applied automatically when the viewer opens. Re-opening the same export keeps any manual colour tweaks made in the Style dock; choosing a new theme in QGIS overrides them.
- The viewer building palette (`getSemanticColor`) and base/road/green colours are now driven by `COLOR_THEMES` (viewer) / `_THEMES` (builder); the default theme reproduces the previous muted greys exactly.
- Bumped the settings schema to 12 and the asset cache-bust to `osm0.10.0`; synced metadata, viewer manifest, sample manifest, and Overpass User-Agent to 0.10.0.

## [0.9.0] - 2026-06-03

- New **Boundary shape** option in the dialog: inscribed circle (default), rounded rectangle, rectangle (extent), or the exact selected polygon. The viewer renders any of them — previous exports always used the inscribed circle.
- The model base still extends 10 m beyond the boundary, now with softly rounded corners on every shape, so a plain rectangle reads as a gently rounded presentation platform.
- Rectangle and polygon boundaries are area-clamped about their centre, keeping the OSM request within the maximum study area like the circle.
- The chosen shape is remembered between runs and shown in the live area estimate and the last-run summary.
- Internal cleanup: removed the unused `connect_roads` snap-and-dissolve helper; renamed the circle-specific export internals (`download_osm_for_area`, `compute_study_area`) to be shape-agnostic; synced the viewer manifest and Overpass User-Agent to 0.9.0.

## [0.8.2] - 2026-06-02

- Restored the six apartment/residential facade textures (renamed from the old region-specific set) and made them the default building facade, kept with the grey massing colours.
- Roads are now used as raw OpenStreetMap geometry; removed the snap+dissolve `connect_roads` step (it fragmented geometry without improving the network).
- Model base buffer around the study circle: 20 m → 10 m.
- Changed the dashboard toggle button icon (☰ → ▦).

## [0.8.1] - 2026-06-02

- Fixed the QGIS Plugin Hub upload error caused by a literal `%` in the changelog (ConfigParser interpolation); reworded so metadata parses.
- Roads exported as MultiLineString (post dissolve) now render full procedural carriageways and sidewalks on **both** sides — the viewer previously skipped any non-LineString road.
- Default building colours switched to muted greys/slates (European / North-American massing); default facades and roofs lead with stone/glass/charcoal instead of terracotta brick.
- Roof texture options renamed to systematic, descriptive labels (e.g. "Slate tile", "Standing-seam metal") instead of RoofA/RoofB; internal keys unchanged.
- Cyclists ride automatically whenever a bike-lane layer exists.
- Procedural building setback now defaults to 0.
- Trucks ~1% and buses ~2% of traffic; the rest are city cars/vans.
- Removed the redundant top-level "Block color" control (covered by Block Categories).

## [0.8.0] - 2026-06-02

- Elite viewer toolbar: the floating circular buttons (absolutely positioned, which left dead gaps where the language and advanced buttons used to be) are now a single self-packing glass tray with even spacing and hairline separators grouping dashboard / docks / walk / tools.
- Dock toggle buttons now show an active state, so the toolbar highlights which panel (Layers, Style, Scene, Model Studio) is currently open.
- Removed the stale "Switch language (TR/EN)" entry from the Help & shortcuts overlay, since the viewer has been English-only since 0.7.0.

## [0.7.0] - 2026-06-02

- 100% OpenStreetMap schema; procedural roads/sidewalks/bike lanes; pedestrian-vehicle separation; +20m model base; English-only simplified viewer (Urban Controls and tumulus removed); ~5MB lighter assets

## [0.6.0] - 2026-06-02

- Water (rivers/streams/canals), street furniture (stops/benches/lamps/bins) and function-aware default building heights; sample city showcases them

## [0.5.0] - 2026-06-01

- Dissolved roads with clean intersections (round joins, flat caps); crosswalks and lane markings removed; sidewalks both sides

All notable changes to this plugin are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning: [SemVer](https://semver.org/).

## [0.4.0] - 2026-06-01

- Connected road network (snap+dissolve), calmer default traffic (~1/5), MIT LICENSE, Qt6-safe enums, stable release
