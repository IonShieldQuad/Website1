# Website1

A two-page catalogue site for a fictional clock shop, written as a university web development assignment in 2017. Static HTML, one stylesheet and one script per page, no build step and no dependencies.

## What it does

Seventeen clock products are listed in `Website1/JavaScript.js`. Each has a title, description, image, category (`wall`, `wrist`, `pocket`), stock flag and a link. The left menu filters the catalogue by category ("Вся продукция", "Настенные часы", "Наручные часы", "Карманные часы") and marks the active row in bold.

The repo contains two front-ends for the same data:

| Page | Layout |
|---|---|
| `Website1/HTML.html` | Fixed 3-column grid of cards in a `<table>`, scrollable, menu always visible |
| `Website1/HTML1.html` | One card at a time between `<` and `>` buttons, menu hidden behind a "Меню" toggle |

Both pages carry a logo banner, a static map image of Magnitogorsk, contact details with masked phone numbers, and a footer with Facebook/Twitter/VK icons.

## How it works

`Item(title, desc, img, type, instock, ref)` is the record constructor. `filter()` copies matching entries from `storage` into `fStorage`, and `update()` rebuilds the DOM from it: `HTML.html` emits a `<tr>` every third card, `HTML1.html` writes a single card into `#itemBox` at `itemIndex`. `setType(x)` maps the menu row index to a category string, then resets the `data-sel` attribute on every `.tf` span so the stylesheet can bold the selected one.

Stock is styled through an attribute selector rather than a class: `p[data-instock='true']` gets a peach band, `false` gets blue, both as mid-gradient strips in `CSS.css`.

`shuffle()` is a Fisher-Yates variant over the filtered array, so the order changes on every redraw. `CSS1.css` swaps the float layout for flexbox (`#grid` as a row with `#btnLeft`/`#btnRight` at 15% width) and makes `#menu` absolutely positioned with `visibility: collapse`.

## Run

Open `Website1/HTML.html` or `Website1/HTML1.html` in a browser. There is no server requirement; all paths are relative to that folder.

## Limits

- No item has type `pocket`, so "Карманные часы" always shows "Результаты не найдены".
- The Rammstein record clock is typed `all`, which no filter except "Вся продукция" matches.
- Product links are `https://example.com` placeholders.
- `listMove()` reshuffles the array on each click, so the "next" item is random rather than the next one, and its modulo uses `fStorage.length - 1`.
- `.search` exists in the stylesheet but no search input appears in either page.

## Payload

6.4 MB of blobs, of which 27 KB is HTML, CSS and JS. The rest is 3.9 MB of design screenshots in `Screenshots/` (`Screenshot_v0.1` to `v0.8`, plus `designTest1.png`), 2.0 MB of product photos in `GridImages/` and 0.45 MB of UI images in `Img/`.

Coursework, 2017.
