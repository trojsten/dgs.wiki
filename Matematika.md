Markdown necháva matematiku pochrúmať LaTeXu, resp. MathJAXu pre HTML výstup.

Tento návod sa ti bude pravdepodobne hodiť aj neskôr pri písaní akejkoľvek práce v LaTeXu alebo Markdowne.

# Všeobecné zásady písania
- dávaj si pozor na zátvorky, ich počet a orientáciu
- medzery sa v matematike ignorujú, používaj ich na sprehľadnenie rovníc
- ak nevieš, ako napísať nejaký symbol, [toto](http://detexify.kirelabs.org/classify.html) ti môže pomôcť

## Zlomky

Na zlomky sa používa makro `$\frac{čitateľ}{menovateľ}$`. Oba výrazy môžu samozrejme obsahovať ďalšie vnorené konštrukcie alebo aj [[SI jednotky]].

## Zátvorky
Zátvorky vo výrazoch píšeme vždy okrúhle. Aby sa vysádzali správne veľké, treba používať príkazy `\left(` a `\right)`.

    $\left(x+y\right)^3 = x^3 + 3x^2y + 3xy^2 + y^3$

Rovnako sa píše absolútna hodnota

    $\left|x^2 - 1\right|$