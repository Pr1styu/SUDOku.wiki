# Bevezetés
# Funkcionális követelmények
felhasználó: regisztrál, bejelentkezik, feltölt, letölt, keres, adatait módosítja, megjegyzést ír
admin (spec. felhasználó): mások adatait módosítani tudja, törölni tud felhasználókat

# Biztonsági követelmények és célok
//4 kategóriába sorolhatjuk őket, CIA és AAA… 

## Bizalmasság (confidentiality)
A felhasználók személyes adatait csak ők maguk és az adminisztrátorok nézhetik meg. Az adminisztrátorok számára biztosítani kell a megismerhetőséget, moderációs okok miatt.

## Integritás (integrity)
felhasználók csak a saját személyes adataikat módosíthatják

## Elérhetőség (availability)



## Autentikáció (authentication)
képeket fel- és letölteni csak bejelentkezés után lehet

## Autorizáció (authorization)
más felhasználó törlése vagy adatainak módosítása szerepkörhöz kötött

## Auditálás (auditing)
A felhasználók tevékenységét naplózni kell.

# Threat assessment
//STRIDE keretrendszer blabla szöveg helye

## Assetek megállapítása
//fizikai, emberi, logikai



//adatfolyam diagramon: felhasználók (sima és admin külön), CAFF feldolgozó, authentikációs komponens, Web szerver, Felhasználói (admin felhasználók is)) adatkezelő, felhasználói adatok, CAFF adatkezelő (maguk a  képek és kommentek kezelése), CAFF adatok, hozzáférés-védelmi komponens, esetleg NTP
## Támadó modell kidolgozása
//ez a STRIDE; támadási szcenáriúk = abuse use casek; jó lenne minden kategóriához találni legalább egyet

### Megszemélyesítés (spoofing)

Egy felhasználó megpróbál egy másikat törölni, pedig nem adminisztrátor.
### Hamisítás (tampering)


### Tevékenységek letagadása (repudiation)


### Információ szivárgás (information disclosure)


### Szolgáltatás-megtagadás (denial of service)


### Jogosultsági szint emelése(elevation of privilege)

# Biztonsági funkcionalitások
