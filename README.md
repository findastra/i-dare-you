# I Dare You

By **Astra**. Built with Claude Opus 5.5 (`claude-opus-5-5`), 2026-11-28.

Two QR stickers. Both open a page with a white pixel rabbit hopping along the bottom; catch the rabbit and it takes
you somewhere. One goes to the Ghost Protocol checklist. The other goes to the **I DARE YOU** page, which lives in this
repo at **[findastra.github.io/i-dare-you](https://findastra.github.io/i-dare-you/)**.

| Sticker | Opens | Catch the rabbit and you go to |
|---|---|---|
| **follow the white rabbit** | [findastra.github.io/qr-code-white-rabbit](https://findastra.github.io/qr-code-white-rabbit/) | [Ghost Protocol](https://findastra.github.io/ghost-protocol/) |
| **i dare you** | [findastra.github.io/qr-code-i-dare-you](https://findastra.github.io/qr-code-i-dare-you/) | [I DARE YOU](https://findastra.github.io/i-dare-you/) |

The two rabbit pages are copies of [Ghost in the Walls](https://findastra.github.io/ghost-in-the-walls/) with no
tracker; they live in [findastra.github.io](https://github.com/findastra/findastra.github.io). The rabbit pages can be
edited any time: the stickers keep working as long as those two addresses stay the same.

## follow the white rabbit

<p align="center"><img src="qr/follow-the-white-rabbit.jpg" alt="follow the white rabbit QR code" width="600"></p>

Lighter lettering, for printers that bleed: [qr/follow-the-white-rabbit-regular.jpg](qr/follow-the-white-rabbit-regular.jpg)

## i dare you

<p align="center"><img src="qr/i-dare-you.jpg" alt="i dare you QR code" width="600"></p>

Lighter lettering: [qr/i-dare-you-regular.jpg](qr/i-dare-you-regular.jpg)

Each image is 1200 × 1200 px, sharp up to a 3 × 3 in sticker. Keep the white edge around the code when you trim:
phones need it to find the code. Every file was scanned with three QR readers.

## The I DARE YOU page

`index.html`. Black and red, and it calls you an idiot. A red bar at the top counts how many people fell for it,
"idiot 105" shows your number, then the page shows what one scan of a stranger's sticker gives away (IP, rough city,
provider, VPN check, device, OS and browser versions, battery, screen, graphics chip, languages, dark mode, tracking
signals, fingerprint), four rules for not doing it again, and a link to Ghost Protocol.

- **The count:** [Abacus](https://v2.jasoncameron.dev/abacus) (free, no account), key
  `findastra.github.io/dare-20261128`. Each browser counts once; a return visit only reads the total.
- **Your own visits:** open [findastra.github.io/i-dare-you/?me](https://findastra.github.io/i-dare-you/?me) once on
  each phone and browser you use; that browser then shows the total but never adds to it (you're "idiot zero").
- **What it keeps:** nothing about the visitor. Everything else is worked out on the visitor's phone, or looked up just
  for them and thrown away.
- **The Wall of Idiots** (newest devices that fell for it) needs the Dare Wall worker in [`worker/`](worker/): a free
  Cloudflare Worker and database, about 5 minutes to set up
  ([worker/dare-wall-setup-20261128.md](worker/dare-wall-setup-20261128.md)). Until then the wall is hidden. It never
  stores an IP, location or name.
- Not in search results (`noindex`); the stickers are the way in.

## Limits

- An Abacus counter left untouched for 6 months is deleted and starts again at 0.
- Battery shows only on Chrome-family browsers; the exact phone model only on Chrome for Android.
- The counter was tested with a stand-in, not against the live service.

## Credits

Fonts: Anton and JetBrains Mono (SIL OFL 1.1), Permanent Marker (Apache 2.0), licenses in `fonts/`. The rabbit is
Astra's, from her portfolio.
