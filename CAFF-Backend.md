# Fejlesztési metodológia
A szerveroldali fejlesztés iteratívan történt, elsőként egy szerveroldali komponens, egy monolitikus SpringBoot alkalmazás került
elkészítésre, amelyben egy egyszerű CAFF adatmodell, az egyes szerveroldali
komponensek rétegeinek kialakítása, a REST API alapvető CRUD műveletei,
felhasználókezelés, http basic hitelesítés készült el.
A frontend és backend szinkronizációját és az együttműködést, konzisztenciát elősegítendő
alkalmaztunk egy REST API-t bemutató, dokumentáló felületet, az OpenAPI specifikációt megvalósító Swagger UI-t, melyet a
Springfox könyvtár generált az alkalmazáshoz. Ez tette elérhetővé, tesztelhetővé az endpointokat a
Swagger UI-on keresztül már ebben a kezdeti fázisban. Ezáltal váltak párhuzamosan fejleszthetővé és implementálhatóvá a különböző funkciók,
felhasználói szcenáriók.
Megemlítendő, hogy a szerveroldalon a fejlesztés későbbi szakaszában kialakításra került két profil
a rendszerhez: a dev profile az egyszerűbb autentikációt várta statikusan betöltött felhasználókkal, míg a
bevezetett prod profile szolgált a rendszer bonyolultabb, OAuth2 szabványt megvalósító authorizációs
szerver és elosztott felhasználókezelés, valamint a JWT token alkalmazására. A két profil
kényelmesebbé tette a tesztelést is azáltal, hogy a funkcionális követelmények műveletei alapszinten
(mint például: hozzáadás, törlés, beszúrás, kommunikáció) tesztelhetővé váltak a fejlesztés korai
szakaszában is JWT nélkül.
# Architektúra
![Architektúra](https://github.com/Pr1styu/SUDOku/blob/main/wiki/arch.drawio.png)

A végleges rendszer az ábrán látható felépítéssel rendelkezik.
A CAFF Service SpringBoot komponens felelős a CAFF fájlok kezeléséért, feldolgozásáért és tárolásáért.
Az Auth-server pedig egy szabványos OAuth2 authorizációs szervert megvalósító komponens, amely egy nagyon naprakész projekt, a Spring Authorization Server köré épül. Az új Spring Security technológiai stack felhasználásával gondoskodik a felhasználó-kezelésről, JWT tokenek kiállításáról, valamint a hitelesítés és hozzáféréskezelésben vesz részt, emellett lehetővé teszi a szerepkör és jogosultság-alapú biztonság alkalmazását a rendszerünkben.
Mindkét komponens saját elszeparált adatbázissal rendelkezik és REST API-n keresztül kommunikál a kliensoldali React alkalmazással.
## Projekt struktúra
A fejlesztés során kialakításra kerül a multi-module konfiguráció a Gradle buildrendszerhez (common, auth-server és caff-service modulok), s a lokális fejlesztőkörnyezethez hozzácsatoltuk a Sonarqube-ot a SonarLint plugin alkalmazásával, továbbá a GitHubon is létrehoztunk 'CI' jobot, mely minden commit beküldésével triggereli az automatizált teszteket és a Sonar elemzését is.
## Rétegezés
A SpringBoot alkalmazások belső felépítésének kialakítása a [Presentation-Domain-Data](https://martinfowler.com/bliki/PresentationDomainDataLayering.html) mintát követik, bizonyos egyedi megoldásokat alkalmazva.
Az data package-ben található domain package alatt az egyes adatbázis entitások osztályai
találhatók. Az ORM leképezésre és az adatbázismodell megvalósítására a Spring Data JPA projektet
használtuk. Ez egyrészt a Hibernate JPA implementációt nyújtja az objektumok adatbázisba való
leképezésére, másrészt a Spring Data funkcionalitását, hogy a teljes adatelérési réteg egyszerűen és gyorsan
implementálható legyen. A data package tartalmazza az egyes Repository interfészeket, melyek
implementációit a Spring Data készítette el kódgenerálással.
Az üzleti logikai réteg a service package által került megvalósításra mindkét komponensben. Az
egyes Service osztályok felelősek a főbb funkciók megvalósításáért, valamint az adatelérési réteg
összekötéséért a megjelenítési réteggel: a controllerekkel és az egyes leképezéseket kezelő
osztályokkal. Ez főként a Spring keretrendszer segítségével, függőséginjektálással történik.
A presentation package tartalmazza a Spring REST API-t megvalósító Controller osztályokat (controller pacakge),
valamint a data transfer object (DTO) mintát használó osztályokat (dto pacakge), valamint az ehhez kapcsolódó
entitás-DTO leképezéseket megvalósító metódusokat (mapping pacakge), mely szintén kódgenerálással történik, a MapStruct eszköz
felhasználásával.
A config package általános konfigurációkat tartalmaz (például biztonsághoz kapcsolódó
beállítások, különböző keretrendszert vezérlő konfigurációs Beanek formájában), azzal a különbséggel,
hogy az auth-server komponens esetén a legfontosabb funkció, tehát az OAuth2
authorizációs szerver funkcionalitásai is itt kerülnek definiálásra.
## REST API
A tervezett REST API a Swagger UI-ról:
![Caff-Controller](https://github.com/Pr1styu/SUDOku/blob/main/wiki/caff-controller.jpg)

![User-Controller](https://github.com/Pr1styu/SUDOku/blob/main/wiki/user-controller.jpg)

Az alkalmazás kialakítása során követtük a REST konvencióit, és HTTP metódusokra képeztük le
az egyes erőforrásokkal végezhető műveleteket. A végpontok mindegyike védett, nem hitelesített felhasználó számára csak a regisztrációs végpont elérhető.
## Adatmodell
![caff-db](https://github.com/Pr1styu/SUDOku/blob/main/wiki/caff-db.jpg)

A CAFF fájlok reprezentálására egy egyszerű JPA entitást vettünk fel, melyhez a kommentek tárolására a Comment entitás tartozik.
Az adatbázis modellt vizualizáló diagram az alkalmazott fejlesztőkörnyezetből, az IntelliJ IDEAból
került legenerálására a beépített Persistence View-ból. Ez az eszköz nem szabványos ER megjelenítő,
azonban egy könnyen érthető és igényes megjelenítésű diagramot készít.
A szoftver mindkét komponense a H2 adatbázist használja. Nem éreztük szükségét más adatbázis
termék alkalmazásának, mert az authorizációs szerver viszonylag ritkán kerül újraindításra, a Caff
Service komponens pedig fájlba menti el az in-memory adatbázis által perzisztált adatot az alkalmazás
leállása előtt. (Természetesen éles környezetben mindenképp teljesértékű adatbáziskezelőt használnánk mind biztonsági mind
teljesítményi okokból kifolyólag.)
# Naplózás
A naplófájlokat az egyes komponensekhez az audit mappa alá tároljuk. Ez tartalmazza az egyes klienshívásokhoz tartozó naplóbejegyzéseket, melyek mind a CAFF fájlokhoz mind az egyes adatbázisműveletekhez definiálva lettek.
# CAFF Feldolgozó
A CAFF fájlokat és a feldolgozásukkal generált előnézetet és metaadatokat az adatbázisban tároljuk, nem a fájlrendszerben.
A CAFF feldolgozásra azt a megközelítést választottuk, hogy a feldolgozásuk idejére generálunk egy véletlen nevet, amivel lementjük a fájlrendszerbe.
Ezt követően a megfelelően felparaméterezett natív komponenst meghívjuk, majd a létrehozott "kimeneti" fájlokat visszaolvassuk és kivonjuk a szükséges adatokat belőlük.
Ezzel szándékunk szerint megnehezítjük a különböző command injection típusú támadásokat, hiszen elimináljuk a felhasználó által megadható adatok beillesztését a natív komponens inputjába/paraméterei közül, illetőleg a bináris adatbázisban való tárolásával valamelyest nehezítünk az elérhetőségén.
A feldolgozás során valamennyi lépést naplózunk, valamint a natív program kimenetét is megtartjuk ellenőrzés, nyomonkövethetőség céljából.

# Biztonsági megfontolások
Hitelesítési folyamat megvalósítására a Spring Authorization Server projektet használtuk.
A [Spring Authorization Server](https://github.com/spring-projects/spring-authorization-server) a Spring keretrendszer egyik legfrissebb nyílt forráskódú projektje, mely
támogatást nyújt az OAuth 2.1 Authorization Framework funkcióinak megvalósításához és OpenID
Connect 1.0 protokoll bizonyos elemeit is tartalmazza.
Ezen projekt felhasználásával tehát a Java világban elterjedt Springes ökoszisztéma teljes
integrációjával lehet szabványos OAuth2 authorizációt és authentikációt megvalósítani.

A webalkalmazás funkcióinak biztosítására egyrészt a bejelentkezési folyamat, authentikáció
biztosítására az OAuth2 Authorization Code Grant megvalósítását választottuk, valamint a hozzáféréskezelés
szerep és jogosultság-alapú megközelítéssel történt. Ezt a UserRole és UserPermission
osztályok látják el.
Az alkalmazás védelméről a Spring Security modul gondoskodik, melynek része az általános
sebezhetőségek elleni készültség, így például SQL injection és CSRF védelmet biztosít, amelyeket mi is konfiguráltunk és alkalmazunk.
A SecurityConfig osztályok tartalmazzák a biztonsági konfigurációt a HttpSecurity DSL
testreszabásával.
Az Authorization Code flow által megszerzett JWT token tartalmaz egyedi claim-eket, melyeket a
caff-service-ben használunk. A JWT aláírására asszimetrikus kulcspárt generál az Auth-server, így a
caff-service a publikus kulcs lekérése után lokálisan tudja validálni a tokent és elvégezni az egyes
biztonsághoz kapcsolódó műveleteket.
A HTTPS kapcsolatot a kliensalkalmazásban konfiguráltuk lokálisan, önaláírt tanúsítvánnyal. Éles környezetben természetesen megfelelő módon történő tanúsítványok beszerzésére van szükség.
Az adatbázisban tárolt jelszavakat a BCrypt beépített enkóderével kódoltuk.

# Tesztelés
A backendet alapos tesztelésnek vetettük alá, hogy minden egyes hibalehetőséget kiaknázhassunk. A teszteket úgy építettük fel, hogy a Repository-k szintjéről indulunk unit testekkel, utána teszteljük a Service-t, amiben a használt (már letesztelt) Repository mockolva van, végül pedig elérkezünk a Controller szintjére, ahol már a Service is mockolva van.

A backend megfelelő működésének belátására a következő teszteket használtuk:

## CAFF Service
### CAFFRepositoryTest
#### Inicializáció
A tesztek működéséhez írtunk egy init blokkot, ami előkészíti az adatbázist a megfelelő adatokkal.

Mindenekelőtt egy törléssel indítunk, hogy az egyes tesztek végeredményei ne befolyásolják a többi tesztet, majd hozzáadunk 3 tesztfájlt a repository-hoz.

#### Tesztek
  1. *testFindByName()*: ellenőrizzük, hogy névre történő szűrés esetén a megfelelő rekordot adja vissza.
  1. *testFindAll()*: megnézzük, hogy a `findAll()` visszaadja-e mindhárom tesztadatot.
  1. *testRemove()*: megvizsgáljuk, hogy törlés után eltűnik-e az elem.
  1. *testInsert()*: új rekord beszúrása esetén eggyel hosszabb listánk kell, hogy legyen.
  1. *testFindByMetadata()*: metadatára való szűrés esetén mindegyik rekordot vissza kell kapnunk.

### CommentRepositoryTest
#### Inicializáció
Itt is szükség volt egy minimális repo előkészítésre néhány kommenttel és CAFF fájllal.

#### Tesztek
  1. *testFindByText()*: ellenőrizzük, hogy `text` attribútumra történő szűrés esetén a megfelelő rekordot adja vissza.
  1. *testFindAll()*: megnézzük, hogy a `findAll()` visszaadja-e mindhárom tesztadatot.
  1. *testRemove()*: megvizsgáljuk, hogy törlés után eltűnik-e az elem.
  1. *testInsert()*: új rekord beszúrása esetén eggyel hosszabb listánk kell, hogy legyen.
  1. *testFindAllByCaffFileId()*: megnézzük, hogy a hozzárendelt CAFF id-k alapján visszakapjuk-e az összes hozzárendelt kommentet.

### CAFFServiceTest
#### Inicializáció
Mivel feljebb ugrottunk egy réteget, itt már a repository-t lehet mockolni, így egy hosszasabb előkészítő metódust írtunk, ami az összes tesztet felkészíti a különböző service hívásokra. Itt több különböző mérető CAFF listát is kellett készíteniünk az adatmanipulációs lekérdezések miatt.

A repository mockoláson kívül történik még itt egy fontos ellenőrzés is, mégpedig a `CaffProcessor` tesztelése. Funkciójánál fogva úgy éreztük, hogy tökéletesen meg tudunk győződni a helyes működésről azáltal, hogy a metaadatokat vizsgáljuk meg, hogy helyesen parse-olta-e. Ha itt a feldolgozás bármely szakaszán hiba lépne fel, a teszt automatikusan elbukna, pl. egy helytelen JSON formátumtól.

#### Tesztek
  1. *testFindById()*: id alapján történő lekérdezéshez ellenőrizzük, hogy a megfelelő adatot kapjuk-e vissza.
  1. *testMetaData()*: lekérdezzük az egyik CAFF fájlt, és megnézzük, hogy a megfelelő metaadatok vannak-e benne. Az ellenőrzéshez lista helyett halmazt használunk, mert a sorrendiség nem fontos ebben a kérdésben.
  1. *testCRUD()*: ebben a tesztben az alapvető CRUD műveleteket teszteljük, azaz létrehozunk és lementünk egy új fájlt, vagy törlünk bizonyos elemeket.
  1. *testSearchByMetaData()*: metaadat alapján kérdezünk le CAFF fájlokat, és ellenőrizzük, hogy visszakapjuk-e az összeset (mivel a tesztfájlok mindegyike ugyanazzal a metadata résszel rendelkezik).
  1. *shouldDeleteOwnFileAsAdmin()*: adminként próbálunk saját fájlt törölni. A műveletnek sikeresnek kell lennie.
  1. *shouldDeleteOthersFileAsAdmin()*: adminként mások fájljait is tudnunk kell törölni.
  1. *shouldDeleteOwnFile()*: most nem admin szerepkörrel törlünk fájlt, s mivel a sajátunk az, így ennek is mennie kell.
  1. *shouldFailOnDeleteOthersFile()*: nem adminként mások fájljait nem tudjuk törölni.
  1. *shouldThrowCaffFileNotFoundException()*: ha olyan id-val akarunk CAFF fájlt törölni, amivel nincs egy se lementve, `CaffFileNotFoundException`t kell kapnunk.

### CommentServiceTest
#### Inicializáció
A CAFFService-hez hasonlatosan itt is mockoljuk azokat a funkcionalitásokat, melyeket már teszteltünk a korábbi komponens-specifikus unit tesztekben.

Ez esetben nemcsak a `CommentRepository`-t, hanem a `CAFFRepository`-t is mockolnunk kell, mert mindkettőre épít a `CommentService`. Itt az alap teszt CAFF fájlokkal mockoltuk be a `CAFFRepository`-t, és mellette felvettünk 3 kommentet a `CommentRepository`-ban az első CAFF-hoz.

#### Tesztek
  1. *testGetAllCommentsForCaffFile()*: itt az 1. CAFF fájlhoz vissza kell kapnunk az összes kommentet (3 db), viszont bármi egyéb id esetén üres listát kapunk.
  1. *testAddCommentToCaffFile()*: a komment hozzáadásnak sikeresnek kell lennie.
  1. *testTryAddCommentToNonExistingCaffFile()*: nem létező id-hez nem tudunk kommentet adni, ekkor a service hamissal tér vissza.

### CAFFControllerTest
Controller szinten már a service-eket is mockolva használjuk, viszont a HTTP hívások valódiak lesznek.

#### Tesztek
  1. *shouldListAllFiles()*: a `CAFFService`-nél mockoljuk hogy a releváns metódusa milyen CAFF listát adjon vissza, majd meghívjuk erre a végpontot.
  1. *shouldReturnCaffById()*: a service-ben mockoljuk az entitást, melyet az API végpont ezután vissza is ad, ha a megfelelő id-val hívjuk.
  1. *should404WhenMissingFile()*: nem létező CAFF fájl azonosító esetén 404 errort várunk a Controllertől.
  1. *shouldReturnBadRequestForUpload()*: ebben a tesztben szándékosan nem mockoljuk a mentést a service-ben, és ennek megfelelően az API-tól bad requestet várunk.
  1. *shouldUploadSuccessfully()*: az előző teszttel ellentétben itt megtörténik a mock, ezért sikeresnek kell lennie az API hívásnak is, azaz HTTP 201-et kell kapnunk.
  1. *shouldDownloadCaff()*: a megfelelő CAFF fájl mockolása után sikeres letöltést kell tudnunk végrehajtani.
  1. *shouldDeleteFileAsAdmin()*: adminként bármilyen fájl törlését végre kell tudnunk hajtani.
  1. *shouldDeleteOwnFile()*: admin szerepkör nélkül a saját fájlunkat tudnunk kell törölni. Ehhez beállítottuk a megfelelő id-t a tulajdonviszonyokhoz.
  1. *shouldFailOnDeleteOthersFile()*: mások fájljait nem törölhetjük, ha nem vagyunk adminok.
  1. *shouldReturnCaffByMetadata()*: metaadattal történő szűrés esetén vissza kell kapnunk a `CAFFService`-től az előzetesen bemockolt 3 tesztfájlt.
  1. *shouldReturnCommentsForCaffFile()*: itt a `CommentServiceTest`-hez hasonlóan az 1. CAFF-hoz bemockoltunk 3 kommentet. Ezeket vissza kell kapnunk az API-tól.
  1. *shouldAddCommentSuccessfully()*: authentikált felhasználó tud kommentet fűzni a CAFF fájlokhoz.
  1. *shouldReturnNotFoundWhenAddingComment()*: nem található CAFF fájl id esetén a kommentlekérdezés is 404-et fog adni.

## Auth Server
### UserRepositoryTest
#### Inicializáció
Ahogy a korábbi repository teszteknél is, itt is előkészítettük az adatbázist 2 userrel.

#### Tesztek
  1. *testFindByUsername()*: ellenőrizzük, hogy felhasználónévre történő szűrés esetén a megfelelő usert adja-e vissza.
  1. *testFindAll()*: megnézzük, hogy a `findAll()` visszaadja-e mindkét felhasználót.
  1. *testRemove()*: megvizsgáljuk, hogy törlés után csak 1 felhasználónk marad.
  1. *testInsert()*: új felhasználó felvétele esetén 3-an kell, hogy legyenek.

## TestSecurityConfig
Ahhoz, hogy a biztonsági követelményeink ne szabjanak gátat a tesztelésnek, egy konfigurációs osztály segítségével biztosítottuk, hogy lehessen authentikált felhasználókat mockolni a tesztekben, lehessen azonosítót csatolni hozzájuk és össze lehessen kötni a mockolt id-kat `UserRole`-okkal. Ezen felül a szükséges esetekben JWT-t is tudunk csatolni a HTTP kérések headerjei közé, hogy ne kapjunk 403 HTTP státuszt.

Ezeket a Service tesztekben és a Controller tesztekben használjuk ki.

## Lefedettség

A CAFF-Service lefedettsége 75%, ám ebben vannak konfigurációs osztályok, amik nélkül ez az érték nagyobb.

Az authorizációs szerver tesztelése az erőforrás szerver és a frontend segítségével történt. Az authorizációs szerver egy szabványos megoldás, így annak  tesztelése a Spring Auhtorization Server projektben a könyvtár készítői által már el lett végezve.

## Sonarqube

A Sonarqube egy nagyon hasznos statikus analízis eszköz volt a fejlesztés során. Sok kis hibát észrevett és még egy-két biztonsági javítást is ajánlott. A Sonarqube ajánlasait figyelembe vettük és azok alapján javítottuk a kódunkat. A fejlesztés végére minden hibár sikerült kijavítanunk, ahogyan az látható is az alábbi képen.

[[https://github.com/Pr1styu/SUDOku/blob/357936e23c3b301ff5f8efe2c6ce1cebc65fa679/wiki/sonar.PNG]]