# Funkcionális tesztelés
Az alkalmazás használatát biztosítandó, fontos mozzanata a fejlesztésnek a kívánt funkcionalitás ellenőrzése. Ezt biztosítandó, a következő forgatókönyvek hiba nélküli végrehajtása elengedhetetlen. Ezek nélkül, biztosan nem garantálható, hogy az alkalmazás betölti a kívánt célt.

1. Egy új felhasználó tud regisztrálni a felületre, majd a regisztrált adatokkal képes bejelentkezni.
2. Az alkalmazás képes CAFF fájlokat megjeleníteni.
3. A felhasználóknak módjukban áll saját CAFF fájljaikat valahol feltölteni, illetve a már feltöltött CAFF fájlok között képesek keresni és azokat letölteni, vagy megjegyzést fűzni hozzájuk.
4. Egy adminisztrátor felhasználó képes például már feltöltött CAFF fájlok törlésére és kaszkádolt módon az ahhoz kapcsolt kommentek törlésére.

# Biztonsági tesztelés
Annak érdekében, hogy a kód minőségét garantálni tudjuk mind külalak, mind belső minőség szempontjából a különböző coding standardokat fogunk követni. Az alkalmazás bizonyos komponensei, egymástól eltérő nyelven kerülnek implementálásra, amiből következik, hogy nem lehet ugyanolyan standardokat követni mindegyik esetében. Ezen túl, a különböző standardokból kifolyólag, a statikus elemző, amit használunk, mindig az adott standardhoz fog igazodni.

A 3 fő komponens közül az egyik a webkliens, mely főként JavaScript nyelven íródik. Az itt választott elemző és standard a JavaScript Analyzer (JSA). A webszerver Python nyelven íródik, ahol a PEP 8 coding standardot követjük, ennek betartását pedig a pylinttal ellenőrizzük. A webszerveren belül, fontos, hogy a CAFF fájlokat egy C++-ban írt feldolgozó fogja kezelni. Ennek esetében a SEI CERT C++ coding standard lesz számunkra irányadó. Ehhez pedig a PARASOFT statikus kód elemzőjét vesszük igénybe.

Ez utóbbi, mivel az alkalmazás egy lényegi eleme, illetve komoly veszélyeket is rejt magában egy ilyen feldolgozó, mélyre menő tesztelésnek vetjük majd alá a komponenst. Fuzzingot és memóriahasználati elemzőt is fogunk használni a tesztelés során, hogy dinamikusan működés közben is kapjunk képet arról, hogy mi is történik a háttérben. Fuzzingot az AFL-vel míg a memóriahasználatot a valgrind segítségével fogjuk ellenőrizni.
Ezen túl természetesen a különböző részeket unit tesztekkel is ellenőrizni fogjuk, hogy a különböző kisebb egységek elvárt működéséről is meggyőződhessünk.
