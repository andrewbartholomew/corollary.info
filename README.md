# corollary.info

The one-page website for Corollary LLC, hosted on GitHub Pages.

## Changing the default color scheme

Open `index.html` and change this line near the top:

```js
var DEFAULT_SCHEME = 'random';
```

Use `'random'` (a different scheme on each page load, the current setting), `'color'` (ultramarine, off-white, vermilion), `'dark'` (newsprint black) or `'light'` (off-white). Visitors can still switch with the buttons at the bottom right.

## Files

- `index.html`: the whole site: markup, styles, the scheme switcher and the mark's orbit (clicking the header logo or the large mark plays one orbit)
- `assets/logos/`: client logos, `-ink` for light backgrounds and `-paper` for dark ones
- `favicon.svg`, `apple-touch-icon.png`, `assets/og.png`: icons and the link-preview image
- `assets/email/`, `email/signature.html`: the email signature (color mark PNG used by the current signature; older animated wordmark GIFs; still PNG, and an unlisted page to copy the signature from)
- `CNAME`: tells GitHub Pages to serve the site at corollary.info

## Palette

| Name | Hex |
| --- | --- |
| Ultramarine | #1F4E9C |
| Vermilion | #C8372D |
| Ochre | #D9A21B |
| Newsprint black | #2A2826 |
| Off-white | #F4EEE4 |
