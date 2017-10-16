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

### Grafy
Vzorákovači experimentálok snáď ocenia možnosť pridávať grafy priamo v Gnuplote. Vytvorený súbor musí mať koncovku `.gp`. Spracované dáta, ak nejaké sú, musia byť uložené vo vedľajšom súbore s koncovkou `.dat`.