Apart from plain primitive types, DGS support physics quantities with `pint`
and a set of predefined physical constants that should be fairly universal.

## Physical quantity
A physical quantity has a magnitude (a real numbered value) and an associated dimension.
If the builder encounters a dictionary with two special keys, it will attempt
to construct a corresponding `PhysicalQuantity` objects from it:

### Keys
#### Magnitude
The magnitude of the quantity (integer or floating-point number). The value is treated as exact.
Symbolic magnitudes like `pi` or `e` are not allowed and must be written in full or computed. 

#### Unit
The physical unit associated with the quantity, defined in the `pint` format.
`pint` is pretty liberal in what in accepts, `metre / second^2` and `m/s^2` both work.
If, for whatever reason, you need a *named* dimensionless quantity, use `1` as unit.

#### Aliases
By default the quantity should be referred to by its key, which should be a simple
alphanumeric identifier, `[A-Za-z][A-Za-z0-9_]*`.
If present, the key `aliases` (`list[str]`) will make the quantity available under additional names,
subject to same restrictions.

### Constructor
You can also construct a new quantity inside the document or preamble with the constructor `PQ(magnitude, unit)`.
Optionally if a printable name is needed, it can be set with `alias`:
```
@J set m1 = PQ(5, 'kg').alias('m_1')
```

## Physical constant
A constant is a quantity with an associated symbol and preferred minimal precision.
Basic constants are defined in the global context of DGS, but you can also define custom constants if needed.
In addition to `magnitude` and `unit`, there are two more keys associated with a constant:

### Symbol
The preferred symbol for the constant, in TeX notation (use underscores for subscript or `\Symbol`s).
This should always be enclosed in `$...$` in the source for TeX output but not in the definition.

### Digits
A positive integer: the number of valid digits to be preferrably used.
For instance the recommended value for standard gravity might be 10 instead of 9.80665 (so `digits` = 1),
but for the radius of the Earth 6371 is recommended, as opposed to 6000 (so `digits` = 4).

Put together, we have
```
  t_down:
    magnitude: 2
    unit: 'second'
  gravity:
    magnitude: 6.674e-11
    unit: "N kg^-2 m^-2"
    symbol: G
    digits: 4
    aliases: ['G']
```

# Usage
### `full`
Renders a full `siunitx` representation:
```
(§ const.gravity.full §)
```
becomes
```
\qty{6.6743e-11}{\newton\per\kilo\gram\squared\per\metre\squared}
```

### `mag`
Only the magnitude is output, without any units.
Most of the time you should not be using this (the primary purpose is to let `pint`
handle and verify the dimensions for you) but at times you might want to
render the unit in full words manually or something like that.

### `approx`
Use for obtaining an approximated value (truly rounded, not just a printable representation).
This is useful for simplified calculations, for instance in problems where g = 10 m/s²,
because using the precise value would not contribute anything interesting or important.
The value is rounded to the precision of `digits` decimal places.