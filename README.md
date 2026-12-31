# Infrangible Catalog Filter Off Canvas Hyvä

Opens the layered navigation of category and search result pages in a panel at the side of the screen in stores with a
Hyvä theme, like `infrangible/m2-catalog-filter-off-canvas` does with Luma.

## How it works

- A button above the product list opens the panel and shows the number of applied filters.
- The panel opens from the side selected in Stores > Configuration > Infrangible Solutions > Catalog Filter Off Canvas >
  General > **Direction**: left, right, top or bottom.
- The panel is a native modal dialog: the focus stays inside, Escape, the close button and a click next to it close it.
- The product list uses the whole width. Pages without products keep the sidebar, so filters can be removed.
- Hyvä uses the templates of this module instead of the ones of the base module (compatibility module fallback).
- Inline scripts are registered with the Content Security Policy of Hyvä, so the module also works with the CSP
  version of the theme.
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-catalog-filter-off-canvas`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-filter-off-canvas` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-filter-off-canvas-hyva
bin/magento module:enable Infrangible_CatalogFilterOffCanvasHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Filter Off Canvas Hyvä is licensed under the MIT License - see the LICENSE file for details.
