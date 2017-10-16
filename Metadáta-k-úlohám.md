Metadátami rozumieme všetky vlastnosti úlohy, ktoré nie sú priamo v texte zadania alebo vzoráku. Teda napríklad jej názov, autora vzoráku, počet bodov a podobne. Tieto vlastnosti sú zapísané v súbore `meta.yaml`, ktorý sa nachádza vo folderi úlohy.

### `title`
Názov úlohy, pod ktorým bude zverejnená.

### `solutionBy`
Meno, prípadne prezývka autora vzoráku. Ak je autorov viac, napíšte sa ako zoznam

    solutionBy:    "Jožko Mrkvička"

alebo

    solutionBy:    ["Harry", "Ron", "Hermiona"]

DeGeŠ zoznam vyrenderuje oddelený čiarkami, pred posledným autorom bude slovo "a".

### `evaluation`
Meno alebo prezývka opravovateľa. Opäť ich môže byť viac.

### `genderSuffix`
Toto sa napíše k opravovateľovi, za slovo "opravoval". Teda opravoval, opravovala, opravovali...

    `evaluation`:   "Janko"
    `genderSuffix`: ""

alebo

    `evaluation`:   "Marienka"
    `genderSuffix`: "a"

alebo
    `evaluation`:   ["Janko", "Marienka"]
    `genderSuffix`: "i"

### `pointsDescription`
Body za popis. Vo FKS a KMS teda celkový počet bodov.

### `pointsCode`
Body za kód. Používa sa iba v KSP, ostatné semináre to ignorujú.
