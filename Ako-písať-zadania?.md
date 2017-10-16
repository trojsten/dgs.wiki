[[Obrázky]]

### Poznámky pod čiarou
Klasická markdownová syntax:

    Takto sa napíše poznámka pod čiarou.^[Naozaj je tu!]

### Odkazy na URL
Klasická markdownová syntax:

    [odkaz](http://odkaz.com/)

alebo ak sa má priamo zobraziť skutočná URL:
    
    <http://www.odkaz.com/>

### Cross-referencie
Používame rozšírenie `pandoc-crossref`. Ak chceš vytvoriť na rovnici label, vyzerá to takto:

    $$E = mc^2$$ {#eq:emc2}

A následne sa na ňu môžeš odkázať v ďalšom texte.

    Ako sme videli v rovnici {@eq:mc2}, ...

Kvôli správnemu zobrazeniu treba používať prefix `eq:` pre rovnice, `fig:` pre obrázky a `tbl:` pre tabuľky.

### Interpunkcia
Rovnica je súčasťou vety. Preto by mala správne končiť bodkou alebo čiarkou. V inline matematike ju napíš za posledný znak `$`:

    ...využijeme prvý Newtonov zákon, $F = ma$.

Vo full-size matematike musí interpunkcia kvôli správnemu vysádzaniu vliezť dovnútra prostredia. Musí však byť označená ako text:

    $$S = \frac{2 \pi}{r^2}\text{.}$$

### Inline zlomky
Ak máš zlomok v riadku `$...$`, zamysli sa, či by ho nebolo lepšie napísať ako `a/b`. Napríklad ak je v čitateli aj menovateli iba jedno písmenko.

### Špeciálne požiadavky
Ak niečo nevieš spraviť, neváhaj napísať na Slack alebo niekomu, kto sa môže vo veci vyznať. Rovnako platí, že ak máš pocit, že by DeGeŠ mal vedieť niečo navyše, neboj sa ozvať.