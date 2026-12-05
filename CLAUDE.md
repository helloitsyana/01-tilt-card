# Business Card — project notes

Live: https://yana-business-card.vercel.app
Repo: https://github.com/helloitsyana/business-card
All code is in a single `index.html`. Vercel deploys automatically on every push to `main`.

## How it works

### Markup
```
.card            — tilt toward the cursor / gyroscope (inline transform from JS)
  .card-inner    — flip (.flipped → rotateY(180deg))
    .face.front  — name, crossed-out role, handwritten note
    .face.back   — LinkedIn and GitHub links, handwritten "say hi"
```
Tilt and flip live on separate layers so they don't fight each other.

### Core idea: JS does the math, CSS does the drawing
JS turns the cursor or gyroscope position into `x` and `y` from −0.5 to 0.5 (`tilt(x, y)`) and writes them into CSS variables:
- `--x`, `--y`, `--glare` on `.card` — glare on the glass;
- `--mx`, `--my`, `--light` on `body` — light on the background dots (`lightDots`), shifted from the card's center in the direction of the tilt.

### Tokens (`:root`)
Every color and effect parameter is a CSS custom property at the top of `<style>`:
- `--page` page background, `--card-from` / `--card-to` semi-transparent glass gradient, `--card-blur` blur behind the glass;
- `--dot`, `--dot-blur`, `--dot-dim`, `--dot-lit` — dot grid;
- `--hand` handwriting color;
- `--grain`, `--grain-page` — noise (SVG `feTurbulence` as a data URI);
- `--edge`, `--rim`, `--shadow`, `--glare-color`, `--glare-size`, `--hint-light`, `--focus`.

### Effects
- **Glass:** semi-transparent background + `backdrop-filter: blur()` + grain.
- **Dots:** one `radial-gradient` tiled every 22px with a soft edge; the `--fade` mask fades them out away from the card; a second, lit layer uses `mask-composite: intersect`.
- **Spring back:** `.returning` class, `linear(...)` easing with a `cubic-bezier` fallback.
- **Gyroscope:** `deviceorientation`, smoothed 8% per event; on iOS permission is requested via `requestPermission()` on the first tap.
- **Flip:** 0.6s, with a `@keyframes lift` (scale 1.06 at the middle), `.lifting` class.
- **"Press me" hint:** `press-hint` and `light-hint` animations until the `.touched` class is set.
- **Type:** printed layer in Geist (caps, `letter-spacing: 0.16em`), handwriting in Homemade Apple, `.note` sits at the same spot on both sides.

### Aligning the two sides
Links on the back sit exactly where the name and role are on the front; `.note` is at the same point on both sides. If the front text size changes, recalculate `padding-top` and `gap` on `.back` (compare line centers with JS in the browser).

## Accessibility
- Each side has an invisible full-size `<button class="flip-btn">` with an `aria-label`.
- The hidden side is `inert`; focus moves to the visible side when flipping with the keyboard (`event.detail === 0`), `Esc` flips back.
- The old role is in `<s>`; `prefers-reduced-motion` turns the hint off.

## Bugs already fixed (don't reintroduce)
| Bug | Cause | Fix |
| --- | --- | --- |
| Links on the back didn't tap on iPhone | Safari let taps hit the invisible side | `pointer-events: none` on the hidden side |
| Links flickered on hover | changing `opacity` inside 3D re-creates a layer | animate `color` instead |
| Front text showed through the back, mirrored, in Safari | children with `transform`/`z-index` ignore `backface-visibility` | hide the hidden side with `visibility` mid-flip (0.3s delay) |
| Glitch when the card stood edge-on | both sides in one plane (z-fighting) | `translateZ(0.5px)` per side + lift |
| Page scrolled on mobile | `100vh` is taller than the visible screen | `height: 100dvh; overflow: hidden` |
| Handwritten letters clipped on tilt in Safari | composited layer clips glyphs outside its box | `padding` on `.note`, compensated with `left`/`top` |
| `overflow: hidden` broke 3D | it flattens `preserve-3d` | `overflow` only on `.face`, never on `.card` |

## Working rules
- Test in Chrome **and** Safari, and on a real phone.
- Small commits in English, authored by Yana only, no Co-Authored-By line.
- Everything published to the repo is in English: code comments, docs, commit messages.
- After visual changes, regenerate `og.png` (1200×630):
  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --window-size=600,315 --force-device-scale-factor=2 --virtual-time-budget=4000 --screenshot="$PWD/og.png" "file://$PWD/index.html"
  ```
- When the domain changes, update `og:url` and `og:image` in `index.html`.
- Demo video for posts: the `iphone-demo-video` skill (4:3, 1440×1080 for the LinkedIn feed).
