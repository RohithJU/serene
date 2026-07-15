# Serene Ecommerce Website

Static ecommerce storefront generated from the Stitch project **Serene Premium Material Ecommerce**.

## Project Structure

```text
.
|-- index.html
|-- login.html
|-- products.html
|-- product.html
|-- cart.html
|-- profile.html
|-- css/
|-- js/
|-- assets/
|-- archive/
|-- PROJECT_CONTEXT.md
|-- README.md
`-- .gitignore
```

## Pages

- `index.html` - homepage with hero, featured products, collections, and journal band.
- `login.html` - local demo sign-in.
- `products.html` - product listing with category filters and sorting.
- `product.html` - product detail page using the `id` query string.
- `cart.html` - local demo shopping bag.
- `profile.html` - local profile editor.

## Notes

- Product, cart, and profile state use `localStorage`.
- Product and campaign imagery currently use local SVG files in `assets/images/` so the site works from `file://` without broken remote image loading.
- The site includes a persistent light/dark theme toggle.
- The primary navigation is a floating dock that minimizes on scroll and expands on hover or keyboard focus.
- Open `index.html` directly in a browser, or serve the folder with any static server.

## GitHub Upload Notes

- Upload the contents of this `serene/` folder to GitHub as the repository contents.
- If you upload the folder itself into an existing repository, configure GitHub Pages to serve from the folder location or move these files to that repository root.
- Historical Stitch/export files are kept in `archive/` and are not part of the active site.
- No build step is required.
