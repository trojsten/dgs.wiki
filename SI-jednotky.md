Na všetky fyzikálne jednotky používame package `siunitx`. Všetky fyzikálne znaky musia byť kvôli MathJAXu vždy vnútri matematiky `$...$`.

# Príkazy
Siunitx je napísaný veľmi dobre a má obrovské množstvo vychytávok. Na úvod potrebuješ poznať

## Plná forma
`\SI{koľko}{čoho}`, napríklad

    $\SI{6.67e-11}{\cubic\metre\per\kilo\gram\per\second\squared}$

Pozná aj symbol `\pm` (±), teda dá sa vložiť odchýlka ako

    \SI{2.45 \pm 0.52}{\metre}

## Iba jednotky
`\si{jednotka}` sa používa v prípade, keď nepotrebuješ hodnotu, ale stačí ti jednotka.

## Iba číslo
Ak nepotrebuješ ani jednotku, stále sa ti môžeš hodiť formátovať číslo. Makro `\num{číslo}` vie formátovať čísla, napríklad `$\num{3.64e16}$` vyrenderuje pekné `3,64 . 10^16`

## Uhly
`\ang{uhol}` pre uhly (desatinné číslo, alebo minúty a sekundy): `$\ang{1;24;17}$` vyrenderuje pekné `1° 24’ 17”`

# Špeciality
Občas sa hodí poznať ďalšie veci, napríklad:

## Zmena renderovania zložených jednotiek
Jednotky obsahujúce podiel sa niekedy hodí vysádzať ako zlomok, inokedy s exponentom.

    $\si[per-mode = symbol]{\metre\per\second}$

spraví `m/s`, zatiaľ čo

    $\si[per-mode = reciprocal]{\metre\per\second}$

skončí ako `ms^{-1}`. Default je momentálne `reciprocal`, s výnimkou UFO.

## Definície vlastných jednotiek
V `siunitx` môžeme definovať aj vlastné jednotky:

    \DeclareSIUnit\lightyear{ly}

Ale pozor, MathJAX, a teda ani DeGeŠ toto **nepodporuje**.

## 

# Oficiálna dokumentácia na CTAN
Ak si s niečím napriek všetkému nevieš dať rady, možno ti pomôže oficiálna [dokumentácia](http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf).