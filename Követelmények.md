# Use case-ek felsorolása

Két aktor van, a felhasználó és az admin, a felhasználó tud regisztrálni, bejelentkezni, képet feltölteni, kommentet hozzáfűzni, képet letölteni és keresni. Az admin képes képet törölni és rendelkezik a felhasználó összes jogosultságával, kivéve regisztrálás. 

<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/use_case.jpg" alt="Use case diagram" width="50%" height="50%">

# Threat, Risk, Vulnerability Analysis

Az alábbi adatfolyam diagramon megjelenítjük az asseteket a köztük fennálló viszonyokkal:

<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/adatfolyam-diagram.png" alt="Adatfolyam diagram" width="50%" height="50%">

Fontos megemlíteni, hogy jelen diagramon két helyen van adatbázis elérés, egyrészt a CAFF fájlok adatainál, másrészt a felhasználói adatoknál. Ezeket implementáláskor egy adatbázis két táblájába tervezzük majd felvenni az alábbi oszlopokkal:

**Felhasználói adatok tábla:**
* username: felhasználónév
* password: jelszó salted hashe
* token: a user/admin autentikálása után használt token
* is_admin: true/false annak megfelelően, hogy a bejelentkezett illető admin-e

**CAFF adatok tábla:**
* id: fájl azonosítója, ami alapján meg lehet találni
* location: fájl elérése a szerveren
* date: fájl feltöltésének dátuma
