aBy default, each DGS leaf file is able to process its associated context.
This is built from 

- local `meta.yaml` file, which contains variables for the particular file,
- module `meta.yaml` file, which is specific to the module in question,
- and global context, which contains a list of real-world constants.

The context can contain primitive values or `PhysicsQuantity` objects
that can be used in any computation. While Jinja2 is not Turing-complete,
all simple expressions are supported. Loops and iterations are possible
but clunky at the moment, so we do not recommend using them.

The resulting context is a mapping (a Python dictionary) that can be used with custom Jinja syntax:

- `(§ variable|filter1(parameters1)|filter2(parameters2) §)` for inclusion of a variable (optionally with a filter with parameters),
- `(@ command @)` for Jinja commands, such as loops or conditionals
  (see [Jinja documentation](https://jinja.palletsprojects.com/en/stable/) for details),
- `@J ...` as above, but the whole line will be processed as Jinja.

## Why is it useful?
Admittedly, it is more difficult

### Single source of truth
There is a single source of truth for all problems, solutions and their translations.
If you are using Gnuplot, Python or `tikz` for generating images, template tags
can be also included in those, and their renders are updated automatically as well.

### Consistency
Values of constants are universally set and do not have to be looked up or typed in separately.
It is fairly straightforward to have them added in the global context processor.

### Sanity checking
DGS can often compute the result of your problem for you as well. It is also possible to
validate the physical dimension of all intermediate values as the computation will not proceed if anything fails to convert,
and the dimension can be also computed automatically.
While the system is not able to catch all thinkable inconsistencies and problems, it can eliminate many common mistakes.

### Formatting
Markdown, TeX and HTML are all rather verbose and often require a lot of redundant manual formatting.
While sometimes this is an advantage, sometimes it is detrimental.
Many tokens can be generated and checked automatically and errors caught earlier in the rendering process.
Also many stylistic rules can be enforced at a lower level.

For instance, it is no longer necessary to write equation labels, such as `{#eq:problem_name:result}& manually.

## Leaf metadata
The local context is stored in `meta.yaml` and its schema is specified
in the module definition. For instance Náboj problems store the list of
authors and tags that specify area of physics relevant to the problem.

For templating, two keys are important, as their contents will be made available inside the template.
These are `values`, for [[variables|Jinja templating: variables]] that can be accessed inside the document,
and `eq`, which contain [[math fragments|Jinja templating: math]] to be used.
This is especially useful for multilingual documents where certain parts,
like equations, are often included in multiple translations verbatim.

A `meta.yaml` file might look like this:
```
authors: ["Pat", "Mat"]
tags: ["statics", "troll"]
values:
  name:
    "Albert"
  age:
    13      
  d:
     magnitude: 1.5
     unit: "metre"
  rho:
     magnitude: 3.1416
     unit: "kg/m^3"
eq:
  newton: "F = m \cdot a"
```

## Values
If there is a `values` dict provided, all of its keys are available in the local context.
These may be integers, floating-point numbers, strings or physical variables in special
dict format, which are parsed and preprocessed by `pint` into `PhysicsQuantity` objects.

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
Many common mathematical functions and constants are also available, such as `sin`, `cos`, `tan`, `log`, `pi` and so on.
```
(§ (sin(alpha) + cos(beta) * log(2 * pi)) §)
```

## Formatting filters
All values can be further filtered. Standard Jinja filters can be used.
In addition to them, `dgs` also provides simple formatting shorthands:

- `float(precision: int = 3)`, used as `(§ pi|float(6) §)` or `(§ pi|f6 §)` → `3.141593`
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
#### `magnitude`

Only the magnitude is output, without any units.
Most often you should not use this.

### `approx`
Use for obtaining an approximated value (truly rounded, not just a visual representation).
This is useful for simplified calculations, for instance in problems where g = 10 m/s²,
because using the precise value would not contribute anything interesting or important.