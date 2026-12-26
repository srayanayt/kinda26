# Kinda26

A lightweight, single-file HTML/CSS/JS template for building iOS-inspired Progressive Web Apps (PWAs) with frosted glass surfaces, inset highlights, native `light-dark()` color schemes, custom semantic tags, and an auto-syncing navigation dock, you can visit the demo over [here](https://kinda26.pages.dev)

## Features

* **Liquid Glass Styling:** Frosted `backdrop-filter` blur, subtle inset highlights (`box-shadow: inset ...`), and adaptive `light-dark()` color tokens.

* **Dynamic `<nav-bar>`:** Automatically builds and syncs navigation items from `<page-XXX>` elements inside `<app-container>` (with optional `data-label` and `data-icon` attributes, plus a `MutationObserver` for runtime tab additions).

* **Responsive Dock Layout:** Adapts between a centered bottom pill dock on phones, a left-aligned dock on square/wider-than-square aspect ratios, and a compact top pill bar on larger viewports.

* **Custom `<ui-*>` Components:**

  * `<ui-card>` (with subtle stacked brightness shifts and nested card styling)

  * `<ui-button>` (default, `variant="primary"`, `variant="danger"`, and `full` width)

  * `<ui-segmented>` pill switcher

  * `<ui-progress>` (determinate progress bar driven by `--progress`) and `<ui-loading-bar>` (indeterminate animated loading bar)

  * `<ui-search>`, `<ui-input>`, `<ui-select>`, `<ui-slider>`, `<ui-toggle>`, `<ui-badge>`, `<ui-divider>`, and `<ui-toast>`

* **Live Appearance Controls:** Switch between System, Light, and Dark modes, pick from accent color swatches, and adjust surface blur in real time.

## Adding a New Tab

Add a `<page-XXX>` element inside `<app-container>`:

```
<page-profile data-label="Profile" data-icon="icon-home" hidden>
  <ui-title>Profile</ui-title>
  <ui-card>
    <p class="muted">Your tab content goes here.</p>
  </ui-card>
</page-profile>

```

The navigation bar automatically registers the tab and wires up click and keyboard (`Enter` / `Space`) switching.

## Local Hosting & iPhone PWA Notes

* **Use HTTPS for Service Workers:** iOS Safari requires a secure (`https://`) context to register a Service Worker and cache assets for offline use. Plain HTTP over a LAN IP (such as `http://192.168.x.x:PORT`) will load the page, but offline caching via a Service Worker will not activate.

* **Avoid Common Ports & Track Assignments:** Do not host apps on common or reserved ports (such as `80`, `443`, `3000`, `5000`, `8000`, or `8080`) to avoid local port collisions and Service Worker cache/origin mix-ups. Choose an unused high port and keep a log of which port runs which app:

  
## Contributing

Kinda26 is a project which tries replicating a Liquid Glass it looks simmilar in spots, though it doesn't do that perfectly yet as a work in progress. Contributions and pull requests are always welcome if you'd like to help refine it.

