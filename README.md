# Nenad Marković — personal website

A lightweight, responsive website built with HTML and CSS. No JavaScript, build step, third-party fonts, or external dependencies.

The heading cursor blinks, radio waves light up in sequence, and the city marker gently pulses using CSS. These animations stay still when reduced motion is preferred. Cursor styles are in `style.css`; illustration animations are contained in `assets/globe.svg`.

## Preview

Open `index.html` in a browser, or serve the directory locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Edit

- `index.html` — biography, projects, and navigation.
- `style.css` — layout, responsive styles, and the color palette in `:root`.
- `assets/nenad-markovic-photo.webp` — optimized portrait used on the site. The original PNG is preserved.
- `assets/globe.svg` — local vector illustration.
- `my-biography.txt` — original source text for the content.

The content follows the English source biography and additional background supplied by Nenad. External links use supplied URLs for the featured businesses, Kragujevčani, Cosmos Info, Najkviz on TikTok, and Dulene; other project names can become links when their URLs are available.

## Publish

Upload `index.html`, `style.css`, and `assets/` to any static web host. No server-side code is needed. Only the WebP portrait, SVG globe, and SVG favicon are required from `assets/`; the original PNG does not need to be uploaded.
