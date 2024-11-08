You should use package `siunitx` for all SI units and decimal numbers. In modules that target HTML they must be enclosed in math mode, in PDF they can be left in regular text.

# Commands
`siunitx` is a very well-written and documented package with lots of features. Some of the most basic commands are

## Full form
A unit with quantity is written as `\qty{how much}{what unit}`. Big numbers should be written in scientific notation. For example
```
$G = \qty{6.674e-11}{\cubic\metre\per\kilo\gram\per\second\squared}$
```

`siunitx` also knows `\pm` (±), so you can write measurement errors as
```
d = \qty{2.45 \pm 0.52}{\metre}
```

**Do not use** only single characters. `\qty{1}{m}` might be displayed correctly with plain `siunitx`, but is wrong and will not compile.

## Units only
Short form `\unit{unit}` is used when there is no need for quantities.

## Numbers only
Even if you do not need units at all, you might need to format a number. `\num{number}` can format long numbers, for instance
```
\num{3.64e16}
```
renders a nice $3.64 \cdot 10^{16}$ with proper comma/decimal dot, depending on the language.

## Angles
`siunitx` also allows you to write angles `\ang{number}`. It takes either a decimal number, or degree/minute/second formats, separated by colons (without spaces:
```
\ang{1;24;17}
```
renders as $1° 24' 17^"$. You should absolutely **NEVER** use workarounds such as `\textcircle`.

## Ranges
For ranges, you may use `\qtyrange{from}{to}{unit}`. Default separator is `–`.
So
```
\qtyrange{10}{20}{\kilo\gram}
```
renders nicely as
```
10 – 20 kg
```

## Lists
Finally you might need a list of various quantities: `\qtylist{list}{unit}`.
```
\qtylist{50;70;80;100}{\centi\metre}
```
renders as
```
50, 70, 80 and 100 cm
```
with the word "and" properly translated depending on the language of the document.

# Special
Sometimes you might want to change some internal settings for a single occurrence of the command.

## Change per mode
In different contexts you might want to display units differently
```
\unit[per-mode=symbol]{\metre\per\second}
```
results in `m/s`, while
```
\unit[per-mode=reciprocal]{\metre\per\second}
```
displays as `ms^{-1}`.

## Non-numbers with SI units
Sometimes it is necessary to use non-numbers to SI units, such as fractions or symbols. You need to turn off the parsing engine
```
\qty[parse-numbers = false]{\frac{\pi}{3}}{\centi\metre}
```

# Official documentation at CTAN
It can be found [here](http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf).