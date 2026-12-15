# I Dare You

By **Astra**. Built with Claude Opus 5.5 (`claude-opus-5-5`), 2026-11-28.

Two QR stickers.

| Sticker | Opens | Then |
|---|---|---|
| **follow the white rabbit** | [findastra.github.io/qr-code-white-rabbit](https://findastra.github.io/qr-code-white-rabbit/), a white pixel rabbit hopping along the bottom | Catch the rabbit and you land on [Ghost Protocol](https://findastra.github.io/ghost-protocol/) |
| **i dare you** | **[findastra.github.io/i-dare-you](https://findastra.github.io/i-dare-you/)**, the I DARE YOU page in this repo, straight away | |

The rabbit page is a copy of [Ghost in the Walls](https://findastra.github.io/ghost-in-the-walls/) with no tracker; it
lives in [findastra.github.io](https://github.com/findastra/findastra.github.io). Either page can be edited any time:
the stickers keep working as long as those two addresses stay the same.

## follow the white rabbit

<p align="center"><img src="qr/follow-the-white-rabbit.jpg" alt="follow the white rabbit QR code" width="600"></p>

Lighter lettering, for printers that bleed: [qr/follow-the-white-rabbit-regular.jpg](qr/follow-the-white-rabbit-regular.jpg)

## i dare you

<p align="center"><img src="qr/i-dare-you.jpg" alt="i dare you QR code" width="600"></p>

Lighter lettering: [qr/i-dare-you-regular.jpg](qr/i-dare-you-regular.jpg)

**These are printed. Never change these files or the two addresses they open.**

## i dare you, for VRChat

<p align="center"><img src="qr/i-dare-you-vrchat.jpg" alt="i dare you QR code for VRChat" width="600"></p>

For Astra's VRChat profile and for stickers in VRChat worlds. It opens the same page with `?vrchat` on the end, so
the page says "a sticker a total stranger left in VRChat", puts a purple VRChat tag on their wall line, and the line
above the wall says how many came from VRChat. Same size and style as the printed ones; scanned with OpenCV and
ZXing, also shrunk and blurred like a phone looking at a screen.

Each image is 1200 × 1200 px, sharp up to a 3 × 3 in sticker. Keep the white edge around the code when you trim:
phones need it to find the code. Every file was scanned with three QR readers.

## The I DARE YOU page

`index.html`. Black and red, and it calls you an idiot. A red bar at the top takes turns showing how many people fell for it and how many entries there are (people = entries minus Astra's own lines; Astra, 2026-12-07),
"idiot #105" shows your number, and your own line at the bottom of the Wall of Idiots shows the same #105, then the page shows what one scan of a stranger's sticker gives away (IP, rough city,
provider, VPN check, device, OS and browser versions, battery, screen, graphics chip, languages, dark mode, tracking
signals, fingerprint), four rules for not doing it again, and a link to Ghost Protocol.

- **The count and the Wall of Idiots:** [Abacus](https://v2.jasoncameron.dev/abacus) (free, no account). The count is
  the key `findastra.github.io/dare-20261128`; each visitor's wall line is its own key,
  `findastra.github.io/dare-20261128-row-<n>`, holding only fixed-list labels packed into one number: device type,
  browser, battery, charging and the minute. The wall shows everyone, newest first (Astra, 2026-12-06); your own line is marked YOU with the
  same #number as the top. Astra's own lines (her Windows PC and Linux PC visits, listed by number in `ASTRA_ROWS`) are green and marked ASTRA. Each browser counts once; a return visit only reads.
- **Remove a line:** the visitor's "Get me off the wall" button deletes their own line (the count keeps them).
- **Your own visits:** open [findastra.github.io/i-dare-you/?me](https://findastra.github.io/i-dare-you/?me) once on
  each phone and browser you use; that browser then shows the total but never adds to it (you're "idiot #0").
- **What it keeps:** that one line, and nothing else. No IP, location or name. Everything else is worked out on the
  visitor's phone, or looked up just for them and thrown away.
- **Optional upgrade:** the Dare Wall worker in [`worker/`](worker/) (free Cloudflare, about 5 minutes,
  [setup](worker/dare-wall-setup-20261128.md)) adds exact Android model names and rate limiting. Set `WALL_URL` in
  `index.html` to switch over.
- Not in search results (`noindex`); the stickers are the way in.

## Limits

- An Abacus counter left untouched for 6 months is deleted and starts again at 0.
- Battery shows only on Chrome-family browsers; the exact phone model only on Chrome for Android.
- Anyone could add made-up lines to the wall with a script; lines only ever show fixed labels, so the worst case is junk rows, never words.
- Tested end to end against a stand-in counter, and the live service's create, read and delete were checked from findastra.github.io.

## Credits

Fonts: Anton and JetBrains Mono (SIL OFL 1.1), Permanent Marker (Apache 2.0), licenses in `fonts/`. The rabbit is
Astra's, from her portfolio.
