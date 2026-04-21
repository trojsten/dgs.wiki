By default, each DGS leaf file should be able to process its associated context.
This is built from the local `meta.yaml` file, and includes the module constants.

## Values
If there is a `values` dict provided, all of its keys are available in the local context.
These may be integers, floating-point numbers, strings or physical variables,
that will be parsed and preprocessed by `pint`.

File `meta.yaml`:
```
values:
    a: 57
    b: 3.415e11
    c: 1.2e-33
    V_0:
        magnitude: 1.5
        unit: "litre"
```

you may write
```
The result is (§ (a * b / c)|g4 §).
```
which outputs
```
The result is 1.622e44.
```

or for direct TeX + `siunitx` output (note the `$...$`):
```
The result is $(§ (a * b / c)|ng4 §)$.
```
which outputs
```
The result is $\num{1.622e44}$.
```

## Functions
Many common mathematical functions and constants are also available, such as `sin`, `cos`, `tan`, `log`, `pi` and so on.
```
(§ (sin(alpha) + cos(beta)) §)
```

## Formatting filters
All values can be further filtered. Standard Jinja filters can be used. In addition to them, `dgs` also provides
simple formatting shorthands:

- `float(precision: int = 3)`, used as `(§ pi|float(6) §)` or `(§ pi|f6 §)` → `3.141593`
- `gen(precision: int = 3)`, used as `(§ factorial(10)|gen §)` or `(§ factorial(10)|g §)` → `3.63e10`
- `num`, which also wraps the expression in `\num{...}` for LaTeX output
- `numfloat` or `nf`, which does the same but with scientific notation
- `numgen` or `ng`, which does the same but with scientific notation
- all of them are available with precision, e.g. `|nf3` or `|ng6`, up to 10

Filters cannot be chained, but can be called on complex expressions, such as
```
so the final result is
$$
    (§ (sin(a + b) * (c^3))|f3 §).
$$
```

Note the outermost pair of parentheses, these are necessary, otherwise the filter would only bind to `(c^3)`.

## Constants
DGS maintains an internal database of physical constants in `core/data/constants.yaml`.
These are made available to authors as a global variable `const`.
Please do not 

```
(§ const.gforce.exact §)
```

### Definition
There are four keys associated with every constant:

#### Symbol
The preferred symbol for the constant, in TeX notation (use underscores for subscript or `\Symbol`s).
This should always be enclosed in `$...$` for TeX output.

#### Magnitude
The value of the constant, with the highest available precision.

#### Unit
The physical unit associated with the constant, (currently) in the `siunitx` format.

#### Digits
A non-negative integer: the number of digits to be preferrably used.
For instance the recommended value for standard gravity might be 10 instead of 9.80665 (so `digits` = 1),
but for the radius of the Earth it's 6371 (so `digits` = 4).

### Usage
#### `full`
Renders a full `siunitx` representation:
```
(§ const.gravity.full §)
```
becomes
```
\qty{6.6743e-11}{\newton\per\kilo\gram\squared\per\metre\squared}
```

### `exact`

### `approx`
Use for obtaining an approximated value (truly rounded, not just a visual representation).
This is useful for simplified calculations, for instance in problems where g = 10 m/s²,
because using the precise value would not contribute anything interesting or important.

### `full_approx`