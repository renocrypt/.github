# `.github` — RenoCrypt org-level files

This repository holds organization-wide community-health files for **[@renocrypt](https://github.com/renocrypt)**.

- **[`profile/README.md`](./profile/README.md)** — the public landing page shown on the
  [organization homepage](https://github.com/renocrypt).
- **[`profile/assets/`](./profile/assets/)** — the bespoke animated banner (`banner.svg` for dark mode,
  `banner-light.svg` for light mode), rendered via `<picture>` with `prefers-color-scheme`.

Editing `profile/README.md` updates what visitors see at `github.com/renocrypt`. The banners are
hand-authored SVG (CSS-animated glow, scanline, and blinking cursor) and reference each other via raw
`raw.githubusercontent.com` URLs, so keep the repo name (`.github`) and `main` branch intact.
