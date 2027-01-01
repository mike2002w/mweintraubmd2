# Outlet logos

Self-hosted logo files for the "As featured in" strips on the homepage and the press page.

## Why files, not hotlinks

The NBC logo was once hotlinked from Wikipedia's CDN, which started returning HTTP 429 (rate limited). Self-hosted files are stable and cacheable.

## How the strips use them

```html
<div class="outlets-logos">
  <img src="images/logos/outlet-name.svg" alt="Outlet Name" width="90" height="20" style="--h:20" decoding="async">
</div>
```

- `--h` is the display height in pixels on desktop. Phones scale it down automatically. Set `width` and `height` to the matching display size so the page does not shift while loading.
- The stylesheet shows every logo in one ink tone (white in dark mode) and reveals the original colours on hover in light mode. No per-logo CSS is needed.
- Wordmarks are cropped to the ink, so pick `--h` by eye: about 16 to 21 for a single line of capitals, 30 to 33 for two-line or boxed marks, 38 to 44 for the NBC and CNBC marks.

## Sources

- `nbc.svg`, `cnbc.svg`: official marks from Wikimedia Commons. Trademark: NBCUniversal.
- `docwire.png`: the DocWire News logo with a transparent background, made from `docwire.jpg`.
- `time.svg`, `reuters.svg`, `cbs.svg`, `stat.svg`, `forbes.svg`, `medscape.svg`, `wired.svg`: stylized text wordmarks (own composition, not the outlets' official artwork). The letters are stored as outlines, so they look the same on every device and need no fonts. Any of them can be swapped for an outlet's official SVG without touching the HTML, apart from adjusting `--h`.

## Fair-use note

"Featured in" use of third-party marks to state a factual claim (the outlet covered Dr. Weintraub) is generally considered nominative fair use. Do not imply endorsement beyond the mention.
