# Bevezetés
# Funkcionális követelmények
felhasználó: regisztrál, bejelentkezik, feltölt, letölt, keres, adatait módosítja, megjegyzést ír
admin (spec. felhasználó): mások adatait módosítani tudja, törölni tud felhasználókat

# Biztonsági követelmények és célok
//4 kategóriába sorolhatjuk őket, CIA és AAA… 

## Bizalmasság (confidentiality)
* A felhasználók személyes adatait csak ők maguk és az adminisztrátorok nézhetik meg. Az adminisztrátorok számára biztosítani kell a megismerhetőséget, moderációs okok miatt.

## Integritás (integrity)
* A felhasználók csak a saját személyes adataikat módosíthatják.

## Elérhetőség (availability)



## Autentikáció (authentication)
* Képeket fel- és letölteni csak bejelentkezés után lehet.


## Autorizáció (authorization)
* Más felhasználó törlése vagy adatainak módosítása admin szerepkörhöz kötött

## Auditálás (auditing)
* A felhasználók tevékenységét naplózni kell.

# Threat assessment
A veszélyek megállapításához a STRIDE keretrendszert használjuk. Először is azonosítsuk az asseteket.

## Assetek megállapítása
A Threat, Risk, Vulnerability Analysis során 3 féle assetet különböztetünk meg:
* Fizikai assetek (hardver, amin a komponensek futnak)
* Emberi assetek (felhasználók és adminok)
* Logikai assetek (CAFF és felhasználói adatbázis és ezek feldolgozói)

[[https://github.com/Pr1styu/SUDOku/blob/1db12a2dc2556e52c4ae24b87d4abaf504e89b57/wiki/dfd_szb.PNG]]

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
