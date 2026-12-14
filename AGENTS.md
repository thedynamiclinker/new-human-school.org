# New Human School

Keep the A Taste of Cun page at `/a-taste-of-cun/` so the book excerpts can
link there. Its previews come from the print files made by `make publish-kdp`
in `new-human-school/a-taste-of-cun`. Crop the front panel of the cover wrap
to the 7 × 10-inch trim at 144 dpi. Use the cover with 𒈗 above 𒊩, typeset
in the book's `cover.tex`. The wedges lesson and palace entry are PDF pages 6
and 35 (printed pages 2 and 31). Render with `pdftoppm` and encode as WebP.

## Homepage

Use `https://thedynamiclinker.com/` for navigation between Root Enterprise
organization sites. Keep direct links to books, downloads, and project sources.

Lead with Burn Math Class. Give A Taste of Cun, The Alphabet, The Big LD
Dict, and Heisig a preview from the work and a link to follow it. Keep the
“Shower Shoes” heading at `#projects`, with enough room to read the
hand-lettered 少兒書 artwork in `site/images/shower-shoes-black-transparent.png`.
Use the authored `shower-shoes-white-transparent.png` version for 月.

- Show the organization mark prominently in the homepage masthead. Keep
  `site/assets/organization-mark.png` identical to `site/assets/organizations/new-human-school.png`
  in the `thedynamiclinker.com` checkout.
- Reuse the published Cun cover and palace lesson on the shelf.
- `site/images/alphabet-families.webp` shows the first four comparison
  rows on page 86 (PDF page 89) of `dst/the-alphabet-lite.pdf` in
  `new-human-school/the-alphabet` at `d271250`. The book credits Yoram
  Gnat's teaching outlines. Render at 180 dpi and crop
  `830x480+45+240`, then resize to 760 pixels wide and save lossless WebP.
- `site/images/dictionary-entries.webp` shows page 8 (PDF page 10) of
  the New Human School dictionary edition published in
  `site/reading/new-human-school-dictionary.pdf`. To update that PDF, build
  with `make -C books/new-human-school book` in
  `new-human-school/the-big-ld-dict` and copy the built PDF. The current
  preview comes from `5f27a23`. Render at 180 dpi and crop
  `950x575+87+47`, then resize to 760 pixels wide and save lossless WebP.
- Use the keywords for 日, 月, and 明 from
  `new-human-school/heisig/books/rtk.js` in the native practice cards.
  The small Root Han font is the hub's SIL-licensed subset.

## Hosting

Export the committed `site/` directory with Root's `get websites`
command. Authenticate Wrangler for the `new-human-school-site` Worker
and run `npx wrangler versions upload --assets <export-directory>`
from this checkout. Promote the resulting version with
`npx wrangler versions deploy <version-id>@100%`. The existing custom
domain and the School aliases are routed separately.
