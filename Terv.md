# Követelmények
## Bevezetés
A feladat egy online áruház készítése, amiben egyedi formátumú (CAFF) animált képeket lehet böngészni. Az alkalmazás egy webszerverből (backend, illetve frontend), valamint a fájlok feldolgozásáért felelős parserből áll. Az elvárt főbb funkcionalitások:
* Felhasználóknak kell tudni regisztrálni és belépni
* Felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* Felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* A rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
Az alkalmazás fejlesztésének fontos része a tervezés, mely során kiemelt jelentősége van a biztonsági szempontoknak.

Először meghatározzuk a rendszerrel szemben támasztott követelményeket (funkcionális, illetve biztonsági). A funkcionális követelményeket UML use case diagrammal dokumentáljuk, a biztonsági követelmények meghatározásához pedig a Threat, Risk, Vulnerability Analysis módszert használjuk. 
A követelmények ismeretében megtervezzük a rendszer architektúráját. A rendszer struktúráját komponens diagramon ábrázoljuk, a viselkedést pedig szekvencia diagramok segítségével szemléltetjük.

Végül terveket készítünk a rendszer tesztelésére, mely magába foglalja a funkcionális, illetve biztonsági tesztelést. A komponenseket külön-külön, illetve a teljes rendszer megfelelő működését is teszteljük.


## Funkcionális követelmények
A rendszerrel szemben támasztott funkcionális követelményeket az alábbi UML use case diagram szemlélteti. A rendszernek kétféle felhasználója van: az általános felhasználó - aki a képeket böngészi, illetve az adminisztrátor. Megközelítésünkben az adminisztrátor minden művelet elvégzésére képes, amelyre az általános felhasználó, viszont ezen kívül egyéb jogokkal is rendelkezik.

Az általános felhasználó (_Felhasználó_) tud regisztrálni, illetve be tud jelentkezni. Bejelentkezést követően CAFF fájlokat tud feltölteni és keresni. A megkeresett fájlokat le tudja tölteni, valamint megjegyzést tud írni hozzájuk. A saját maga által feltöltött fájlokat törölni is tudja.

Az adminisztrátor (_Admin_) minden műveletet el tud végezni, amit az általános felhasználó. Ezen kívül képes más felhasználók törlésére, valamint azok adatainak módosítására is, beleértve a többi felhasználó által feltöltött CAFF fájlok törlését.

