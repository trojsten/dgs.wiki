DeGeŠ podporuje vkladanie obrázkov, vždy po jednom a vycentrované. Viacero obrázkov vedľa seba musíš zlúčiť do jedného.
Podporované formáty sú

- `JPG`
- `PNG`
- `SVG` 
- `PDF` 

Fotografie **musia** byť uložené vo formáte `JPG` a zmenšené na rozumnú veľkosť (väčší rozmer približne 1000 pixelov). Ostatné obrázky by mali byť kreslené vektorovo a uložené ako `plain SVG`.

## Vloženie obrázka

Momentálne používame mierne nešťastnú custom syntax:

    @P{názov bez prípony}{prípona pre PDF}{prípona pre web}{výška obrázka}{popis}{label}

`PNG` a `JPG` môžeš vložiť priamo, `SVG` súbor ale potrebuje prípony `pdf` pre PDF a `png` pre web. DeGeŠ sa o konverziu postará automaticky. Názov obrázku zvoľ krátky, ale dostatočne popisný (`obr1.svg` **nie je** dostatočne popisné). Ak teda chceš vložiť obrázok, malo by to vyzerať nejako takto:

    @P{galaxia}{jpg}{jpg}{50mm}{Fotografia galaxie M31 v Androméde}{fig:andromeda}

    @P{obvod}{pdf}{png}{50mm}{Schéma zapojenia obvodu}{fig:obvod}

Výšku nastav okolo `50mm`, HTR si ju časom prispôsobí tak, aby sa dokument pekne vysádzal. Popis môže byť pokojne aj dlhý -- v takom prípade ale tento riadok **nezalamuj**. Ak sa chceš na obrázok neskôr odkázať, napíš `[@fig:andromeda]`. Prefix `fig` je dôležitý, aby `pandoc` vedel, že ide o obrázok.

## Do budúcnosti

Časom by z toho chcelo byť niečo štandardné. Problémy však sú s viacerými vecami, kvôli ktorým to asi nepôjde:

- *musí* sa dať nastaviť výška pre PDF
- *musia* byť podporované rôzne typy súborov pre rôzne targety
- *musí* byť protected, teda neexistencia súboru ho nesmie zhodiť
- možno to skončí ako custom filter, ešte uvidíme