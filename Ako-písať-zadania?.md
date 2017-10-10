

### Obrázky
DeGeŠ podporuje vkladanie obrázkov, vždy po jednom a vycentrované. Viacero obrázkov vedľa seba musíš zlúčiť do jedného.
Podporované formáty sú

- `JPG`
- `PNG`
- `SVG` 
- `PDF` 

Fotografie **musia** byť uložené vo formáte `JPG` a zmenšené na rozumnú veľkosť (väčší rozmer rádovo 1000 pixelov). Ostatné obrázky by mali byť kreslené vektorovo a uložené ako plain `SVG`.

#### Vloženie obrázka

Momentálne používame mierne nešťastnú custom syntax:

    @P{názov bez prípony}{prípona pre PDF}{prípona pre web}{výška obrázka}{popis}{label}

`PNG` a `JPG` môžeš vložiť priamo, `SVG` súbor ale potrebuje prípony `PDF` pre PDF a `PNG` pre web. DeGeŠ sa o konverziu postará automaticky. Názov obrázku zvoľ krátky, ale dostatočne popisný (`obr1.svg` **nie je** dostatočne popisné). Ak teda chceš vložiť obrázok, malo by to vyzerať nejako takto:

    @P{galaxia}{pdf}{png}{50mm}{Galaxia M31 v Androméde}{fig:andromeda}

Výšku nastav okolo `50mm`, HTR si ju časom prispôsobí tak, aby sa dokument pekne vysádzal. Popis môže byť pokojne aj dlhý -- v takom prípade ale tento riadok **nezalamuj**. Ak sa chceš na obrázok neskôr odkázať, napíš `[@fig:andromeda]`. Prefix `fig` je dôležitý, aby `pandoc` vedel, že ide o obrázok.

#### Do budúcnosti

Časom by z toho chcelo byť niečo štandardné. Problémy však sú s viacerými vecami, kvôli ktorým to asi nepôjde:

- *musí* sa dať nastaviť výška pre PDF
- *musia* byť podporované rôzne typy súborov pre rôzne targety
- *musí* byť protected, teda neexistencia súboru ho nesmie zhodiť
- možno to skončí ako custom filter, ešte uvidíme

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

### Grafy
Vzorákovači experimentálok snáď ocenia možnosť pridávať grafy priamo v Gnuplote. Vytvorený súbor musí mať koncovku `.gp`. Spracované dáta, ak nejaké sú, musia byť uložené vo vedľajšom súbore s koncovkou `.dat`.