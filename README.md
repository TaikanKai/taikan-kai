# Taikan Kai Karate Static Website

The seven HTML pages share `styles.css` and are served from the repository root.
GitHub Pages uses the root of `main` and the domain recorded in `CNAME`.

To review locally, run `python3 -m http.server 3000 --bind 127.0.0.1` from the
repository root and open `http://127.0.0.1:3000/` in a browser on the same machine.

The approved header SVG is in `assets/brand/`. The self-hosted Barlow fonts and
their licence are in `assets/fonts/barlow/`.

Home, About and Classes have labelled photography frames. When consented club
photography becomes available, keep each `figure.photo-frame` and replace its
temporary label with a responsive image or picture element. Add intrinsic
dimensions and descriptive alt text. Check the crop at desktop and mobile sizes.
