Na všetky fyzikálne jednotky používame package `siunitx`. Všetky fyzikálne znaky musia byť kvôli MathJAXu vždy vnútri matematiky `$...$`. Siunitx pozná príkazy

- `\SI{koľko}{čoho}`, napríklad `$\SI{6.67e-11}{\cubic\metre\per\kilo\gram\per\second\squared}$`. Pozná aj \pm, teda dá sa vložiť odchýlka.
- `\si{jednotka}` pre prípad, keď nepotrebujeme hodnotu, ale stačí nám jednotka
- `\num{číslo}` vie formátovať čísla, napríklad $\num{3.64e56}$ vyrenderuje pekne 3,64 . 10^16
- `\ang{1;24;30}` pre uhly (desatinné číslo, alebo minúty a sekundy)