# Bevezetés
A feladat egy online áruház készítése, amiben egyedi formátumú (CAFF) animált képeket lehet böngészni. Az alkalmazás egy webszerverből (backend, illetve frontend), valamint a fájlok feldolgozásáért felelős parserből áll. Az elvárt főbb funkcionalitások:
* Felhasználóknak kell tudni regisztrálni és belépni
* Felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* Felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* A rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
Az alkalmazás fejlesztésének fontos része a tervezés, mely során kiemelt jelentősége van a biztonsági szempontoknak.

Először meghatározzuk a rendszerrel szemben támasztott követelményeket (funkcionális, illetve biztonsági). A funkcionális követelményeket UML use case diagrammal dokumentáljuk, a biztonsági követelmények meghatározásához pedig a Threat, Risk, Vulnerability Analysis módszert használjuk. 
A követelmények ismeretében megtervezzük a rendszer architektúráját. A rendszer struktúráját komponens diagramon ábrázoljuk, a viselkedést pedig szekvencia diagramok segítségével szemléltetjük.

Végül terveket készítünk a rendszer tesztelésére, mely magába foglalja a funkcionális, illetve biztonsági tesztelést. A komponenseket külön-külön, illetve a teljes rendszer megfelelő működését is teszteljük.


# Funkcionális követelmények
A rendszerrel szemben támasztott funkcionális követelményeket az alábbi UML use case diagram szemlélteti. A rendszernek kétféle felhasználója van: az általános felhasználó - aki a képeket böngészi, illetve az adminisztrátor. Megközelítésünkben az adminisztrátor minden művelet elvégzésére képes, amelyre az általános felhasználó, viszont ezen kívül egyéb jogokkal is rendelkezik.

Az általános felhasználó (_Felhasználó_) tud regisztrálni, illetve be tud jelentkezni. Bejelentkezést követően CAFF fájlokat tud feltölteni és keresni. A megkeresett fájlokat le tudja tölteni, valamint megjegyzést tud írni hozzájuk. A saját maga által feltöltött fájlokat törölni is tudja.

Az adminisztrátor (_Admin_) minden műveletet el tud végezni, amit az általános felhasználó. Ezen kívül képes más felhasználók törlésére, valamint azok adatainak módosítására is, beleértve a többi felhasználó által feltöltött CAFF fájlok törlését.

