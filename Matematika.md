Markdown necháva matematiku pochrúmať LaTeXu, resp. MathJAXu pre HTML výstup.

Tento návod sa ti bude pravdepodobne hodiť aj neskôr pri písaní akejkoľvek práce v LaTeXu.

# Všeobecné zásady písania
Dávaj si pozor na zátvorky, ich počet a orientáciu.


## Zlomky

Zlomky sú `$\frac{čitateľ}{menovateľ}$`. Ak 


## Zátvorky
Zátvorky vo výrazoch píšeme vždy okrúhle. Aby sa vysádzali správne veľké, treba používať príkazy `\left(` a `\right)`.

    $\left(x+y\right)^3 = x^3 + 3x^2y + 3xy^2 + y^3$

Rovnako sa píše absolútna hodnota

    $\left|x^2 - 1\right|$

### Dobré rady
Rovnica je súčasťou vety. Preto by mala správne končiť bodkou alebo čiarkou. Pre inline vety ju napíš za posledný znak `$`:

    ...využijeme prvý Newtonov zákon, $F = ma$.

Vo full-size matematike musí interpunkcia kvôli správnemu vysádzaniu vliezť do rovnice. Musí však byť označená ako text:

    $$S = \frac{2 \pi}{r^2}\text{.}$$

#### Inline zlomky
Ak máš zlomok v riadku `$...$`, zamysli sa, či by ho nebolo lepšie napísať ako `a/b`. Napríklad ak je v čitateli aj menovateli iba jedno písmenko.