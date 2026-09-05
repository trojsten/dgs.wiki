DGS can define fragments of math to be reused in the local context.
This is most useful in Náboj, where multiple translations of the same problem or solution
exist, but share the same equations that should never drift.

Equations are evaluated in two passes, and thus it is also possible to use
[[variables|Jinja templating: variables]] defined in `values` from within those equations,
so you can reuse them across all translations. Try doing **that** in Word!

All equations should be defined in the associated `meta.yaml` file.
Short math blocks can be defined inline;
for longer blocks it is best to use the YAML multiline block scalar:
```
eq:
  newton: "F = ma"
  einstein: "E = mc^2"
  saha: |
    \frac{N_{i+1}}{N_i} =
    \frac{2}{n_e} \frac{Z_{i+1}}{Z_i}
    \left(
      \frac{2\pi m_e kT}{h^2}\right)^{3/2} \exp\left(-\frac{E_{i+1} - E_i}{kT}
    \right)
```

YAML supports both single and double quotes, but they behave differently:
to avoid the need to double-escape backslashes, use blocks or single quotes.

### Filters
Equations can be displayed in various ways:

- without a filter as inline math, no frills, just wrapped in `$...$`;
- as display math with `|disp`, which renders a complete `$$...$$` math block,
  with an equation number. Also an anchor is automatically generated for block math,
  using the name of the fragment as defined in `meta.yaml` and the leaf's identifier
  in order to avoid potential collisions;
- as aligned math with `|align`, which is same as `disp` but with additional `\begin{aligned} ... \end{aligned}`.

So the example from before rendered with
```
(§ eq.newton §)
```
renders as
```
F = ma
```
but
```
...so we can conclude that
(§ eq.newton|disp('.') §)
```
becomes
```
$$
    F = ma.
$$ {#eq:gravity:newton}
```
automatically. You need not write the complex anchor notation yourself anymore.
Note that punctuation is not included in the body and can vary between translations as needed.

### Subscripts
Sometimes it is desirable to use separate subscripts in different languages,
but otherwise keep the equations identical across translations.
This is done by including a `words` block inside `meta.yaml`, with a key for every language.
The stored value `var` can be accessed as `(§ words.var §)` verbatim.

The same mechanism is defined globally, so that common words like "and", "or", "therefore"
do not need to be included verbatim.

### Shorthand forms
For most common punctuation there are shorthands in the form `|dispX`, where `X` is a character.
As Jinja syntax would not allow a bare special character, they are encoded in English:

| character | punctuation mark | meaning | usage | equivalent to |
|:--:|:---:|----:|----:|-----:|
| d | . | dot | `\|dispd` | `\|disp('.')` |
| c | , | comma | `\|dispc` | `\|disp(',')` |
| s | ; | semicolon | `\|disps` | `\|disp(';')` |
| q | ? | question mark | `\|dispq` | `\|disp('?')` |
| e | ! | exclamation mark | `\|dispe` | `\|disp('!')` |

and the same works for the `|align` filter family.