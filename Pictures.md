DeGeŠ currently only supports single centered pictures with captions and labels. If you need to have two or more pictures side-by-side, you need to merge them manually. This seems to be enough for most purposes. Supported formats are:

- `SVG` for schemas, illustrations and sketches. Ideally it should be provided by the official painter. Always use `plain SVG`.
- `JPG` is primarily meant for **photographs**. Please trim them to sensible size (longer side about 1000 px, and the file should be no bigger than 1 MB).
- `PNG` is suitable for screenshots, graphical output of other programs and so on.
- `PDF` can be used if nothing else is available -- `SVG` is typically preferable.
- `GP` Gnuplot plots are supported as well.

Filenames should **not** include spaces or underscores -- it works most of the time but it can introduce some really nasty bugs in LaTeX if you forget a `$` somewhere else. Please avoid them if you can.

## Including pictures
Since 2021 DeGeŠ finally supports regular Markdown pictures

    ![Caption](picture.svg){#fig:label height=40mm}

DeGeŠ will convert and include pictures automatically based on the input extension and target document:

| file type | PDF | HTML |
|:---------:|:---:|:----:|
| PNG       | PNG | PNG  |
| JPG       | JPG | JPG  |
| SVG       | PDF | PNG  |
| PDF       | PDF | PDF  |
| GP        | PDF | PNG  |

When first writing a solution, do not worry too much about the height, just set it to something sensible, like `50mm`. The caption can be long if needed. When referencing the picture, use `[-@fig:label]`. The prefix `fig` is important so that it is known that this is a figure, the `-` sign means that we do not want the word "picture" in the text (in particular, `pandoc-crossref` does not know about declension).

## Naming the pictures
While the system itself can handle most picture names, it is **highly recommended** to name picture with sense and consideration.

- the name should be descriptive (`pic1.svg` is **NOT** descriptive, `circular-orbit.svg` is).
- be appropriately verbose (`b.svg` is too little, `bowl.svg` is great, `bowl-spilling-over-to-the-right.svg` is too much).