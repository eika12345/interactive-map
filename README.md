# Interactive Map

A lightweight, dependency-free interactive map with filterable listings. Drop in one JS file and one CSS file, point it at an image of your map and a list of places, and you get clickable pins, speech-bubble popups, category filters, a synced and sorted card list, pinch-to-zoom and shareable links.

**[Live demo →](https://eika12345.github.io/interactive-map/)**

The demo has three tabs: a thrift shop locator, a cafe locator, and the same cafes loaded from a JSON file.

---

## Features

- **Filterable pins and list.** Category checkboxes filter both the map and the card list at once, with a live count.
- **Speech-bubble popups.** Clicking a pin opens a popup with an arrow that points at the pin. The arrow follows the pin as you zoom, pan or resize, and flips to the other side of the pin when there is no room above it.
- **Popups and cards linked both ways.** "Read more" jumps to the card, and "Show on map" opens the pin.
- **Grouped list.** Cards can be sorted by category, so every Clothing shop sits together, then Furniture, and so on, in the order you define your categories.
- **Pinch-to-zoom and pan.** Works with touch, mouse and pen through Pointer Events. On phones, one finger at normal zoom still scrolls the page.
- **Desktop zoom.** Drag to pan, double-click to zoom, Ctrl/Cmd + wheel or trackpad pinch, plus +, − and reset buttons.
- **Keyboard accessible.** Tab to the map, then arrow keys pan (Shift for bigger steps), + and − zoom, 0 resets. Escape closes popups.
- **Screen reader friendly.** Labelled regions, buttons and pins, a live result count, and a usage hint on the map.
- **Shareable links (optional).** Active filters and the open pin are saved in the URL, so a link restores the exact view.
- **Stats bar (optional).** Show totals such as number of places, top rating or total distance for the visible items.
- **Grouped pins.** Places at the same coordinates merge into one numbered pin, and the popup lists every place at that pin.
- **Load data from JSON.** Pass an array or a URL to a JSON file.
- **Themeable.** Colours and font through config or CSS custom properties, plus easy scrollbar styling for the card list.
- **Edit mode.** Click the map to get x/y coordinates copied to your clipboard while placing pins.
- **Clean teardown.** `destroy()` removes every listener it added, so you can switch datasets without leaking anything.

---

## Quick start

```html
<link rel="stylesheet" href="interactive-map.css" />

<div id="map"></div>

<script src="interactive-map.js"></script>
<script>
  InteractiveMap.mount("#map", {
    map: { image: "map.jpg", width: 1238, height: 701, alt: "Map of the city" },
    categories: {
      clothing: { label: "Clothing", color: "#c9558a" },
      furniture: { label: "Furniture", color: "#7cb518" },
    },
    items: [
      {
        title: "Retro Rack",
        category: "clothing",
        x: 340,
        y: 270,
        description: "Curated 70s and 80s pieces.",
      },
      { title: "Pine Hollow Home", category: "furniture", x: 560, y: 310 },
    ],
    sortByCategory: true,
  });
</script>
```

The map is an image you supply (SVG, PNG or JPG), such as a street map, an illustrated map, a floor plan or a venue layout. It is not a tile map like Google Maps or Leaflet, which is what keeps it small and free of API keys.

---

## Placing pins

Pin positions are `x` and `y` in the image's own pixel coordinates, measured against `map.width` and `map.height`.

To find them, turn on edit mode by adding `?edit` to the page URL (or setting `edit: true`), then click anywhere on the map. The coordinates are shown and copied to your clipboard as `"x": 420, "y": 310`, ready to paste into your data.

---

## Data

Each item needs `title`, `category`, `x` and `y`. Everything else is optional.

| Field         | Description                                 |
| ------------- | ------------------------------------------- |
| `title`       | Name shown on the card, popup and pin label |
| `category`    | Key from `categories`                       |
| `x`, `y`      | Position in image pixels                    |
| `description` | Paragraph on the card                       |
| `image`       | Card image URL (lazy-loaded)                |
| `imageAlt`    | Alt text for the card image                 |
| _any other_   | Custom fields you can display with `fields` |

Items can also come from a JSON file, as an array or as `{ "items": [...] }`:

```js
InteractiveMap.mount("#map", { ...config, items: "data/places.json" });
```

A loading message shows while it fetches, and an error message if it fails.

> **Note:** browsers block `fetch` on pages opened straight from disk (`file://`). To test JSON loading locally, serve the folder, for example with `python3 -m http.server`. It works normally on GitHub Pages or any web host.

---

## Options

| Option           | Type                 | Description                                                                                                                                  |
| ---------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `map`            | object, **required** | `{ image, width, height, alt }`                                                                                                              |
| `categories`     | object, **required** | `{ key: { label, color } }`                                                                                                                  |
| `items`          | array or string      | Array of items, or a URL to a JSON file                                                                                                      |
| `fields`         | array                | Extra item fields to show on cards and popups: `[{ key, label, suffix }]`                                                                    |
| `stats`          | array                | Stats bar entries: `[{ type, field, label, suffix }]`. `type` is `'count'` (default), `'sum'` or `'max'`                                     |
| `sortByCategory` | boolean              | Group the card list by category, in the order the categories are defined. Items keep their original order within each group. Default `false` |
| `theme`          | object               | `{ accent, bg, ink, panel, line, font }`                                                                                                     |
| `labels`         | object               | Override any UI text (see below)                                                                                                             |
| `zoom`           | `false` or object    | `false` turns off zoom and pan. `{ max: 6 }` sets the max zoom (default 4)                                                                   |
| `urlState`       | `true` or object     | Save filters and the open pin in the URL. Use `{ key: 'venues' }` for several maps on one page                                               |
| `edit`           | boolean              | Force edit mode on or off (default: on when the URL has `?edit`)                                                                             |
| `onSelect`       | function             | Called with the array of items when a pin opens                                                                                              |

### Example with fields and stats

```js
InteractiveMap.mount("#map", {
  map: { image: "map.jpg", width: 1238, height: 701 },
  categories: {
    clothing: { label: "Clothing", color: "#c9558a" },
    furniture: { label: "Furniture", color: "#7cb518" },
    general: { label: "General", color: "#5b93c9" },
  },
  fields: [
    { key: "hours" },
    { key: "rating", suffix: " / 5" },
    { key: "price" },
  ],
  stats: [
    { type: "count", label: "Shops" },
    { type: "max", field: "rating", label: "Top rating", suffix: " / 5" },
  ],
  labels: {
    filters: "Filter by type",
    show: "Find on map",
    read: "See details",
    places: "shops",
  },
  sortByCategory: true,
  items: "shops.json",
  urlState: true,
});
```

---

## Keyboard

| Key                  | Action                         |
| -------------------- | ------------------------------ |
| Tab                  | Move to the map, buttons, pins |
| Arrow keys           | Pan (when zoomed in)           |
| Shift + arrows       | Pan in larger steps            |
| + / =                | Zoom in                        |
| −                    | Zoom out                       |
| 0                    | Reset zoom                     |
| Enter / Space on pin | Open popup                     |
| Escape               | Close popup                    |
