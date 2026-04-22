Apart from plain primitive types, DGS support physics quantities with `pint`
and a set of predefined physical constants that should be fairly universal.

A constant is a quantity with an associated symbol.

## Definition
There are four keys associated with every constant:

### Symbol
The preferred symbol for the constant, in TeX notation (use underscores for subscript or `\Symbol`s).
This should always be enclosed in `$...$` for TeX output.

### Magnitude
The value of the constant, with the highest available precision.

### Unit
The physical unit associated with the constant, defined in the `pint` format.
`pint` is pretty liberal in what in accepts, `metre / second^2` and `m/s^2` both work.

### Digits
A positive integer: the number of valid digits to be preferrably used.
For instance the recommended value for standard gravity might be 10 instead of 9.80665 (so `digits` = 1),
but for the radius of the Earth 6371 is recommended, as opposed to 6000 (so `digits` = 4).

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
#### `magnitude`

Only the magnitude is output, without any units.
Most often you should not use this.

### `approx`
Use for obtaining an approximated value (truly rounded, not just a visual representation).
This is useful for simplified calculations, for instance in problems where g = 10 m/s²,
because using the precise value would not contribute anything interesting or important.