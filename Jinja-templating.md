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

### `full`
Renders a full `siunitx` representation:
```
(§ const.gravity.full §)
```
becomes
```
   \qty{6.67e-11}{\newton\per\kilo\gram\squared\per\metre\squared}
```


### `exact`

### `approx`

###