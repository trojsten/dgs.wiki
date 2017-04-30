# Štruktúra

Markdown -> `XeLaTeX` -> `XeLaTeX Jinja2 template` -> PDF

## Moduly
Rôzne dokumenty sa buildujú podľa rozličných templatov. Zatiaľ by sme mali mať

- semináre (spoločný template pre všetky, líšia sa iba štýlom a kontextom)
    - problems
    - solutions
    - invite
    - potvrdenie o účasti
    - čokoľvek ďalšie bude treba

- Náboj
    - booklet (teda veľká knižka)
    - tearoff (trhacie zadania s čiarovými kódmi)
    - answers (výsledky pre opravovateľov, grupované modulo 5)

- potvrdenie o účasti / bezinfekčnosti / whatever

## Priečinky

### `core`
Tu sa nachádza jadro DeGeŠa.

- `dgs.sty` obsahuje balíčky a všeobecné nastavenia
- `dgs-hacks.sty` je súbor s dočasnými alebo trvalými hackmi, ktoré opravujú nedostatky LaTeXu.

### `source`
Toto je ideálne symlink obsahujúci jednotlivé repozitáre so zadaniami. Chceme prejsť na GitLab.

### `output`
Sem DeGeŠ vypľuje výsledné dokumenty. Vnútorná štruktúra mirroruje `source`.

### `input`
Sem sa ukladajú všetky znovuvygenerovateľné súbory. `make distclean` ich zmaže.

# Štýly

## Semináre
### Priečinky



### Náboj
Náboj má targety

- booklet
- tearoff
- answers

## Metadáta





