IGRA PRIMERJANJA

Projekt za predmet Podatkovne baze 1 na FMF

Spletna stran, kjer bo uporabnik lahko igral igro v kateri bo izbiral med dvema opcijama. Opciji A in B bosta naključna filma z osnovnimi informacijami (režiser, glavni igralci, scenarist, naslov, slika). Uporabnik bo moral oceniti kateri ima boljšo oceno na spletni strani imdb. Ce bo pravilno ocenil, se mu prišteje točka in dobi nov naključni film za primerjavo s filmom prejšnje opcije B. Koliko točk bo nabral, se shrani in prikaže na leaderboardu. Igra naj bi ocenila uporabnikovo znanje o filmih in njihovi priljubljenosti. 

--------------------------------------------------------------------------------------------
Baze

- Uporabnik (id, ime)
- Film (id, naslov, režiser, ocena, slika)
- Igra (id igre, id uporabnika, število točk) 
- Primerjava (id primerjave, id igre, film A, film B, izbira uporabnika, pravilnost)

Povezave

- Uporabnik-Igra
- Igra-Primerjava
- Film-Primerjava

ER diangram:

<img width="1383" height="868" alt="Diagram1" src="https://github.com/user-attachments/assets/3d5db9f1-f91c-4452-a60d-26712705bd5d" />
