# Taikan Kai Karate Static Website

The seven HTML pages share `styles.css` and are served from the repository root.
GitHub Pages uses the root of `main` and the domain recorded in `CNAME`.

To review locally, run `python3 -m http.server 3000 --bind 127.0.0.1` from the
repository root and open `http://127.0.0.1:3000/` in a browser on the same machine.

The approved header SVG is in `assets/brand/`. The self-hosted Barlow fonts and
their licence are in `assets/fonts/barlow/`.

## Activating club photography

The training photo frames are hidden for the initial release. When genuine club
photographs are approved and consent is confirmed, add the image files in
`assets/images/training/` and update the corresponding figure.

| Page and placement | Suggested filename | Desktop crop | Mobile crop |
| --- | --- | --- | --- |
| Home, between philosophy and Tuesday classes | `home-group-training.webp` | 3:1, 2400 × 800 px | 2:1, 1200 × 600 px |
| About, How we train | `about-partner-practice.webp` | 3:2, 1500 × 1000 px | 2:1, 1200 × 600 px |
| Classes, What to expect | `classes-tuesday-training.webp` | 3:2, 1500 × 1000 px | 2:1, 1200 × 600 px |

Replace the temporary `figcaption` with a responsive image or picture element.
Add accurate alt text, intrinsic dimensions and lazy loading. Remove `hidden`
from the Home `.photo-section` wrapper or the About and Classes
`figure.photo-frame`. The existing styles restore the intended layout and crop.
Check that faces and the main activity remain visible in both crops.
