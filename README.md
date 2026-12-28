# Waveon invite page

Static landing page for Waveon "Listen Together" party invites, served on GitHub Pages at
**waveon.hxmedia.com**.

The app shares links of the form `https://waveon.hxmedia.com/invite/<CODE>`. This page:

- shows the invite code with a **Copy** button,
- **Open in Waveon** → deep-links into the app via `waveon://party/<CODE>`,
- **Install Waveon** → adds the HX-Repo source in SideStore/AltStore for people who don't have it yet.

## Files

- `index.html` — the page (also handles `?code=` / `?server=` query forms).
- `404.html` — identical copy, so `/invite/<CODE>` paths render on GitHub Pages (static SPA routing).
- `CNAME` — custom domain (`waveon.hxmedia.com`).

## Config

Edit the constants near the top of the `<script>` in `index.html` (and copy to `404.html`):

- `SOURCE_URL` — the HX-Repo manifest the Install button points at.
- `APP_SCHEME` — the app's URL scheme (`waveon`).
