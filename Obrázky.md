DeGeŠ podporuje vkladanie obrázkov, vždy po jednom a vycentrované. Ak majú byť obrázky vedľa seba, treba ich zlúčiť do jedného.
Podporované formáty sú:

- `SVG` je vhodné na všetky náčrty, schémy, ilustrácie. Ideálne by bolo, aby ho kreslil oficiálny
    obrázkovač podľa tvojej špecifikácie. Treba ho uložiť ako `plain SVG`.
- `JPG` používaj najmä na **fotografie**. Mali by byť zmenšené na rozumnú veľkosť (väčší rozmer približne 1000 pixelov) a veľkosť ideálne do 1 MB.
- `PNG` je vhodné na screenshoty, grafické výstupy iných programov a podobne.
- `PDF` môžeš použiť, ak sa inak nedá. Teda najmä v prípade, že obrázok odniekiaľ preberáš. Autorské obrázky by mali byť v SVG.

Názvy súborov **nesmú** obsahovať medzery a veľmi nerád vidím podčiarniky (ak je všetko OK, funguje to, ale ak sa niekde zabudne `$`,
vedie to k škaredým bugom, ktoré sa veľmi zle hľadajú). 

## Vloženie obrázka

Momentálne používame mierne nešťastnú custom syntax:

    @P{názov bez prípony}{prípona pre PDF}{prípona pre web}{výška obrázka}{popis}{label}

`PNG` a `JPG` môžeš vložiť priamo, `SVG` súbor ale potrebuje prípony `pdf` pre PDF a `png` pre web. DeGeŠ sa o konverziu postará automaticky. Názov obrázka zvoľ krátky, ale dostatočne popisný (`obr1.svg` **nie je** dostatočne popisné). Ak teda chceš vložiť obrázok, malo by to vyzerať nejako takto:

Súbor `galaxia.jpg`:

    @P{galaxia}{jpg}{jpg}{50mm}{Fotografia galaxie M31 v Androméde}{fig:andromeda}

Súbor `obvod.svg`:

    @P{obvod}{pdf}{png}{50mm}{Schéma zapojenia obvodu}{fig:obvod}

Súbor `graf.png`:

    @P{graf}{png}{png}{50mm}{Grafické znázornenie funkcie v programe Mathematica}{fig:graf}

Výšku nastav okolo `50mm`, HTR si ju časom prispôsobí tak, aby sa dokument pekne vysádzal. Popis môže byť pokojne aj dlhý -- v takom prípade ale tento riadok **nezalamuj**. Ak sa chceš na obrázok neskôr odkázať, napíš `[-@fig:andromeda]`. Prefix `fig` je dôležitý, aby `pandoc` vedel, že ide o obrázok, `-` zase znamená, že pred to nechceme pripchať slovo "Obrázok".

## Do budúcnosti

Časom by z toho chcelo byť niečo štandardné. Problémy však sú s viacerými vecami, kvôli ktorým to asi nepôjde:

- *musí* sa dať nastaviť výška pre PDF
- *musia* byť podporované rôzne typy súborov pre rôzne targety
- *musí* byť protected, teda neexistencia súboru ho nesmie zhodiť
- možno to skončí ako custom filter, ešte uvidíme