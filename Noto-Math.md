# Noto Math

Goal: Improve math support in Android's default system font (better Unicode coverage for math symbols & MATH table usable by math renderers)
Status: Under Consideration

## Unicode Code Points

1) [Characters needed by Wikipedia](https://www.mediawiki.org/wiki/Extension:Math/CoverageTest)
2) [Mathematical Alphanumeric Characters](http://www.w3.org/TR/xml-entity-names/#alphabets)
3) [MathML Operators](http://www.w3.org/TR/MathML3/appendixc.html#oper-dict.entries-table)
4) [Unicode Character Ranges for Scientific Documents](http://www.w3.org/TR/xml-entity-names/#blocks)
5) Other fonts (see below): ~1400 characters in Latin Modern Math not in Noto ; ~2500 characters in XITS Math not in Noto.

## Open Font Format Features

1) [OS/2 USE_TYPO_METRICS flag](https://www.microsoft.com/typography/otspec/os2.htm#fss)
2) [MATH table](https://www.microsoft.com/typography/otspec/math.htm)
  a) MathVariants subtable
  b) MathConstants subtable: gaps, shifts etc
  c) MathGlyphInfo subtable: at least italic correction of displaystyle integrals
3) Open Font Format Tags: "math" script tag, "ssty" for primes
4) Character-level / Glyph-level mirroring: fences, square root, large operators

## Comparison with other math fonts

- [Latin Modern Math](http://www.gust.org.pl/projects/e-foundry/lm-math)
- [STIX](http://stixfonts.org) / [XITS](https://github.com/khaledhosny/xits-math)

1) [Math data](http://fred-wang.github.io/MathFonts/LatinModern/index.html) and [Code points](http://fred-wang.github.io/MathFonts/LatinModern/index.html#unicode_coverage) from Latin Modern Math
2) [Math data](http://fred-wang.github.io/MathFonts/XITS/index.html) and [Code points](http://fred-wang.github.io/MathFonts/XITS/index.html#unicode_coverage) from XITS
3) Arabic glyphs and RTL mirroring from XITS

## Developments

1) [GitHub Issue](https://github.com/googlei18n/noto-fonts/issues/330)
2) Volunteer contribution?
3) Work by Google employees and other Noto developers?
4) Using the [MathML Association](http://mathml-association.org/) to manage donations, sponsors, grants etc and fund font designers?
5) Try and import glyphs from other fonts under SIL Open Font License?
