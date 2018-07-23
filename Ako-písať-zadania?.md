[[Obrázky]]

# Dobré rady

## Kontrola pravopisu
Ak si nie si úplne isté, že vieš písať ako Sibyla Mislovičová na steroidoch, je dobré po sebe prehnať text nejakým nástrojom, ktorý vie odchytiť aspoň základné pravopisné chyby. Tvoj text skoro určite prejde ďalšou korektúrou, ale zaťažovať korektora triviálnymi pravopisnými chybami veru neradno.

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

    $$E = mc^2$$ {#eq:emc2}

A následne sa na ňu môžeš odkázať v ďalšom texte.

    Ako sme videli v rovnici {-@eq:mc2}, ...

Kvôli správnemu zobrazeniu treba používať prefix `eq:` pre rovnice, `fig:` pre obrázky a `tbl:` pre tabuľky. `-` na začiatku znamená, že do textu nebude pridané slovo "Rovnica", resp. jeho ekvivalent. Kvôli slovenskému skloňovaniu odporúčame používať to takto a typ referencie napísať ručne a správne vyskloňovaný.

### Špeciálne požiadavky
Ak niečo nevieš spraviť, neváhaj napísať na Slack alebo niekomu, kto sa môže vo veci vyznať. Rovnako platí, že ak máš pocit, že by DeGeŠ mal vedieť niečo navyše, neboj sa ozvať.