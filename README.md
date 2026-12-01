# Awesome RTL Web [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, fonts and references for building web pages and browser extensions in right-to-left scripts such as Arabic, Hebrew, Persian and Urdu.

This list is kept short on purpose. Every repository here was checked with the GitHub API on 2026-12-01: public, not archived, last push after 2024-12-01, and a license file present. Things we made are marked "(by us)".

## Contents

- [CSS conversion](#css-conversion)
- [Linting](#linting)
- [Direction detection](#direction-detection)
- [Bidirectional algorithm](#bidirectional-algorithm)
- [Fonts](#fonts)
- [Specifications](#specifications)
- [Browser extension development](#browser-extension-development)
- [Under the hood](#under-the-hood)

## CSS conversion

- [RTLCSS](https://github.com/MohammadYounes/rtlcss) - Flips a left-to-right stylesheet into a right-to-left one, so you keep a single source file.
- [postcss-rtlcss](https://github.com/elchininet/postcss-rtlcss) - PostCSS plugin that puts the left-to-right and right-to-left rules into the same output stylesheet.
- [CSSJanus](https://github.com/wikimedia/node-cssjanus) - Swaps left and right in CSS; maintained by Wikimedia, and this repository mirrors their Gerrit.

## Linting

- [stylelint-use-logical](https://github.com/csstools/stylelint-use-logical) - Stylelint rule that flags physical properties such as `margin-left` and asks for logical ones such as `margin-inline-start`.

## Direction detection

- [rtl-detect](https://github.com/shadiabuhilal/rtl-detect) - Tells you whether a locale such as `ar` or `he-IL` is written right to left.

## Bidirectional algorithm

- [bidi-js](https://github.com/lojjic/bidi-js) - The Unicode Bidirectional Algorithm in plain JavaScript, for when you lay out text yourself.

## Fonts

- [Amiri](https://github.com/aliftype/amiri) - Classical Naskh typeface for Arabic body text, under the SIL Open Font License.

## Specifications

- [Arabic & Persian Layout Requirements](https://github.com/w3c/alreq) - W3C notes on what Arabic-script languages need from the web and e-books, and where support still falls short.
- [Hebrew Layout Requirements](https://github.com/w3c/hlreq) - W3C notes on how Hebrew text should be laid out.

## Browser extension development

- [extension-bidi](https://github.com/rehoboth-tech/extension-bidi) - Five dependency-free functions that keep keyboard shortcuts, URLs and other left-to-right text readable inside a right-to-left extension UI (by us).
- [Ctrl + Shift + K comes out backwards in Arabic, and nothing throws](https://rehobothbuilds.com/chrome-extension-rtl-shortcut-backwards) - Article on why a left-to-right run inside a right-to-left sentence reorders itself without any error, and how to isolate it (by us).

## Under the hood

Not web tools themselves, but the layer underneath. Worth knowing when right-to-left text renders wrong and the CSS looks fine.

- [GNU FriBidi](https://github.com/fribidi/fribidi) - Implementation of the Unicode Bidirectional Algorithm.
- [HarfBuzz](https://github.com/harfbuzz/harfbuzz) - Text shaping engine that joins Arabic letters into their connected forms.

## Contributing

Suggestions are welcome. Read the [contribution guidelines](contributing.md) first.

---

Maintained by [RehobothBuilds](https://rehobothbuilds.com), a small studio that makes browser extensions, iPhone apps and free web tools.
