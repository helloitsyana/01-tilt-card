# Business Card

A business card that tilts toward you, catches the light and flips to say hi.

[Live](https://yana-business-card.vercel.app) · [Code](index.html)

![Business card](og.png)

## How

No dependencies, one `index.html`.

The card follows the cursor, or the phone itself through the gyroscope. JavaScript only turns that into two numbers and hands them to CSS; the tilt, the glare on the frosted glass and the dots lighting up behind the card all read from the same variables. Letting go springs the card back with a small overshoot. A click flips it to the contacts, lifting it slightly on the way.

How it's put together and the Safari quirks it works around are in [`CLAUDE.md`](CLAUDE.md).

## Run

Open `index.html` in a browser. For the gyroscope, open the live link on a phone and tap the card once.

---

Fonts: [Geist](https://fonts.google.com/specimen/Geist), [Homemade Apple](https://fonts.google.com/specimen/Homemade+Apple).
