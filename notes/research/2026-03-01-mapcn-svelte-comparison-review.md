# mapcn-svelte Comparison Review

Compared against:
1. [AnmolSaini16/mapcn](https://github.com/AnmolSaini16/mapcn) — the original React version
2. [MIERUNE/svelte-maplibre-gl](https://github.com/MIERUNE/svelte-maplibre-gl) — established Svelte MapLibre library

## Executive Summary

**mapcn-svelte is a faithful, high-quality Svelte 5 port of the React original.** All 11 components, 7 home page examples, 14 docs examples, and 9 docs pages are ported with idiomatic Svelte naming conventions. The architecture is improved — splitting React's monolithic 1500-line file into 11 focused files.

However, comparison with svelte-maplibre-gl reveals **significant gaps in component coverage and Svelte 5 best practices**. svelte-maplibre-gl offers 50+ composable primitives vs mapcn-svelte's 11 opinionated presets. Several Svelte 5 patterns (raw state, snapshots, typed context, bindable props) are used better by svelte-maplibre-gl.

Two bugs were found in the Svelte port.

---

## Bugs Found

### 1. MapClusterLayer style update bug (HIGH)

**File:** `src/lib/registry/blocks/map/MapClusterLayer.svelte` ~line 168

The `prev` reference comparison always evaluates to `false` because `prev` is assigned the current `styleProps` object — same reference. Cluster color/threshold/radius changes may not trigger layer style updates.

```svelte
$effect(() => {
    const prev = styleProps; // BUG: prev === styleProps (same reactive reference)
    const colorsChanged = prev.clusterColors !== clusterColors; // always false
```

**Fix:** Track previous values with a separate `$state` variable updated at end of effect, or use `$state.snapshot()` comparison.

### 2. MapRoute gray flash on mount (LOW)

**File:** `src/lib/registry/blocks/map/MapRoute.svelte` ~line 75

Route layer always initializes with gray/unselected paint values (`#94a3b8`, width 5, opacity 0.6), then a separate `$effect` applies the actual props. This causes a brief flash of gray even for the initially-selected route. React initializes directly with correct values.

---

## Comparison 1: mapcn-svelte vs mapcn-react

### Component Parity: FULL

All 11 components present: `Map`, `MapMarker`, `MarkerContent`, `MarkerPopup`, `MarkerTooltip`, `MarkerLabel`, `MapControls`, `MapPopup`, `MapRoute`, `MapClusterLayer`, plus `useMap` hook.

### API Design: Idiomatic

| Feature | React | Svelte |
|---|---|---|
| Event callbacks | `onViewportChange`, `onClick` | `onviewportchange`, `onclick` |
| Map access | `useMap()` hook + `ref` | `useMap()` hook only |
| Context shape | `{ map, isLoaded }` | `{ map, isLoaded, isStyleReady }` |

### Key Differences

| Area | React | Svelte | Notes |
|---|---|---|---|
| External map access | `ref` + `MapRef` type | No equivalent | Svelte consumers must use context inside Map children |
| Style readiness | Merged into `isLoaded` | Separate `isStyleReady` | Svelte more granular |
| Route transitions | None | GL paint transitions + z-ordering | Svelte adds smooth animation |
| Theme | `next-themes` | Custom Svelte store | Different ecosystems |
| UI library | Radix UI + cmdk | bits-ui | Correct Svelte equivalents |
| Architecture | Single 1500-line file | 11 separate files | Svelte is cleaner |

### Docs & Examples: FULL

All 9 docs pages and all examples ported. "Using a Ref" replaced with "Using Context" — correct adaptation.

---

## Comparison 2: mapcn-svelte vs svelte-maplibre-gl

### Design Philosophy

| | mapcn-svelte | svelte-maplibre-gl |
|---|---|---|
| Distribution | Copy-paste registry (shadcn style) | npm package |
| Approach | Opinionated presets with Tailwind styling | Composable primitives, no styling |
| Target | Quick beautiful maps with shadcn aesthetic | Full MapLibre API coverage |

### Component Coverage Gap

| Category | mapcn-svelte | svelte-maplibre-gl |
|---|---|---|
| Map core | 1 (Map) | 8 (Map, Sky, Light, Projection, Terrain, Image, Sprite, Protocol) |
| Sources | 0 (embedded in higher-level components) | 8 (GeoJSON, VectorTile, Raster, RasterDEM, Image, Video, Canvas, Raw) |
| Layers | 0 (embedded) | 12 (Fill, Line, Circle, FillExtrusion, Symbol, Heatmap, Raster, Hillshade, ColorRelief, Background, Raw, Custom) |
| Controls | 1 (custom UI) | 10 (Navigation, Geolocate, Attribution, FullScreen, Terrain, Scale, Logo, Globe, Custom, Hash) |
| Markers/Popups | 6 | 2 |
| Cluster | 1 (preset) | Composable via GeoJSONSource + layers |
| Routes | 1 (preset) | Composable via GeoJSONSource + LineLayer |
| Feature queries | 0 | 2 (QueryRenderedFeatures, QuerySourceFeatures) |
| **Total** | **11** | **50+** |

### Svelte 5 Patterns

| Pattern | mapcn-svelte | svelte-maplibre-gl | Recommendation |
|---|---|---|---|
| MapLibre object state | `$state(null)` | `$state.raw(null)` | Use `$state.raw()` — MapLibre objects shouldn't be proxied |
| Passing to imperative API | Direct pass | `$state.snapshot()` | Use snapshots to prevent proxy leakage |
| Context | String-keyed, inline types | Symbol-keyed, typed classes with error boundaries | Adopt typed context classes |
| Children props | No args | `{@render children?.(map)}` | Pass map instance via snippet |
| Viewport binding | Manual controlled/uncontrolled | `$bindable()` two-way binding | Use `$bindable` |
| First-run detection | Ad-hoc boolean flags | Consistent `firstRun` sentinel | Standardize pattern |
| Event cleanup | Manual `on`/`off` | `resetEventListener()` utility | Extract shared utility |
| Style change handling | `styledata` + 100ms timeout | `transformStyle` + `waitForStyleLoaded` queue | Adopt transformStyle |

### Architecture: Presets vs Primitives

mapcn-svelte bundles source + layers into preset components (`MapClusterLayer` = 1 GeoJSON source + 3 layers + events in 296 lines). svelte-maplibre-gl decomposes into composable primitives where `GeoJSONSource` > `CircleLayer` + `SymbolLayer` stack naturally.

Both approaches are valid for different use cases. mapcn-svelte's preset approach is faster for common patterns; svelte-maplibre-gl's primitives are more flexible for custom use cases.

---

## Priority Recommendations

### P0 — Bugs to Fix

1. **Fix MapClusterLayer style update detection** — cluster color/threshold changes are silently ignored
2. **Fix MapRoute initial paint flash** — initialize with actual prop values, not hardcoded gray

### P1 — Svelte 5 Best Practices

3. **Use `$state.raw()` for MapLibre Map/Marker/Popup instances** — prevents proxy wrapping of non-POJO objects
4. **Use `$state.snapshot()` when passing reactive state to MapLibre API calls** — prevents proxy leakage
5. **Replace string-keyed context with typed context module** — export `getMapContext()` / `getMarkerContext()` functions returning typed classes; eliminates type duplication at every callsite
6. **Replace 100ms style timeout with `transformStyle` + queue pattern** — race-condition-free style changes

### P2 — API Improvements

7. **Add `$bindable()` viewport props** — enable `<Map bind:center bind:zoom>` two-way binding
8. **Pass map instance into children snippet** — `{@render children?.(map)}` for simple access without context
9. **Extract `resetEventListener()` utility** — DRY up event `$effect` cleanup across components
10. **Adopt `firstRun` sentinel pattern** — replace ad-hoc boolean flags with consistent skip-first-run helper

### P3 — Coverage Expansion (Future)

11. **Add composable source/layer primitives** alongside existing presets — users who outgrow presets can compose freely
12. **Add native MapLibre control wrappers** — thin `NavigationControl`, `ScaleControl`, etc. as alternatives to the custom UI control
13. **Add feature query utilities** — `QueryRenderedFeatures` for interactive maps
14. **Consider external map access pattern** — `bind:map` or exported `getMap()` for sibling component access
