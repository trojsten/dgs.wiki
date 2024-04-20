DeGeŠ currently only supports single centered pictures with captions and labels. If you need to have two or more pictures side-by-side, you need to merge them manually. This seems to be enough for most purposes. Supported formats are:

- `SVG` for schemas, illustrations and sketches. Ideally it should be provided by the official painter. Always use `plain SVG`.
- `JPG` is primarily meant for **photographs**. Please trim them to sensible size (longer side about 1000 px, and the file should be no bigger than 1 MB).
- `PNG` is suitable for screenshots, graphical output of other programs and so on.
- `PDF` can be used if nothing else is available -- `SVG` is typically preferable.
- `GP` Gnuplot plots are supported as well.

## Including pictures
Since 2021 DeGeŠ finally supports regular Markdown pictures

    ![Caption](picture.svg){#fig:label height=40mm}

DeGeŠ will convert and include pictures automatically based on the input extension and target document:

| file type | PDF | HTML |
|:---------:|:---:|:----:|
| `PNG`     | `PNG` | `PNG`  |
| `JPG`     | `JPG` | `JPG`  |
| `SVG`     | `PDF` | `SVG`  |
| `PDF`     | `PDF` | `PDF`  |
| `GP`      | `PDF` | `PNG`  |

When writing a fragment, do not worry too much about the height, just set it to something sensible, like `50mm`. The caption can be very long if needed. When referencing the picture, use `[-@fig:label]`. The prefix `fig` is important so that it is known that this is a figure, the `-` sign means that we do not want the word "Figure" in the text (in particular, `pandoc-crossref` does not know about declension in languages other than English, so it is done manually).

## Naming the pictures
While the system itself can handle most picture names, it is **highly recommended** to name picture with sense and consideration.
Filenames should **not** include underscores -- it works most of the time but it can introduce some really nasty bugs in LaTeX if you forget a `$` somewhere else. Please avoid them if you can. Do **not** use spaces under any circumstances.

- Use English names if possible, especially in Náboj.
- The name should be descriptive (`pic1.svg` is **NOT** descriptive, `circular-orbit.svg` is).
- Be reasonably verbose (`b.svg` is too little, `spilling-bowl.svg` is great, `bowl-spilling-over-to-the-right.svg` is too much).

## Inkscape for seminar and Náboj

After successful installation of the Inkscape app, open it and start working :).
For beginners, there are a few useful shortcuts:

- Ctrl = shifting the view in vertical direction
- Shift + scrolling = shifting the view in vertical direction
- Ctrl + scrolling = zooming in and out
- Ctrl + Shift + scrolling = rotating the view
