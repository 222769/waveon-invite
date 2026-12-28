# Waveon website

Static site on GitHub Pages at **waveon.hxali.com**.

- `index.html` — **home page**: download the IPA, copy the source/repo URL, and one-tap
  **Add to FlareStore / SideStore / AltStore**.
- `404.html` — **party invite page**, served for `/invite/<CODE>` paths (static SPA routing on
  GitHub Pages). Shows the code + Copy, **Open in Waveon** via `waveon://party/<CODE>`, and a link
  to the home page to install. Any stray path with no invite code redirects to `/`.
- `CNAME` — custom domain (`waveon.hxali.com`).

## Config

Edit the constants near the top of the `<script>` in each file:

- `index.html`: `REPO`, `BRANCH` (derive `SOURCE_URL` / `IPA_URL` / releases).
- `404.html`: `APP_SCHEME`.

The source/repo URL is `https://raw.githubusercontent.com/222769/BitChord-iOS/hxmedia/altstore/hx-repo.json`.

## Notes

- **FlareStore** button uses the community `flarestore://addRepo=<url>` deep link. FlareStore doesn't
  publish an official scheme, so if it doesn't open, the **Copy source URL** button + a manual
  "Add repo" paste is the reliable path (works for FlareStore, AltStore and SideStore).
- SideStore/AltStore buttons use the documented `sidestore://source?url=` / `altstore://source?url=`.
