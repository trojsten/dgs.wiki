


## Matematika
Markdown necháva matematiku pochrúmať LaTeXu, resp. MathJAXu pre HTML výstup.

### Zlomky

Zlomky sú `$\frac{čitateľ}{menovateľ}$`. Ak 

### Dobré rady
Rovnica je súčasťou vety. Preto by mala správne končiť bodkou alebo čiarkou. Pre inline vety ju napíš za posledný znak `$`:

    ...využijeme prvý Newtonov zákon, $F = ma$.

Vo full-size matematike musí interpunkcia kvôli správnemu vysádzaniu vliezť do rovnice. Musí však byť označená ako text:

    $$S = \frac{2 \pi}{r^2}\text{.}$$

#### Inline zlomky
Ak máš zlomok v riadku `$...$`, zamysli sa, či by ho nebolo lepšie napísať ako `a/b`. Napríklad ak je v čitateli aj menovateli iba jedno písmenko.