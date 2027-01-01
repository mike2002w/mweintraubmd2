# Outlet logos

Self-hosted logo files for the "As featured in" grids on the homepage and the press page.

## Why files, not hotlinks

The NBC logo was once hotlinked from Wikipedia's CDN, which started returning HTTP 429 (rate limited). Self-hosted files are stable and cacheable.

## How the grids use them

```html
<div class="outlets-logos">
  <img src="images/logos/outlet-name.svg" alt="Outlet Name" width="90" height="24" style="--h:24" decoding="async">
</div>
```

- `--h` is the display height in pixels on desktop. Phones scale it down automatically. Set `width` and `height` to the matching display size so the page does not shift while loading.
- The grid is six columns on desktop, four on tablets and three on phones, so keep the number of logos a multiple of three where possible.
- The stylesheet shows every logo in one ink tone (white in dark mode) and reveals the original colours on hover in light mode. No per-logo CSS is needed.
- Because of the one-tone treatment, a logo must use transparency for its "white" parts. A white shape on a coloured box turns into a solid block. See `newsweek.svg`, where the letters are cut out of the box with a mask.
- Pick `--h` by eye: about 17 to 19 for heavy capitals (CBS News, WIRED), 22 to 28 for most wordmarks, 40 to 46 for the NBC and CNBC marks.

## Sources

All from Wikimedia Commons, where each file is marked public domain (simple text or shapes). The logos remain trademarks of their owners. Files were reduced to their shapes (editor metadata removed); the artwork is unchanged unless noted.

| File | Commons file | Note |
| --- | --- | --- |
| `nbc.svg` | NBC logo | Trademark: NBCUniversal |
| `cnbc.svg` | CNBC logo | Trademark: NBCUniversal |
| `abc-news.svg` | ABC News logo 2021.svg | |
| `cbs.svg` | CBS News logo (2020).svg | |
| `time.svg` | Time Magazine logo.svg | |
| `newsweek.svg` | Newsweek Logo.svg | Letters cut out of the red box instead of drawn in white |
| `reuters.svg` | Reuters Logo.svg | |
| `forbes.svg` | Forbes logo.svg | |
| `stat.svg` | Stat News logo.svg | A hidden tracing layer was removed |
| `medscape.svg` | Medscape Logo.svg | |
| `wired.svg` | Wired logo.svg | |

`docwire.png` is the DocWire News logo with a transparent background, made from `docwire.jpg`.

## Fair-use note

"Featured in" use of third-party marks to state a factual claim (the outlet covered Dr. Weintraub) is generally considered nominative fair use. Do not imply endorsement beyond the mention.
