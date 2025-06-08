By default, each DGS leaf file should be able to process its associated context from the related `meta.yaml` file.

## Values
If there is a `values` dict provided, all of its keys are available in the local context.


you may write

```
Since we know that
```

## Filters
All values can be further filtered. Standard Jinja filters can be used.
```
(§ sin(alpha) + cos(beta) §)
```

Many common mathematical functions and constants are also available, such as `sin`, `cos`, `tan`, `log`, `pi` and so on.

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
Will be automatically enclosed in `$...$` for TeX output.

#### Value
The value of the constant, with the highest possible precision.

#### Unit
The physical unit associated with the constant, (currently) in the `siunitx` format.

#### Digits
A non-negative integer: the number of digits to be preferrably used.
For instance the recommended value for standard gravity might be 10 (so `digits` = 1),
but for the radius of the Earth it's 6371 (so `digits` = 4)

### Usage
#### `full`
Renders a full `siunitx` representation:
```
(§ const.gravity.full §)
```
becomes
```
\qty{6.674e-11}{\newton\per\kilo\gram\squared\per\metre\squared}
```


### `exact`

### `approx`

###