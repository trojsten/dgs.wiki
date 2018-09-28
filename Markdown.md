DeGeŠ používa na zadania Markdown, konkrétne Github-flavoured Markdown (GFM)^[aspoň dúfam]. Na úvodné zoznámenie by mal dobre poslúžiť ľubovoľný návod pre Markdown.

## Poznámky pod čiarou
Klasická markdownová syntax:

    Takto sa napíše poznámka pod čiarou.^[Naozaj je tu!]

## Odkazy na URL
Klasická markdownová syntax:

    [odkaz](http://odkaz.com/)

alebo ak sa má priamo zobraziť skutočná URL:
    
    <http://www.odkaz.com/>

## Cross-referencie
Používame rozšírenie `pandoc-crossref`. Ak chceš vytvoriť na rovnici label, vyzerá to takto:

    $$
        E = mc^2
    $$ {#eq:emc2}

A následne sa na ňu môžeš odkázať v ďalšom texte.

    Ako sme videli v rovnici {-@eq:emc2}, ...

Kvôli správnemu zobrazeniu treba používať prefix `eq:` pre rovnice, `fig:` pre obrázky a `tbl:` pre tabuľky. `-` na začiatku znamená, že do textu nebude pridané slovo "Rovnica", resp. jeho ekvivalent. Kvôli slovenskému skloňovaniu odporúčame používať to takto a typ referencie napísať ručne a správne vyskloňovaný.