[[https://github.com/Pr1styu/SUDOku/blob/eb13ee8d7b0afaffa7d720a63e11f59d19fb9c88/wiki/szgbizt_usecase.PNG]]

## Biztonsági követelmények és célok
A rendszerrel szemben támasztott biztonsági követelményeket hat nagy kategóriába sorolhatjuk: CIA és AAA. A követelményeket ezeknek a kategóriáknak megfelelően határozzuk meg és csoportosítjuk. A biztonsági követelmények alapján meghatározhatók a biztonsági célok.

### Bizalmasság (confidentiality)
* A felhasználók személyes adatait csak ők maguk és az adminisztrátorok nézhetik meg. Az adminisztrátorok számára biztosítani kell a megismerhetőséget, moderációs okok miatt.
* Az adminisztrátorok minden felhasználó személyes adatait megismerhetik, mivel arra moderációs okok miatt szükség van.

### Integritás (integrity)
* A felhasználók csak a saját személyes adataikat módosíthatják.
* Csak az adminisztrátorok jogosultak másik felhasználó adatainak módosítására.
* A felhasználóknak csak meghatározott CAFF formátumú fájlok feltöltésére van lehetőség, a rendszer kizárólag ezeket fogadja el.

### Elérhetőség (availability)
* A rendszert a felhasználók tetszőleges időben használhatják.

### Autentikáció (authentication)
* A webalkalmazás használatához regisztráció szükséges.
* Fájlokat feltölteni, letölteni, keresni, törölni, illetve megjegyzést írni hozzájuk csak bejelentkezés után lehet.

### Autorizáció (authorization)
* Más felhasználó törlése vagy adatainak módosítása adminisztrátori szerepkörhöz kötött.

### Auditálás (auditing)
* A felhasználók tevékenységét naplózni kell.

### Biztonsági célok
* Biztonságos adattárolás
* Szerepkör-alapú hozzáférés védelem
* Felhasználói tevékenységek naplózása


## Threat assessment
A veszélyek megállapításához a STRIDE keretrendszert használjuk. Először is azonosítsuk az asseteket.

### Assetek megállapítása
A Threat, Risk, Vulnerability Analysis során 3 féle assetet különböztetünk meg:
* Fizikai assetek
* Emberi assetek
* Logikai assetek

A use case-ek alapján megállapíthatjuk a megvalósításukhoz szükséges asseteket. A rendszer  üzemeltetéséhez szükségünk lesz fizikai assetekre. Egyrészt kelleni fognak szerverek, fizikai gépek, amin a szoftverek futtathatjuk. A távoli elérést biztosítandó, hálózati eszközökre is szükségünk lesz. A use case alapján kétféle emberi assetet tudunk meghatározni: a felhasználó és az adminisztrátor.

Távoli elérést a rendszerhez biztosítaní kell, ezért a rendszer felületét böngészőben fogjuk megjeleníteni a felhasználók számára. Mivel minden tevékenység bejelentkezéshez kötött, szükség lesz egy autentikációt megvalósító komponensre a bejelentkezéshez és a regisztrációhoz. Ennek a komponensnek szüksége van a felhasználók adataira, ezt egy adatbázisban fogjuk tárolni. A felhasználóknak biztosítani kell, hogy megnézhessék, szükség esetén módosíthassák az adataikat. A felhasználók feltölthetnek, letölthetnek CAFF fájlokat, és kommenteket is fűzhetnek az oldalon lévő CAFF fájlokhoz. Ezeket egy külön adatbázisban fogjuk tárolni. Az adatbázisok összeköttetését a webszerverrel és az authentikációs modullal külön logikai komponensek fogják végezni.

Az adaminisztrátor use-case elemezésekor arra jutottunk, hogy az adminisztrátoroknak ugyanarra az assetekre van szükségük, mint a felhasználóknak.
A webszerver az authentikációs komponens rendelkezni fog beépített logolással, így minden tevékenység visszakövethető.
A következő diagrammon látható a rendszer adatfolyam ábrája.

[[https://github.com/Pr1styu/SUDOku/blob/d64f05d1973e4cafd4533253549f6b142e9af9ae/wiki/dfd_szb.PNG]]

### Támadó modell kidolgozása
A támadó modell kidolgozásához számba kell vennünk az egyes assetek potenciális gyengeségeit és az azokra leselkedő veszélyeket. A veszélyforrások rendszerezéséhez a STRIDE keretrendszert használjuk. 

#### Megszemélyesítés (spoofing)

* Egy felhasználó megpróbál egy másikat törölni, pedig nem adminisztrátor.
* Egy felhasználó megpróbál egy másik felhasználó adataihoz hozzáférni, pedig nem adminisztrátor
* Egy felhasználó megpróbál más nevében kommentelni.

#### Hamisítás (tampering)

* A támadó modosít egy adatbázisban lévő felhasználót, hogy adminisztrátor privilégiumú legyen.

#### Tevékenységek letagadása (repudiation)

* Egy adminisztátor letöröl valakit, és azt később letagadja.

#### Információ szivárgás (information disclosure)

* A támadó lehallgatja a kommunikációt a webszerver és egy felhasználó között, így annak személyiséget feltudja venni.

#### Szolgáltatás-megtagadás (denial of service)

* A támadó egy botnet használatával DoS támadást índít a rendszer ellen.

#### Jogosultsági szint emelése(elevation of privilege)

* Egy felhaszáló megpróbál egy másikat törölni egy adminisztrátor nevében.

## Biztonsági funkcionalitások

Először is, a rendszer használatához autentikációt kell megvalósítanunk. A tervezett rendszerrel böngészőn keresztül léphetnek interakcióba a felhasználók és adminisztrátorok, itt jelszó alapú autentikációt fogunk használni.

A rendszer használói alapján kétféle szerepkört tudunk meghatározni: felhasználó és adminisztrátor. Az egyes tevékenységek csak bizonyos szerepkörbe tartozó felhasználók számára elérhetőek, ezért a tevékenységek elvégzése előtt ellenőriznünk kell, hogy az adott felhasználó jogosult-e, pl. az adott felhasználót törölni. Ehhez szerep alapú autorizációs mechanizmust fogunk implementálnunk.

Az adminisztrátorok hozzáférhetnek személyes adatokhoz, felhasználói fiókokat törölhetnek, moderálhatnak. Az ő (és a többi felhasználó) elszámoltathatóságához a tevékenységekek naplózásni fogjuk.

A felhasználók és adminok személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Azért a személyes adatokat titkosítani fogjuk a tárolás és az átvitel során, a jelszavakat pedig biztonságosan fogjuk tárolni (hashelés és sózás). A felhasználói fiókok biztonságához jelszó policy-t dolgoztunk ki.

A jelszó policy a következő:
* A jelszónak legalább 8 karakter hosszúnak kell lennie
* A jelszónak tartalmaznia kell legalább egy számot, egy szimbólumot és egy nagy betűt
* A jelszó nem tartalmazhet általános jelszavakat (pl.: password, admin stb)

# Architektúra tervek

Az alábbi komponens diagramon szemléltetjük a rendszer alkotóelemeit, architektúráját és az egyes részek kapcsolatát egymással.

[[https://github.com/Pr1styu/SUDOku/blob/main/wiki/szb_component_d.png]]

## A rendszer struktúrája
A rendszer főszereplője a `Webserver` komponens, ide érkezik be minden felhasználói interakció a biztosított interfészeken keresztül. Mielőtt bármelyik kérés végrehajtásra kerülhetne, mindennek át kell mennie a jogosultságkezelő `Auth` komponensen, ami ellenőrzi egyrészt a jelszavakat is, valamint a felhasználók szerepkörei szerint engedélyez vagy blokkol kéréseket.

A rendszerhez tartozik két külön adatbázis: a `User db` szolgál a felhasználó adatok tárolására, a `CAFF db` pedig a szerveren található CAFF állományok tárhelye. Ezeknek a kezelésére szolgál a `Webserver`ben található `User data handler` és `CAFF data handler` komponens, melyek minden műveletet naplóznak a `Log`ba, hogy az esetleges gyanús történéseket később vissza lehessen fejteni.

A CAFF fájlok feldolgozására a natív `CAFF processor` komponensünk szolgál, amivel a `Webserver` fog kommunikálni közvetlenül.

### Interfészek
A fenti ábrán megfigyelhető, hogy számos interfészt definiáltunk a rendszerhez, ezek a következők:
  - **Create user account:** lehetőségünk van új felhasználót létrehozni.
  - **Login:** ezen keresztül lehet belépni a rendszerbe, a megfelelő azonosítási lépéseket követően.
  - **Upload CAFF file:** a felhasználók a saját accountjukhoz rendelve feltölthetnek CAFF fájlokat az adatbázisba.
  - **Download CAFF file:** a felhasználók letölthetik a saját CAFF fájljaikat, tehát ez a funkció magában foglal egy fontos ellenőrzési műveletet is.
  - **Search CAFF file:** a feltöltött fájlok közt lehet keresni.
  - **Delete CAFF file:** a felhasználó kitörölheti a saját CAFF fájljait.
  - **Make new comment:** a fájlokhoz lehet kommenteket csatolni.
  - **Edit user data:** a felhasználók módosíthatják a saját adataikat.
  - **Delete user data:** a felhasználók törölhetik a saját adataikat/fiókjukat.

Természetesen az admin szerepkörben lévő felhasználók nemcsak saját, hanem mindenki fájljaihoz hozzáférhetnek.

## Biztonságkritikus komponensek
Azon komponenesekhez, amik biztonságkritikus műveletet hajtanak végre vagy személyes adatot kezelnek UMLsec annotációkat vettünk fel és részleteztük, hogy hogyan tervezünk ezekről a kérdésekről gondoskodni.

Az adathozzáféréseket minden esetben authentikáció fogja megelőzni, melynek során a felhasználók egy access tokent kapnak, és a token tartalmazza a felhasználó szerepkörét is. Ilyen módon mindenki csak azokhoz a fájlokhoz férhet hozzá, melyek a szerepkör szerint hozzájuk tartoznak.

## A rendszer viselkedése
A rendszer viselkedésének bemutatásához szekvenciadiagramokat használunk. Nagyjából minden use-casehez egy diagram készült, ami megmutatja a rendszer komponenseinek  interakcióját normális és kivételes esetekben is.

**Megjegyzések:**
* _Ha naplózás készül egy adott komponensben, akkor azt UML megjegyzésként jelezzük_
* _A webszerver egy nagy komponens, aminél nem garantálunk teljeskörű naplózást, így ennél nem jelezzük a naplózást_
* _A felhasználói adatkezelő minden esetben a felhasználói adatbázissal lép kapcsolatba, a CAFF adatkezelő pedig a CAFF adatbázissal, az egyszerűsítés kedvéért ez nem látszik a szekvenciadiagramokon_

### 1. Felhasználó regisztráció

A felhasználó a webes kliensről hívja a webszervert a regisztrációs formban megadott adatokkal. A webszerver meghívja az autentikációs komponenst a feldolgozott adatokkal. Az autentikációs komponens pedig a felhasználói adatkezelőtől megkérdezi, hogy van-e már olyan felhasználó, akinek az adatai (tulajdonképpen a megadott felhasználónév) szerepel-e már a felhasználói adatokat tároló táblában az adatbázisban. Ha igen, akkor erről értesíti az autentikációs komponenst, ami pedig a webszervert, ami végül visszaküldi a sikertelen regisztrációs üzenetet a felhasználói klienshez. Ha az adatbázisban nem szerepel az adat, akkor hasonló a működés, de a sikeres regisztrációs üzenetet küldjük végig a komponenseken keresztül, majd végül a felhasználónak.

_Felhasználó regisztráció szekvenciadiagramja:_
![01_User_Reg](https://user-images.githubusercontent.com/32219422/137576703-d0564d24-127b-41dd-810c-afa49c7ae348.PNG)


### 2. Felhasználó bejelentkezés

Hasonló a folyamat a regisztrációhoz, csak most nem létező felhasználói adatok esetén küldünk vissza a felhasználónak sikertelen bejelentkezés üzenetet. Ha létezik a felhasználó akkor a következő lépés a jelszó ellenőrzése. Helytelen jelszó esetén sikertelen a bejelentkezés, helyes jelszó esetén pedig sikeres. Ekkor a webszerver a felhasználónak ad egy access tokent, amivel később azonosítani tudja magát.

_Felhasználó bejelentkezés szekvenciadiagramja:_
![02_User_Login](https://github.com/Pr1styu/SUDOku/blob/main/wiki/User%20login(1).png)


### 3. CAFF Fájl feltöltés

A webszerver felé indít a kliens egy fájl feltöltés kérést, ahol a fájl mellett egy access tokent is küldünk. A token alapján ellenőrízzük, hogy a felhasználó be van-e jelentkezve (ha például üres a token vagy helytelen, akkor tudjuk, hogy nincs). Ha a felhasználó be van jelentkezve, akkor a webszerver megkezdi az új fájl hozzáadása folyamatot, a CAFF adatkezelő komponenshez fordul ennek elvégzéséhez. A fájl feltöltése után jelezzük a kliensnek a sikeres fájl feltöltést.

_CAFF Fájl feltöltés szekvenciadiagramja:_
![03_Upload](https://user-images.githubusercontent.com/32219422/137576807-a8ab9aa2-6c26-42a4-9e8e-527be3ea5ae7.PNG)


### 4. CAFF Fájl letöltés

Hasonló a működés a letöltéshez. Itt is csak bejelentkezett felhasználó tud letölteni. A letöltéshez szükség van a fájl azonosítójának megadására is. Sikeres letöltés esetén a kliensnek az üzeneten kívül magát a fájlt is visszajuttatjuk.

_CAFF Fájl letöltés szekvenciadiagramja:_
![04_Download](https://github.com/Pr1styu/SUDOku/blob/main/wiki/Download%20Caff%20File.png)


### 5. CAFF Fájl keresés

A CAFF fájl keresés a keresési kritériumok alapján történő szűrésen felül a megjelenítést is magában foglalja. A CAFF adatkezelőtől lekérjük a szűrési feltételeknek megfelelő fájlokat (ami itt a CAFF adatábázishoz fordul a háttérben), ezután a megjelenítéshez szükséges animációs fájlokat generáljuk a lekérdezett CAFF fájlokból. Ez a művelet a CAFF feldolgozó segítségével történik, ami az előnézet generálását hajtja végre (natív komponens). Az előnézet már a böngésző számára is megjeleníthető tartalmat, .gif kiterjesztésű fájlt jelent. Ilyen .gif fájlok listáját juttatjuk vissza a keresés végén a kliensoldalra, valamint jelenítjük meg a felhasználó számára.

_CAFF Fájl keresés szekvenciadiagramja:_
![05_Search](https://github.com/Pr1styu/SUDOku/blob/main/wiki/Search%20Caff%20file.png)


### 6. CAFF Fájl törlés
CAFF fájl törlést kizárólag regisztrált, bejelentkezett felhasználó tud kezdeményezni, és a felhasználói adatkezelő a felhasználó szerepkörétől függően engedélyezi a saját, valamint nem saját fájl törlését. Kizárólag adminisztrátor tud törölni nem saját maga által feltöltött fájlt, ezt jelenítettük meg az alsó alt blokkon.

_CAFF Fájl törlés szekvenciadiagramja:_
![06_Delete](https://github.com/Pr1styu/SUDOku/blob/main/wiki/Delete%20Caff%20File.png)


### 7. Kommentelés

Adott CAFF fájlhoz történő kommentelés bejelentkezett felhasználók számára elérhető funkció. Az új komment hozzáadás kérést a webszerveren végrehajtva az autentikációs komponens validálja a kéréssel küldött access tokent, majd a CAFF adatkezelő hozzáadja az adott fájl azonosító és felhasználói adatok alapján a kommentet az adatbázishoz. Különböző ellenőrzések, validációk nem szerepelnek a szekvencia diagramon, természetesen a megvalósítás során számos ellenőrzést kell végrehajtani ezen felhasználási eset egyes lépéseinél.

_Kommentelés szekvenciadiagramja:_
![07_Comment](https://user-images.githubusercontent.com/32219422/137576828-df2c7447-3828-4035-b549-746740919a1d.PNG)


### 8. Felhasználói adatok módosítása

A bejelentkezett felhasználó tudja módosítani a regisztráció során megadott adatait. A regisztrált felhasználók kizárólag a saját maguk felhasználói fiókjához tartozó adatokat tudják módosítani, míg az adminisztrátorok (adminisztrátor szerepkörrel rendelkező regisztrált felhasználók) az összes felhasználó adatait tudják módosítani. Ennél a műveletnél a webszerveren végrehajtott kérésnél az autentikációs komponens, és a felhasználói adatkezelő komponensek között történik interakció, majd sikeres műveletvégrehajtásnál perzisztálásra kerül a kérésben leírt, frissített felhasználó adathalmaz.

_Felhasználói adatok módosításának szekvenciadiagramja:_
![08_User_Mod](https://user-images.githubusercontent.com/32219422/137576833-b17d3eb8-69b0-4826-aba6-b70db66bd62b.PNG)


### 9. Felhasználó törlése

Felhasználókat törölni kizárólag adminisztrátorok tudnak (természetesen bejelentkezés után), ezért ennél a műveletnél a webszerverhez érkezett kérés után az autentikációs komponenshez fordulunk, majd sikeres bejelentkezés után a felhasználói adatkezelőhöz intézett hívásokkal végrehajtjuk a felhasználói fiók törlését (felhasználói adatbázisból való törlését).

_Felhasználó törlésének szekvenciadiagramja:_
![09_User_Delete](https://user-images.githubusercontent.com/32219422/137576834-adce0644-511e-4847-8185-44bfab451758.PNG)

A következő fejezetekben az általunk fejleszteni kívánt komponensek tesztelési terveik olvashatók.

# Tesztelési terv

## Natív komponens (C++)
A natív komponens statikus teszteléséhez a következő eszközöket használjuk:
* CLion static analysis tool
* Sonarqube

A dinamikus teszteléshez pedig:
* Valgrind (memóriaszivárgás ellen)

## Backend komponensek (Java Spring)
* Az egyes szerveroldali komponensek működésének helyességét egységtesztekkel szeretnénk belátni, valamint amennyiben szükség van rá (például több module, szolgáltatás esetén) integrációs teszteket is alkalmazunk.
* Biztonsági aspektusokat szem előtt tartva használni tervezzük a SpotBugs és Sonarqube statikus kódelemzési eszközöket, valamint a modern IntelliJ IDEA fejlesztői környezetben implementáljuk a szerveroldali alkalmazást, így kvázi Coding Standardként a beépített kódminőséget javító intelmeket, valamint a CheckStyle-IDEA plugin iránymutatásait követjük, ezzel egyszerre megfontoljuk a Sonar JavaCode Quality and Code Security elemzéseit is.

## Frontend komponens (React)
Ebben a komponensben nem használunk automatizált teszteket. A követelmények alapján létrehozunk egy ellenőrző listát (ami példa folyamatokat ír le különböző feltételekkel), amit manuálisan végigfutva (miközben a lépéseket végrehajtjuk) teszteljük az elvárt működést.
A Coding Standard betartásáért az ESLintet használjuk, ami segít a jól bevált Javascriptes best-practice-ek és irányelvek betartásához, továbbá az ehhez csatolható Prettier nevű kód formázót.
