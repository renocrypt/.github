# `.github`: RenoCrypt org-level files

This repository holds organization-wide community-health files for **[@renocrypt](https://github.com/renocrypt)**.

- **[`profile/README.md`](./profile/README.md)** is the public landing page shown on the
  [organization homepage](https://github.com/renocrypt).
- **[`profile/assets/`](./profile/assets/)** holds the animated banner (`banner.svg` for dark mode and
  `banner-light.svg` for light mode), rendered through `<picture>` with `prefers-color-scheme`.

Editing `profile/README.md` updates what visitors see at `github.com/renocrypt`. The banners are
hand-authored SVG with CSS-animated glow, scanline, and blinking cursor, and they reference each other
through raw `raw.githubusercontent.com` URLs. Keep the repo name (`.github`) and the `main` branch
intact so those links resolve.