![](https://github.com/Pr1styu/SUDOku/blob/main/wiki/szgbizt_usecase.PNG)


# Biztonsági követelmények és célok
A rendszerrel szemben támasztott biztonsági követelményeket hat nagy kategóriába sorolhatjuk: CIA és AAA. A követelményeket ezeknek a kategóriáknak megfelelően határozzuk meg és csoportosítjuk. A biztonsági követelmények alapján meghatározhatók a biztonsági célok.

## Bizalmasság (confidentiality)
* A felhasználók személyes adatait csak ők maguk és az adminisztrátorok nézhetik meg. Az adminisztrátorok számára biztosítani kell a megismerhetőséget, moderációs okok miatt.
* Az adminisztrátorok minden felhasználó személyes adatait megismerhetik, mivel arra moderációs okok miatt szükség van.


## Integritás (integrity)
* A felhasználók csak a saját személyes adataikat módosíthatják.
* Csak az adminisztrátorok jogosultak másik felhasználó adatainak módosítására.


## Elérhetőség (availability)


## Autentikáció (authentication)
* A webalkalmazás használatához regisztráció szükséges.
* Fájlokat feltölteni, letölteni, keresni, törölni, illetve megjegyzést írni hozzájuk csak bejelentkezés után lehet.


## Autorizáció (authorization)
* Más felhasználó törlése vagy adatainak módosítása adminisztrátori szerepkörhöz kötött.

## Auditálás (auditing)
* A felhasználók tevékenységét naplózni kell.

## Biztonsági célok
* Biztonságos adattárolás
* Szerepkör-alapú hozzáférés védelem
* Felhasználói tevékenységek naplózása


# Threat assessment
A veszélyek megállapításához a STRIDE keretrendszert használjuk. Először is azonosítsuk az asseteket.

## Assetek megállapítása
A Threat, Risk, Vulnerability Analysis során 3 féle assetet különböztetünk meg:
* Fizikai assetek
* Emberi assetek
* Logikai assetek

A use case-ek alapján megállapíthatjuk a megvalósításukhoz szükséges asseteket. A rendszer  üzemeltetéséhez szükségünk lesz fizikai assetekre. Egyrészt kelleni fognak szerverek, fizikai gépek, amin a szoftverek futtathatjuk (a szerverek pontos száma méretezési kérdés, aminél a felhasználók számát figyelembe kell vennünk). A távoli elérést biztosítandó, hálózati eszközökre is szükségünk lesz. A use case alapján kétféle emberi assetet tudunk meghatározni: a felhasználó és az adminisztrátor.

A logikai assetek meghatározásához végig kell gondolnunk az egyes use case-ek megvalósításához szükséges adatfolyamot. Távoli elérést a rendszerhez biztosítaní kell, ezért a rendszer felületét böngészőben fogjuk megjeleníteni a felhasználók számára. Mivel minden tevékenység bejelentkezéshez kötött, szükség lesz egy autentikációt megvalósító komponensre. Ennek a komponensnek szüksége van a felhasználók, ezt egy adatbázisban fogjuk tárolni. A felhasználóknak biztosítani kell, hogy megnézhessék, szükség esetén módosíthassák az adataikat. A felhasználók feltölthetnek, letölthetnek CAFF fájlokat, és kommenteket is fűzhetnek az oldalon lévő CAFF fájlokhoz. Ezeket egy külön adatbázisban fogjuk tárolni. Az adatbázisok összeköttetését a webszerverrel és az authentikációs modullal külön logikai komponensek fogják végezni.

Az adaminisztrátor use-case elemezésekor arra jutottunk, hogy az adminisztrátoroknak ugyanarra az assetekre van szükségük, mint a felhasználóknak.
A webszerver az authentikációs komponens rendelkezni fog beépített logolással, így minden tevékenység visszakövethető.
A következő diagrammon látható a rendszer adatfolyam ábrája.

[[https://github.com/Pr1styu/SUDOku/blob/d64f05d1973e4cafd4533253549f6b142e9af9ae/wiki/dfd_szb.PNG]]

## Támadó modell kidolgozása
A támadó modell kidolgozásához számba kell vennünk az egyes assetek potenciális gyengeségeit és az azokra leselkedő veszélyeket. A veszélyforrások rendszerezéséhez segítséget nyújt a STRIDE keretrendszer. 

### Megszemélyesítés (spoofing)

* Egy felhasználó megpróbál egy másikat törölni, pedig nem adminisztrátor.
* Egy felhasználó megpróbál egy másik felhasználó adataihoz hozzáférni, pedig nem adminisztrátor
* Egy felhasználó megpróbál más nevében kommentelni.

### Hamisítás (tampering)

* A támadó modosít egy adatbázisban lévő felhasználót, hogy adminisztrátor privilégiumú legyen.

### Tevékenységek letagadása (repudiation)

* Egy adminisztátor letöröl valakit, és azt később letagadja.

### Információ szivárgás (information disclosure)

* A támadó lehallgatja a kommunikációt a webszerver és egy felhasználó között, így annak személyiséget feltudja venni.

### Szolgáltatás-megtagadás (denial of service)

* A támadó egy botnet használatával DoS támadást índít a rendszer ellen.

### Jogosultsági szint emelése(elevation of privilege)

* Egy felhaszáló megpróbál egy másikat törölni egy adminisztrátor nevében.

# Biztonsági funkcionalitások

A biztonsági követelmények kielégítéséhez többféle biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. A szükséges biztonsági funkcionalitások listáját a biztonsági követelmények és abuse case-ek elemzésével kapjuk meg.

Először is, a rendszer használatához autentikációt kell megvalósítanunk. A tervezett rendszerrel böngészőn keresztül léphetnek interakcióba a felhasználók és adminisztrátorok, érdemes jelszó alapú autentikációt választani.

A rendszer használói alapján kétféle szerepkört tudunk meghatározni: felhasználó és adminisztrátor. Az egyes tevékenységek csak bizonyos szerepkörbe tartozó felhasználók számára elérhetőek, ezért a tevékenységek elvégzése előtt ellenőriznünk kell, hogy az adott felhasználó jogosult-e, pl. az adott felhasználót törölni. Ehhez szerep alapú autorizációs mechanizmust kell implementálnunk.

Az adminisztrátorok hozzáférhetnek személyes adatokhoz, felhasználói fiókokat törölhetnek, moderálhatnak. Az ő (és a többi felhasználó) elszámoltathatóságához fontos a tevékenységek naplózása.

A felhasználók és adminok személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Azért a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk (hashelés és sózás). A felhasználói fiókok biztonságához jelszó policy-t dolgozhatunk ki (pl. hány és milyen típusú karakterből álljon a jelszó, milyen gyakran kelljen cserélni).