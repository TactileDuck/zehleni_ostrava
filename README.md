# Instagram Redirect Page

A minimal HTML page that automatically redirects visitors to the [@zehleni_ostrava](https://www.instagram.com/zehleni_ostrava) Instagram profile.

## How it works

The redirect is handled by two mechanisms for maximum compatibility:

1. **Meta refresh tag** — triggers an immediate redirect via `<meta http-equiv="refresh" content="0; url=...">` before the page fully loads.
2. **JavaScript fallback** — `window.location.replace()` handles the redirect in case the meta tag is ignored.
3. **Manual fallback link** — if both automatic methods fail, the user sees a clickable link in Czech and English.

## Usage

Host `index.html` on any static web server or platform (GitHub Pages, Netlify, Vercel, etc.) and point your domain or URL to it. Anyone visiting will be instantly forwarded to the Instagram profile.

## Customization

To redirect to a different URL, replace all three occurrences of `https://www.instagram.com/zehleni_ostrava` in the file:

```html
<meta http-equiv="refresh" content="0; url=YOUR_URL">
...
window.location.replace("YOUR_URL");
...
<a href="YOUR_URL">...</a>
```

## File structure

```
index.html   # The redirect page
README.md    # This file
```
