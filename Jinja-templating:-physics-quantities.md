Apart from plain primitive types, DGS support physics quantities with `pint`
and a set of predefined physical constants that should be fairly universal.

## Physical quantity
A physical quantity has a magnitude (a real numbered value) and an associated dimension.
If the builder encounters a dictionary with two special keys, it will attempt
to construct a corresponding `PhysicalQuantity` objects from it:

### Keys
#### Magnitude
The magnitude of the quantity. The value is treated as exact.

#### Unit
The physical unit associated with the quantity, defined in the `pint` format.
`pint` is pretty liberal in what in accepts, `metre / second^2` and `m/s^2` both work.

#### Aliases
By default the quantity should be referred to by its key, which should be a simple alphanumeric identifier.
If present, the key `aliases` (`list[str]`) will make the quantity available under additional names.

### Constructor
You can construct a new quantity on the fly with `Q` like
```
@J set q = Q(5, 'kg')
```

## Physical constant
A constant is a quantity with an associated symbol and preferred minimal precision.
Basic constants are defined in the global context of DGS, but you can also define custom constants if needed.
In addition to `magnitude` and `unit`, there are two more keys associated with a constant:

### Symbol
The preferred symbol for the constant, in TeX notation (use underscores for subscript or `\Symbol`s).
This should always be enclosed in `$...$` for TeX output.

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
    unit: "kg^-1 m^3 s^-2"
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

### `magnitude`
Only the magnitude is output, without any units.
Most of the time you should not be using this (the primary purpose is to let `pint`
handle and verify the dimensions for you) but at times you might want to
render the unit in full words manually or something like that.

### `approx`
Use for obtaining an approximated value (truly rounded, not just a visual representation).
This is useful for simplified calculations, for instance in problems where g = 10 m/s²,
because using the precise value would not contribute anything interesting or important.