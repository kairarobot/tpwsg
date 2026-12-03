# The Places Where Sadness Goes

An endless, interactive poem in twenty places: twenty paintings, sixty short poems, and five interludes.

Painted and written by **Kaira Ray Villanueva**.
Music: ["restwell"](https://raaysofsound.bandcamp.com/album/innervzm-ii) by Raays, from *Innervzm II*.
Paintings available at The Gigantic Miniature Show 2026, [Deep Space Gallery](https://www.artsy.net/partner/deep-space-gallery).

## Reading it

Click (or tap) the title, or press ↓, to begin. The pages stay closed until then, so the music (which browsers only allow after a click or key press) always starts with the poem. Then scroll, swipe, or use the ↑ ↓ keys to turn one page at a time. Tap a poem to hear it another way. The poem never ends: after all twenty places it reshuffles and begins again.

## Running it

It's a single static page with no build step.

- **GitHub Pages:** put these files at the root of the repository (or in `/docs`), then turn on Pages in the repository's Settings → Pages.
- **Locally:** open a terminal in this folder and run `python3 -m http.server`, then visit http://localhost:8000. (Opening `index.html` directly also works in most browsers.)

## Files

- `index.html`: the page, styles, the poem text, and all the interactions
- `img/`: the twenty paintings and the sky background
- `audio/restwell-soft.mp3`: the background music, softened
- `fonts/`: Cormorant, under the SIL Open Font License (`fonts/OFL.txt`)

To edit the poem, open `index.html` and look for `const PLACES` (the twenty places, three versions each) and `const INTERLUDES`.

## Rights

Paintings and poems © Kaira Ray Villanueva. "restwell" © Raays. Cormorant © the Cormorant Project Authors, SIL Open Font License 1.1.
