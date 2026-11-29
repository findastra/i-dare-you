# Rules for assistants working on i-dare-you

By Astra. Read this before changing anything here.

## The printed QR codes must keep working (Astra, 2026-11-28: "I already printed them")
Stickers are printed and in the world. Their codes hold these addresses, forever:
- **i dare you** → `https://findastra.github.io/i-dare-you/` (this repo's `index.html`)
- **follow the white rabbit** → `https://findastra.github.io/qr-code-white-rabbit/` (in findastra/findastra.github.io)
- Earlier i dare you prints may hold `https://findastra.github.io/qr-code-i-dare-you/` (findastra.github.io, forwards here)

Never rename this repo, move or rename `index.html`, turn off GitHub Pages, or change the files in `qr/`. Never
generate new QR images for these stickers: the four in `qr/` are the printed ones. Edit the page's content freely;
the stickers follow it.

Keep the counter keys too, or the count and the wall start over: Abacus namespace `findastra.github.io`, count key
`dare-20261128`, wall rows `dare-20261128-row-<n>`, and the packing in `index.html` (`pack`/`unpack`, the `DEV` and
`BRW` lists: only ever append to those lists, never reorder).

## Other rules
- The page stores no IP, location, name or free text. Everything from outside goes in with `textContent`.
- Credit is always Astra. Record the model and date in what you change.
