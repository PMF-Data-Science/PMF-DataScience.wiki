# Pisanje koda
## Imenovanje
### Konstante
* Velikim slovima
* Koristiti imenice i pridjeve kod imenovanja
* Riječi odvojene donjom povlakom tj. _underscore_ znakom `_`
* U slučaju kada funkcija vraća Boolean vrijednost, praksa je koristiti pomoćne glagole kao prvu riječ imena: `IS`, `HAS`, `CAN` i sl.

Primjer: `DAYS_IN_WEEK = 7`

### Varijable
* Malim slovima
* Koristiti imenice i pridjeve kod imenovanja
* Riječi odvojene donjom povlakom tj. _underscore_ znakom `_`
* U slučaju kada funkcija vraća Boolean vrijednost, praksa je koristiti pomoćne glagole kao prvu riječ imena: `is`, `has`, `can` i sl.

Primjer: `rectangle_area = 100`

### Funkcije
* Malim slovima
* Riječi odvojene donjom povlakom tj. _underscore_ znakom `_`
* Prva riječ glagol koji opisuje što funkcija radi
* U slučaju kada funkcija vraća Boolean vrijednost, praksa je koristiti pomoćne glagole: `is`, `has`, `can` i sl.

Primjer: `def get_area(a, b)`, `is_round(shape)`

### Klase
* Velikim početnim slovom riječi
* Riječi se nadovezuju jedna na drugu i nemaju razmaka između sebe
* Koristiti imenice i pridjeve kod imenovanja
* Za atribute instance klase vrijede ista pravila kao i za varijable.
* Za klasne atribute vrijede ista pravila kao i za konstante.
* Za svojstva i metode klase vrijede ista pravila kao i za funkcije.
* Uvijek koristimo jedninu kod imenovanja klasa.

Primjer: `WordTransformator`, `ImageProcessor`, `PoliceOfficer`, `Employee`

### Python moduli
* Isto pravilo kao i za imenovanje varijabli

Primjer: `arithmetic`, `tests`

## Napomene
* Kod imenovanja apstrakcija u kodu, pripazite da ne koristite ime/naziv te apstrakcije u imenu.

Primjeri loših/redundantnih imena: `PI_CONSTANT`, `person_id_variable`, `arithmetic_module`, `get_area_function`, `PersonClass`

# git
## Imenovanje grana
### Napomena

Imenujte grane tako da im ime bude što specifičnije. Može se dogoditi da netko uzme isto ime kao i vi, ako nije bilo dovoljno specifično i slučajno pobriše vaš rad svojim izmjenama.

Dobro ime bi bilo:
`mjevtic/update-sum-function`

Zašto? Prvi dio govori nam o autoru grane. Drugi dio opisuje značajku/izmjene koje su temeljni razlog postojanja grane. Dogovorit ćemo se da ćemo odvajati ta dva dijela znakom `/` kao u primjeru.