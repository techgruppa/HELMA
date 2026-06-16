# HELMA Squarespace migration

This folder contains a first Squarespace/static conversion of the WordPress
plugin in `HELMA/HELMA.php`.

## What changed

- Removed WordPress/PHP dependencies:
  - no shortcode
  - no `admin-ajax.php`
  - no WordPress options table
  - no PHP weather proxy
- Kept the browser-facing model:
  - slide editor
  - fullscreen player mode
  - text, image, clock, and weather elements
  - 960 x 540 stage scaled to screen size
  - active/inactive slides
  - per-slide duration and background color
- Replaced WordPress storage with browser `localStorage`, with an optional
  remote API hook.
- Replaced the MET proxy with browser-friendly Open-Meteo weather fetches.

## Files

- `helma-squarespace.html` is self-contained HTML/CSS/JS.

## How to test locally

Open `helma-squarespace.html` in a browser.

- Editor mode: open the file normally.
- Player mode: add `#player` to the URL.

Example:

```text
helma-squarespace.html#player
```

## How to use in Squarespace

1. Create a page for the HELMA editor.
2. Add a Code Block.
3. Paste the full contents of `helma-squarespace.html`.
4. Save the page.
5. Use the `Åpne spiller` button, or create a second page with the same Code
   Block and open it with `#player`.

Squarespace supports client-side HTML/CSS/JavaScript code blocks and code
injection on supported plans, but it does not run server-side PHP or SQL. That
is why the WordPress save/get/weather proxy endpoints cannot be carried over
directly.

## Important limitation

The current static version stores slide data in the browser where the editor is
opened. That is enough for testing and for a single machine, but it does not
automatically sync from an editor computer to a separate TV/player browser.

For production, choose one shared storage option:

- Keep a tiny external API with `GET /presentation` and `POST /presentation`.
- Use a hosted database/backend such as Supabase, Firebase, Netlify Functions,
  Vercel Functions, or a small VPS.
- Temporarily keep the WordPress site only as a data API while the public site
  moves to Squarespace.

The app already has a minimal hook for this. Before the pasted HELMA code, add:

```html
<script>
  window.HELMA_API_URL = "https://example.com/helma/presentation";
  window.HELMA_API_TOKEN = "optional-shared-secret";
</script>
```

The endpoint should support:

- `GET`: returns either a slide array or `{ "data": [...] }`.
- `POST`: accepts `{ "data": [...], "updated": 123, "version": "..." }`.
- CORS for the Squarespace domain.
- Optional `Authorization: Bearer <HELMA_API_TOKEN>`.

## Migration notes from the WordPress plugin

Original WordPress responsibilities:

- `helma_save_presentation`: saved JSON to `helma_presentation_data`.
- `helma_get_data`: returned saved JSON and update timestamp.
- `helma_get_weather`: proxied MET Norway weather requests.
- `[helma_editor]`: rendered editor markup.
- `?helma_player=1`: rendered fullscreen player markup.

Squarespace/static responsibilities:

- The Code Block renders the editor or player.
- `localStorage` stores slide JSON by default.
- `HELMA_API_URL` enables shared remote storage.
- Player mode polls `HELMA_API_URL` every 10 seconds and restarts from the
  first slide when remote data changes.
- `#player` switches to player mode without needing server routing.
- Open-Meteo provides browser-accessible weather data.
