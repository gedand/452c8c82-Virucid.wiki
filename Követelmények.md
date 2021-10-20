- [Use case-ek felsorolása](#use-case-ek-felsorolása)
- [Threat, Risk, Vulnerability Analysis](#threat--risk--vulnerability-analysis)
  * [Adatfolyam diagram](#adatfolyam-diagram)
  * [Threatek meghatározása (STRIDE)](#threatek-meghatározása--stride-)
    + [Spoofing (megszemélyesítés)](#spoofing--megszemélyesítés-)
    + [Tampering (hamisítás)](#tampering--hamisítás-)
    + [Repudiation (tevékenységek letagadása)](#repudiation--tevékenységek-letagadása-)
    + [Information disclosure (információ szivárgás)](#information-disclosure--inform-ció-szivárgás-)
    + [Denial-of-Service (Szolgáltatás-megtagadás)](#denial-of-service--szolgáltatás-megtagadás-)
    + [Elevation of Privilege (Jogosultsági szint emelése)](#elevation-of-privilege--jogosultsági-szint-emelése-)
  * [Biztonsági követelmények és mechanizmusok](#biztonsági-követelmények-és-mechanizmusok)
    + [Confidentiality](#confidentiality)
    + [Integrity](#integrity)
    + [Availability](#availability)
    + [Authentication](#authentication)
    + [Authorization](#authorization)
    + [Auditing](#auditing)
    + [Input validáció, szanitizáció](#input-valid-ci---szanitiz-ci-)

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
* id: fájl egyedi azonosítója, ami alapján meg lehet találni
* location: fájl elérése a szerveren
* date: fájl feltöltésének dátuma

**CAFF kommentek tábla:**
* id: fájl egyedi azonosítója
* comment: adott komment 

## Threatek meghatározása (STRIDE)
A threatek, veszélyek meghatározásához a STRIDE modellt használjuk. A STRIDE adott pontoknál felsorolunk néhány abuse case-t, azaz példákat arra, hogy a rendszerünket hogy nem lenne szabad majd használni.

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

## Biztonsági követelmények és mechanizmusok
A biztonsági követelmények és használt mechanizmusok által szeretnénk biztosítani, hogy az előző pontban említett abuse case-ek ne fordulhassanak elő, a rendszert biztonságosan lehessen használni. A követelmények felsorolásához használjuk a CIA és AAA modelleket. 

### Confidentiality
Confidentiality szempontból fontos, hogy a jelszó védelme megfelelően biztosított legyen. Ezért azt megfelelően kell tárolni, majd védeni brute force elleni védelemtől is. Emiatt az alkalmazásunkban a jelszavakra vonatkozó követelmények a következők:
* Legalább 10 karakter hosszú,
* tartalmazzon kisbetűt, nagybetűt és számot, és
* az adatbázisban is tárolt jelszó hashe PBKDF2-SHA256 algoritmussal 16 byte-os salt értékkel és 200,000 iterációval legyen számolva.

### Integrity
Az integritásra vonatkozó támadásként említettük a módosítást, vagy törlést. A módosítást már a funkcionális követelményekből is kizártuk, kizárólag törölni lehet, és ahhoz csak az adminnak van joga. Így tehát biztonsági szempontból fontos, hogy ezeket a funkcionális követelményeket maximálisan betartsuk.

### Availability
Az alkalmazásunk nem állít korlátokat elérhetőség szempontból, mindig elérhetőnek kell lennie. Két korlátot viszont megszabunk a CAFF fájlokra vonatkozóan. Az egyik, hogy egy user csak legalább 5 másodperccel az előző fájl elküldése után küldhet újat, illetve, hogy maximum 20 MB-os fájlok tölthetők fel. Ezzel a DoS bizonyos formái ellen is szándékozunk védekezni.

### Authentication
Autentikációra vonatkozó követelmény, hogy a felhasználók kizárólag bejelentkezés után érjék el az alkalmazás funkcióit. Ha nem bejelentkezett felhasználók próbálnak elérni egyéb funkciókat, átirányításra kerülnek a login oldalra.

### Authorization
Az autorizációt tekintve fontos, hogy a felhasználók csak bejelentkezés után tölthetnek fel képeket és írhatnak kommentet, valamint az admin is csak így végezhet műveleteket. Az autorizáció segítésére JWT tokeneket használunk. Ezeket a tokeneket sikeres bejelentkezés után kapják a felhasználók.

### Auditing
Az alkalmazásban a támadások észlelése végett végzünk naplózást. A naplóban látszanak a felhasználók által végzett kérések, illetve, hogy ki kezdeményezte azokat.

### Input validáció, szanitizáció
Általánosan érdemes kiemelni, hogy nagyon fontos követelmény az input validáció, szanitizáció, amit minden felhasználótól érkező inputra el kell végezni. Különösen igaz ez a kommentekre, feltöltött fájlokra és bejelentkezési adatok bevitelénél.