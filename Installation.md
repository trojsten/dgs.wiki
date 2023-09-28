Installation of DeGeŠ is currently not very well supported, as there are multiple dependencies that are not very easy to obtain and build. It has been done before though, and if you are feeling particularly brave, you are welcome to try it as well. There is a GitHub action that successfully creates the environment on GitHub server and runs the tests. This guide assumes

 - a working Linux installation
 - some basic understanding of installing apt packages

### Generic system-level packages
First of all you need full installations of `XeLaTeX` and `pandoc`. This is not negotiable.

    sudo apt update
    sudo apt install -y texlive-full texlive-fonts-extra librsvg2-bin lcdf-typetools
    sudo apt install -y pandoc

Furthermore, `librsvg2-bin` is used for converting `SVG` pictures to `PDF` and `PNG`.

### Python
Python is used throughout the document generation process. We highly recommend using `pipenv` to manage your virtual environment.
First update your `pip`:

    python -m pip install --upgrade pip

Then create the virtual environment using the bundled `Pipfile`:

