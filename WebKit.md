# WebKit

## MathML Refactoring

Goal: Refactor the MathML code to prepare future improvements based on the [MathML in HTML5 implementation note](http://www.mathml-association.org/MathMLinHTML5/) and address design concerns raised by WebKit/Blink's developers.
Status: In progress

* [Alejandro's branch](https://github.com/alexgcastro/webkit/tree/MathMLLayout)
* [WebKit developer discussion](https://lists.webkit.org/pipermail/webkit-dev/2015-December/027840.html)
* [Web Engines Hackfest](https://github.com/Igalia/webengineshackfest/wiki#mathml)

## Support for the USE_TYPO_METRICS flag

Goal: Make WebKit support the USE_TYPO_METRICS to prevent [excessive line spacing of mathematical fonts](http://mathml-association.org/img/win-vs-typo.png).
Status: Fixed in November 2015

* [Bug 131839](https://bugs.webkit.org/show_bug.cgi?id=131839)
* [Bug 150340](https://bugs.webkit.org/show_bug.cgi?id=150340)
* [Bug 150394](https://bugs.webkit.org/show_bug.cgi?id=150394)
* [Bug 150451](https://bugs.webkit.org/show_bug.cgi?id=150451)

See also [Supporting mathematical fonts](http://mathml-association.org/2015/11/07/math-fonts.html).
