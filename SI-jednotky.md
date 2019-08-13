Na všetky fyzikálne jednotky používame package `siunitx`. Všetky fyzikálne znaky musia byť kvôli MathJAXu **vnútri matematiky `$...$`** (neplatí, ak je iba PDF výstup, napríklad v Náboji).

# Príkazy
Siunitx je napísaný veľmi dobre a má obrovské množstvo vychytávok. Na úvod potrebuješ poznať aspoň toto:

## Plná forma
Jednotka s číslom sa napíše ako `\SI{koľko}{čoho}`. Veľké exponenty sa dajú napísať cez `e` notáciu. Napríklad

    $G = \SI{6.674e-11}{\cubic\metre\per\kilo\gram\per\second\squared}$

siunitx pozná aj symbol `\pm` (±), teda dá sa vložiť odchýlka ako

    d = \SI{2.45 \pm 0.52}{\metre}

Nikdy **nepoužívaj** iba znaky, vždy plné formy jednotiek. `\SI{1}{m}` sa síce zobrazí správne, ale je to zle.

## Iba jednotky
Krátka forma `\si{jednotka}` sa používa v prípade, keď nepotrebuješ hodnotu, ale stačí ti jednotka.

## Iba číslo
Ak nepotrebuješ jednotku, stále sa ti môžeš hodiť formátovať číslo. Makro `\num{číslo}` vie formátovať čísla, napríklad 

    $\num{3.64e16}$

vyrenderuje pekné

    3,64 . 10^16

## Uhly
Na písanie uhlov existuje makro `\ang{uhol}`. Berie buď desatinné číslo, alebo stupne, minúty a sekundy, oddelené bodkočiarkou (bez medzery):

    $\ang{1;24;17}$

vyrenderuje pekné

    1° 24’ 17”

## Rozsah
Ak potrebuješ vložiť rozsah, existuje príkaz `SIrange{od}{do}{jednotka}`. Defaultný oddeľovač je `&ndash;`.
Teda

    SIrange{10}{20}{\kilo\gram}

vyrenderuje pekné

    10 – 20 kg

## Zoznam
Nakoniec sa občas hodí použiť zoznam hodnôt s rovnakými jednotkami, `SIlist{zoznam}{jednotka}`.

    \SIlist{50;70;80;100}{\centi\metre}

vyrenderuje pekné

    50, 70, 80 a 100 cm

# Špeciality
Občas sa hodí poznať ďalšie veci, napríklad:

## Zmena renderovania zložených jednotiek
Jednotky obsahujúce podiel sa niekedy hodí vysádzať ako zlomok, inokedy s exponentom.

    $\si[per-mode = symbol]{\metre\per\second}$

spraví `m/s`, zatiaľ čo

    $\si[per-mode = reciprocal]{\metre\per\second}$

skončí ako `ms^{-1}`. Default v DeGeŠovi je `symbol`.

## Nečíslo v SI jednotke
Občas sa môže hodiť vložiť do SI jednotky aj iný symbol, napríklad zlomok. V takom prípade treba vypnúť parsovanie čísel:

    $\SI[parse-numbers = false]{\frac{1}{3}}{\centi\metre}$

# Oficiálna dokumentácia na CTAN
Ak si s niečím napriek všetkému nevieš dať rady, možno ti pomôže oficiálna [dokumentácia](http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf).