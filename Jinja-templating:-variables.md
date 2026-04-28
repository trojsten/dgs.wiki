If there is a `values` dict provided, all of its keys are available in the local context.
These may be integers, floating-point numbers, strings or physical variables in special
dict format, which are parsed and preprocessed by `pint` into `PhysicalQuantity` objects.

File `meta.yaml`:
```
values:
    a: 57
    b: 3.415e11
    c: 1.2e-33
    V_0:
        magnitude: 1.5
        unit: "litre"
    a_0:
        magnitude: 9.41198
        unit: "m/s^2"
```

Then you may write
```
The result is (§ (a * b / c)|g4 §).
```
which outputs
```
The result is 1.622e44.
```
or better, for direct TeX + `siunitx` output (note the `$...$`):
```
The result is $(§ (a * b / c)|ng4 §)$.
```
which outputs
```
The result is $\num{1.622e44}$.
```

## Functions
Many common mathematical functions and constants are also available, such as `sin`, `cos`, `tan`, `atan2`, `floor`, `ceil`, `log`, `pi` and so on:
```
(§ (sin(alpha) + cos(beta) * log(2 * pi)) §)
```

For the full list see the source code.

## Formatting filters
All values can be further filtered. Standard Jinja filters can be used.
In addition to them, `dgs` also provides simple formatting shorthands:

- `float(precision: int = 3)`, used as `(§ pi|float(6) §)` → `3.141593`
- `gen(precision: int = 3)`, used as `(§ factorial(10)|gen §)` or `(§ factorial(10)|g §)` → `3.63e7`
- `num`, which also wraps the expression in `\num{...}` for LaTeX output
- `numfloat` or `nf`, which does the same but with float notation
- `numgen` or `ng`, which does the same but with scientific notation
- all of them are available with specific precision, e.g. `|nf3` or `|ng6`, up to 9

Filters can be chained, and can be called on complex expressions, such as
```
...so the final result is
$$
    (§ (3 * sqrt(sin(a + b) * log(c^3)) - 2)|f3 §).
$$
```

Note the outermost pair of parentheses -- these are necessary,
otherwise the filter would only bind to `2`.

## Constants
DGS maintains an internal database of physical constants in `core/data/constants.yaml`.
These are made available to the authors as a global variable `const`.
```
(§ const.gforce §)
```
outputs
```
\SI{9.80665}{\metre\per\second\squared}
```