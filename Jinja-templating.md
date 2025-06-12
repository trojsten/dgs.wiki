By default, each DGS leaf file should be able to process its associated context from the related `meta.yaml` file.

## Values
If there is a `values` dict provided, all of its keys are available in the local context.

File `meta.yaml`:
```
values:
    a: 57
    b: 3.415e11
    c: 1.2e-33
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

### Formatting filters
All values can be further filtered. Standard Jinja filters can be used. In addition to them, `dgs` also provides
simple formatting shorthands:

- `float(precision: int = 3)`, used as `(§ pi|float(6) §)` or `(§ pi|f6 §)` → `3.141593`
- `sci(precision: int = 3)`, used as `(§ factorial(10)|gen §)` or `(§ factorial(10)|g §)` → `3.63e10`
- `num`, which also wraps the expression in `\num{...}` for LaTeX output
- `numgen` or `ng`, which does the same but with scientific notation 

## Constants
DGS maintains an internal database of physical constants in `core/data/constants.yaml`.
These are available as a global variable `const`.

```
(§ const.gforce.exact §)
```

### Definition
There are four keys associated with every constant:

#### Symbol
The preferred symbol for the constant, in TeX notation (use underscores for subscript or `\Symbol`s).
This should always be enclosed in `$...$` for TeX output.

#### Value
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

### `full_approx`