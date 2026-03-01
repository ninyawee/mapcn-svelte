# panteecn — Rewrite Brief

## What

Rewrite mapcn-svelte as **panteecn** — a shadcn/ui-style copy-paste map component registry for SvelteKit, built on top of `svelte-maplibre-gl` as its foundation layer.

## Why

A comparative review of mapcn-svelte against its two reference projects revealed:

- **vs mapcn-react (original):** Full component parity achieved, but 2 bugs found (cluster style updates broken, route flash on mount) and no external map access pattern.
- **vs svelte-maplibre-gl (MIERUNE):** Significant gaps — 11 preset components vs 50+ composable primitives. Multiple Svelte 5 anti-patterns: `$state()` on MapLibre objects (should be `$state.raw()`), no `$state.snapshot()`, string-keyed context, 100ms timeout hacks for style loading.

Building on svelte-maplibre-gl eliminates all these issues at the foundation level and gives users escape hatches to the full MapLibre API.

## Architecture

```
svelte-maplibre-gl  (npm dependency — primitives, lifecycle, reactivity)
       └── panteecn  (shadcn registry — styled presets, Tailwind + shadcn aesthetic)
```

### Component Mapping (old → new foundation)

| panteecn component | Built from (svelte-maplibre-gl) |
|---|---|
| `Map` | `<MapLibre>` wrapper + theme switching + styled container |
| `MapMarker` | `<Marker>` + draggable + styled content |
| `MarkerContent` | `<Marker>` children snippet |
| `MarkerPopup` | `<Marker>` + `<Popup>` composition |
| `MarkerTooltip` | `<Marker>` + hover-triggered `<Popup>` |
| `MarkerLabel` | `<Marker>` + styled label div |
| `MapControls` | `<NavigationControl>` + `<GeolocateControl>` + `<FullScreenControl>` + styled wrapper |
| `MapPopup` | `<Popup>` + styled container |
| `MapRoute` | `<GeoJSONSource>` + `<LineLayer>` with paint transitions |
| `MapClusterLayer` | `<GeoJSONSource cluster>` + `<CircleLayer>` + `<SymbolLayer>` composition |

### New capabilities unlocked (users get for free via svelte-maplibre-gl)

- All source types (Vector, Raster, RasterDEM, Image, Video, Canvas)
- All layer types (Fill, Line, Circle, Symbol, Heatmap, FillExtrusion, Raster, Hillshade, etc.)
- Terrain, Sky, Light, Projection, Globe
- Feature queries (QueryRenderedFeatures, QuerySourceFeatures)
- `bind:map`, `bind:center`, `bind:zoom` two-way binding
- Protocol registration (PMTiles, etc.)

## Repo Structure

```
panteecn/
├── src/
│   └── lib/
│       └── registry/
│           └── blocks/
│               └── map/
│                   ├── Map.svelte              # team 1
│                   ├── MapMarker.svelte         # team 2
│                   ├── MarkerContent.svelte     # team 2
│                   ├── MarkerPopup.svelte       # team 3
│                   ├── MarkerTooltip.svelte     # team 3
│                   ├── MarkerLabel.svelte       # team 2
│                   ├── MapControls.svelte       # team 4
│                   ├── MapPopup.svelte          # team 3
│                   ├── MapRoute.svelte          # team 5
│                   ├── MapClusterLayer.svelte   # team 6
│                   └── index.ts
├── src/routes/                                  # docs site
│   ├── (home)/                                  # team 7
│   └── docs/                                    # team 8
└── package.json                                 # svelte-maplibre-gl as dependency
```

## Work Split — 8 Teams

### Team 1: Map Core
- Rewrite `Map.svelte` as thin wrapper around `<MapLibre>`
- Theme switching (dark/light style URLs)
- Loading state, styled container
- Expose `bind:map`, `bind:center`, `bind:zoom` passthrough
- Context bridge: panteecn context wrapping svelte-maplibre-gl context

### Team 2: Markers
- Rewrite `MapMarker.svelte` on `<Marker>`
- Rewrite `MarkerContent.svelte` using Marker children snippet
- Rewrite `MarkerLabel.svelte` as styled label
- Draggable support, click/hover events

### Team 3: Popups & Tooltips
- Rewrite `MarkerPopup.svelte` using `<Marker>` + `<Popup>` composition
- Rewrite `MarkerTooltip.svelte` as hover-triggered popup
- Rewrite `MapPopup.svelte` as standalone positioned popup
- Styled containers with shadcn aesthetic

### Team 4: Controls
- Rewrite `MapControls.svelte` using native control components
- `<NavigationControl>`, `<GeolocateControl>`, `<FullScreenControl>`
- Keep the custom styled UI overlay option
- onlocate callback support

### Team 5: Routes
- Rewrite `MapRoute.svelte` using `<GeoJSONSource>` + `<LineLayer>`
- Paint transitions (color, width, opacity) via LineLayer props
- Fix: initialize with correct values (no gray flash)
- Z-ordering for selected routes

### Team 6: Clusters
- Rewrite `MapClusterLayer.svelte` using `<GeoJSONSource cluster>` + layers
- `<CircleLayer>` for cluster circles + `<SymbolLayer>` for counts + `<CircleLayer>` for points
- Fix: reactive style updates (colors, thresholds, radius)
- Click events for clusters and individual points

### Team 7: Home Page
- Port all 7 home page examples to use new components
- Hero, header, footer, examples grid
- Ensure visual parity with current site

### Team 8: Docs Site
- Port all 9 docs pages
- Port all 14 docs examples to use new components
- Update installation instructions (add svelte-maplibre-gl as peer/dependency)
- Update API reference for new prop passthrough patterns
- Add "Escape Hatch" docs section showing how to use svelte-maplibre-gl primitives directly

## Dependencies

```
Teams 2-6 depend on Team 1 (Map Core must be done first)
Teams 7-8 depend on Teams 2-6 (docs/examples need working components)
```

## Constraints

- Maintain shadcn-svelte registry compatibility (`shadcn-svelte registry build`)
- Keep the copy-paste model — users should NOT need to install svelte-maplibre-gl separately (it should be listed as a registry dependency)
- Preserve existing API surface — prop names, event names, slot patterns should stay the same where possible
- Svelte 5 only, SvelteKit, Tailwind v4, TypeScript strict

## Success Criteria

- All 11 components rewritten on svelte-maplibre-gl foundation
- Both bugs fixed (cluster updates, route flash)
- All Svelte 5 anti-patterns eliminated (inherits from svelte-maplibre-gl)
- All docs examples working
- Registry builds successfully
- `bind:map` works for external map access (new feature)
