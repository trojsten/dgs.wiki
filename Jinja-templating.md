Each DGS leaf file is able to process its associated local context.
This is built from 

- local `meta.yaml` file, which contains variables for the particular file;
- module `meta.yaml` file, which is specific to the module in question;
- and a global context, which contains a list of real-world constants via `const`.

The contexts can contain [[primitive variables|Jinja templating: variables]] or
[[PhysicsQuantity|Jinja templating: physics quantities]] objects
that can be used in any computation. While Jinja2 is not Turing-complete,
simple mathematical expressions are supported. Loops and iterations are possible
but rather clunky at the moment, so we do not really recommend using them.
But it can be done if you really want to.

## Metadata
The local context is stored in `meta.yaml` and its schema is specified
in the module definition. For instance Náboj problems store the list of
authors and tags that specify area of physics relevant to the problem,
homework can store the deadline there, and so on.

For templating, two keys are really important, as their contents will be made available inside the template.
These are `values`, for [[variables|Jinja templating: variables]]
that can be accessed from inside the document,
and `eq`, which contain [[math fragments|Jinja templating: math]] that can be included. 
This is especially useful for multilingual documents, where certain parts,
e.g. display math equations, are often reused in multiple translations verbatim.

A typical Náboj `meta.yaml` file might look like this:
```
authors: ["Pat", "Mat"]
tags: ["statics", "troll"]
values:
  d:
    magnitude: 1.5
    unit: "metre"
  q:
     magnitude: 3.14
     unit: "kg/m^3"
eq:
  newton: "F = m \cdot a"
  einstein: "E = mc^2"
  pythagoras: "a^2 + b^2 = c^2"
  heat: |
    \PDrv{u}{t} =
    \alpha \Paren{
      \PDrv[2]{u}{x} + \PDrv[2]{u}{y} + \PDrv[2]{u}{z}
    }
```
