Markdown necháva matematiku pochrúmať LaTeXu, resp. MathJAXu pre HTML výstup.

Tento návod sa ti bude pravdepodobne hodiť aj neskôr pri písaní akejkoľvek práce v LaTeXu alebo Markdowne.

# Všeobecné zásady písania
- dávaj si pozor na zátvorky, ich počet a orientáciu.
- medzery sa v matematike ignorujú, používaj ich na sprehľadnenie rovníc
- ak nevieš, ako nejaký symbol napísať, [toto](http://detexify.kirelabs.org/classify.html) ti môže pomôcť.

## Zlomky

Na zlomky sa používa makro `$\frac{čitateľ}{menovateľ}$`. A


## Zátvorky
Zátvorky vo výrazoch píšeme vždy okrúhle. Aby sa vysádzali správne veľké, treba používať príkazy `\left(` a `\right)`.

    $\left(x+y\right)^3 = x^3 + 3x^2y + 3xy^2 + y^3$

Rovnako sa píše absolútna hodnota

    $\left|x^2 - 1\right|$

### Dobré rady
Rovnica je súčasťou vety. Preto by mala správne končiť bodkou alebo čiarkou. V inline matematike ju napíš za posledný znak `$`:

    ...využijeme prvý Newtonov zákon, $F = ma$.

Vo full-size matematike musí interpunkcia kvôli správnemu vysádzaniu vliezť dovnútra prostredia. Musí však byť označená ako text:

    $$S = \frac{2 \pi}{r^2}\text{.}$$

#### Inline zlomky
Ak máš zlomok v riadku `$...$`, zamysli sa, či by ho nebolo lepšie napísať ako `a/b`. Napríklad ak je v čitateli aj menovateli iba jedno písmenko.