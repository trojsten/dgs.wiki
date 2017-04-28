### SI jednotky
Na všetky fyzikálne jednotky používame package `siunitx`. Všetky fyzikálne znaky musia byť kvôli MathJAXu vždy vnútri matematiky `$...$`. Siunitx pozná príkazy

- `\SI{koľko}{čoho}`, napríklad `$\SI{2.99792e8}{\metre\per\second}$`. Pozná aj makro `$\pm$` (±), teda dá sa vložiť odchýlka -- napríklad `$\SI{2.4 \pm 0.2}{\metre}$`.
- `\si{jednotka}` pre prípad, keď nepotrebujeme hodnotu, ale stačí nám jednotka
- `\num{číslo}` vie formátovať čísla, napríklad $\num{3.64e16}$ vyrenderuje pekne 3,64 . 10^16
- `\ang{1;24;30}` pre uhly (desatinné číslo, alebo minúty a sekundy)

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

`PNG` a `JPG` môžeš vložiť priamo, `SVG` súbor ale potrebuje prípony `PDF` pre PDF a `PNG` pre web. DeGeŠ sa o konverziu postará automaticky.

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
Používame rozšírenie `pandoc-crossref` alebo `pandoc-eqnos`, ešte sa rozhodnem (ale asi crossref)
Ak chceš vytvoriť na rovnici label, vyzerá to takto:

    $$E = mc^2$$ {#eq:emc2}

A následne sa na ňu môžeš odkázať v ďalšom texte.

    Ako sme videli v rovnici {@eq:mc2}, ...

Odporúčame používať prefix `eq:` pre rovnice, `fig:` pre obrázky a `table:` pre tabuľky.

### Grafy
Vzorákovači experimentálok snáď ocenia možnosť pridávať grafy priamo v Gnuplote. Vytvorený súbor musí mať koncovku `.gp`. Spracované dáta, ak nejaké sú, musia byť uložené vo vedľajšom súbore s koncovkou `.dat`.