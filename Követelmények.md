# Use case-ek felsorolása

Két aktor van, a felhasználó és az admin, a felhasználó tud regisztrálni, bejelentkezni, képet feltölteni, kommentet hozzáfűzni, képet letölteni és keresni. Az admin képes képet törölni és rendelkezik a felhasználó összes jogosultságával, kivéve regisztrálás. 

<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/use_case.jpg" alt="Use case diagram" width="50%" height="50%">

# Threat, Risk, Vulnerability Analysis
## Adatfolyam diagram
Az alábbi adatfolyam diagramon megjelenítjük az asseteket a köztük fennálló viszonyokkal:

<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/adatfolyam-diagram.png" alt="Adatfolyam diagram" width="50%" height="50%">

Fontos megemlíteni, hogy jelen diagramon két helyen van adatbázis elérés, egyrészt a CAFF fájlok adatainál, másrészt a felhasználói adatoknál. Ezeket implementáláskor egy adatbázis két táblájába tervezzük majd felvenni az alábbi oszlopokkal:

**Felhasználói adatok tábla:**
* username: felhasználónév
* password: jelszó salted hashe (A hash PBKDF2-SHA256 algoritmussal 16 byte-os salt értékkel és 200,000 iterációval lesz számolva)
* token: a user/admin autentikálása után használt token (JWT token)
* is_admin: true/false annak megfelelően, hogy a bejelentkezett illető admin-e

**CAFF adatok tábla:**
* id: fájl azonosítója, ami alapján meg lehet találni
* location: fájl elérése a szerveren
* date: fájl feltöltésének dátuma

## Threatek meghatározása (STRIDE)
A threatek, veszélyek meghatározásához használtuk a STRIDE modelt.

### Spoofing (megszemélyesítés)
A spoofing forrása lehet bármilyen külső szereplő akivel interakcióba lépünk. Elképzelhető például két eset:
* Egy felhasználó más nevében próbál kommentelni
* Egy felhasználó megpróbál admin jogosultságokat használni (kép törlése, azzal együtt komment törlése)

### Tampering (hamisítás)
Ilyen veszélyekre főleg belső folyamatok, adatfolyamok során kell figyelni. Támadó megpróbálhatja például
* egy kép feltöltési dátumát megváltozatni
* egy komment tartalmát megváltoztatni,
* egy komment szerzőjét megváltoztatni, vagy
* próbálhat kártékony fájlt feltölteni úgy, hogy ezt a szerver utána feldolgozza, vagy a felhasználók le tudják tölteni.

### Repudiation (tevékenységek letagadása)
Ilyen előfordulhat például, ha egy felhasználó képes letagadni, hogy kommentelt egy kép alá.

### Information disclosure (információ szivárgás)
Információ szivárgás történhet például, ha egy támadó képes személyes adatokhoz hozzáférni, akár az adatbázisból, akár belső folyamatok közötti kommunikációból.

### Denial-of-Service (Szolgáltatás-megtagadás)
DoS jellegű támadás lehet például, ha egy támadó túl sok képet próbál egyszerre le- és feltölteni az áruházba, ezzel túlterhelve a rendszert

### Elevation of Privilege (Jogosultsági szint emelése)
Jogosultsági szint emelésnek minősül, ha egy felhasználóként bejelentkezett (vagy akár nem is bejelentkezett) támadó képes admin jogokat szerezni. Ezen pontnál érdemes megemlíteni ismét, hogy az admin egy dolgoban tér el a felhasználótól, hogy ő képes adatot módosítani (képet és a hozzá tartozó kommenteket törölni)