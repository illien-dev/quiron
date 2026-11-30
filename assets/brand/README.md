# Quirón brand assets

The symbol is a capital Q whose tail is the needle of a gauge. The needle rests on a short
scale outside the bowl, and that scale stands for the band of human writing Quirón measures
against. The bowl is drawn the way a broad pen would draw it, because the tool is about
writing as much as about measuring. Everything in this folder comes from that one drawing,
and `brand-book.html` shows all of it on one page when you open it in a browser.

## Which file to use

| Need | File |
| --- | --- |
| Symbol in one ink that takes the text colour | `logo/quiron-symbol.svg` |
| Symbol on a light ground | `logo/quiron-symbol-color.svg` |
| Symbol on a dark ground | `logo/quiron-symbol-on-dark.svg` |
| Symbol below 32 px | `logo/quiron-symbol-small.svg` |
| Name and symbol side by side | `logo/quiron-horizontal-color.svg` or `-on-dark.svg` |
| Name under the symbol | `logo/quiron-stacked-color.svg` or `-on-dark.svg` |
| One flat ink for print | the files that end in `-black.svg` or `-white.svg` |
| The name alone | `logo/quiron-wordmark.svg` |
| PNG on a transparent ground | `logo/png/` |
| README or site header | `social/quiron-readme-hero-on-light.svg` or `-on-dark.svg` |
| GitHub social preview (Settings → General) | `social/github-social-preview.png` |
| GitHub avatar | `social/github-avatar.png` |
| Favicon and app icons | `web/`, and the tags to paste are in `web/head-snippet.html` |

The name in every lockup is drawn as outlines, so you don't need the font installed to show
it.

## Colour, type and use

There are only two colours and a paper. Vermilion `#C8401E` (200 64 30) is the brand colour
and the colour of the needle. Graphite `#17191C` (23 25 28) is the ink, and paper is
`#F3F1EC` (243 241 236). By the WCAG formula, graphite on paper is 15.6:1 and vermilion on
paper is 4.4:1, while vermilion on graphite is 3.5:1. That is enough for the needle on
either ground and for vermilion text from 24 px up, but body text should stay in graphite
or paper.

The name is set in Newsreader 600 with the tracking at −0.02 em. Text uses Inter and code
uses JetBrains Mono, and all of them are free on Google Fonts under the SIL Open Font
License.

Below 32 px, use `quiron-symbol-small.svg`, which drops the scale and makes the bowl
heavier. Keep the hub in the middle visible at every size, because without it the mark
looks like a search icon. Leave one unit of clear space around a lockup, where a unit is an
eighth of the symbol's height. Don't stretch the mark or set the name in another font. On a
vermilion tile the whole mark goes in paper, needle included.

No script in this repository rebuilds these files. To change the mark, edit the SVG and
export the PNGs again from a browser.

Identity made with [kothar](https://github.com/ilien-dev/kothar).
