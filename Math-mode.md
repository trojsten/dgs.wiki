All math mode input passes through `pandoc` without change and is left to be rendered by XeLaTeX or MathJAX.

# General rules
- pay attention to braces, especially matching left and right ones
- whitespace is generally ignored in math mode, use it liberally to keep your equations readable.
  All binary operators and `=` signs should be surrounded by spaces.
- if you do not know how to type a symbol, [this](http://detexify.kirelabs.org/classify.html) might help

## Fractions
For fractions use `$\frac{numerator}{denominator}$`. Do not use `dfrac` unless absolutely necessary, except in Náboj `answer.md`.

## Braces
Please restrict yourself to round braces. For correct sizing, use `\left(` a `\right)`, except in simple functions like `f(x)`.
```
$\left(x+y\right)^3 = x^3 + 3x^2y + 3xy^2 + y^3$
```

Absolute values are written similarly:
```
$\left|x^2 - 1\right|$
```

## Block mathematics
Always keep block mathematics as blocks:
```
$$
    E = mc^2.
$$ {eq:mc2}
```

## Long equations
Keep your lines short at all times. The equation is a part of a sentence, and must use proper punctuation.
```
$$
    x_{1, 2}
        = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
$$
```