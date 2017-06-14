Táto stránka popisuje hlavný modul DeGeŠa, zvaný `seminar`.

# Štruktúra

### `meta.yaml`
Tento súbor vo formáte `YAML` obsahuje metadáta štrukturálnej jednotky, v ktorej sa nachádza.

## Volume
Každý ročník seminára má vlastný priečinok, označený číslom ročníka (od `01` vyššie).

### `meta.yaml`
Zatiaľ neobsahuje nič.

## Semester
Semestre sú v každom ročníku práve dva, označené `1` a `2`.

### `meta.yaml`
Zatiaľ neobsahuje nič.

### `camp.yaml`
Obsahuje metadáta o sústredení, pozri [[pozvánku]].

### `children.yaml`
Zoznam pozvaných účastníkov. Bude sa generovať automaticky on-demand zo stránky.

## Round
Rôzne semináre majú rôzny počet kôl, vždy sú číslované číslami od `1`.

### `meta.yaml`
|         kľúč |                  hodnota |
|:-------------|:-------------------------|
|     deadline |       <dátum konca kola> |