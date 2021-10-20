
# A rendszer struktúrája
`TODO` BDD/IBD, felhasználói interfészeket össze kell gyűjteni (mit tud csinálni)

# A rendszer viselkedése
A rendszer viselkedésének bemutatásához szekvenciadiagramokat használunk. Nagyjából minden use-casehez egy diagram készült, ami megmutatja a rendszer komponenseinek  interakcióját normális és kivételes esetekben is.

**Megjegyzések:**
* _Ha naplózás készül egy adott komponensben, akkor azt UML megjegyzésként jelezzük_
* _A webszerver egy nagy komponens, aminél nem garantálunk teljeskörű naplózást, így ennél nem jelezzük a naplózást_
* _A felhasználói adatkezelő minden esetben a felhasználói adatbázissal lép kapcsolatba, a CAFF adatkezelő pedig a CAFF adatbázissal, az egyszerűsítés kedvéért ez nem látszik a szekvenciadiagramokon_

## 1. Felhasználó regisztráció

A felhasználó a webes kliensről hívja a webszervert a regisztrációs formban megadott adatokkal. A webszerver meghívja az autentikációs komponenst a feldolgozott adatokkal. Az autentikációs komponens pedig a felhasználói adatkezelőtől megkérdezi, hogy van-e már olyan felhasználó, akinek az adatai (tulajdonképpen a megadott felhasználónév) szerepel-e már a felhasználói adatokat tároló táblában az adatbázisban. Ha igen, akkor erről értesíti az autentikációs komponenst, ami pedig a webszervert, ami végül visszaküldi a sikertelen regisztrációs üzenetet a felhasználói klienshez. Ha az adatbázisban nem szerepel az adat, akkor hasonló a működés, de a sikeres regisztrációs üzenetet küldjük végig a komponenseken keresztül, majd végül a felhasználónak.

_Felhasználó regisztráció szekvenciadiagramja:_
![01_User_Reg](https://user-images.githubusercontent.com/32219422/137576703-d0564d24-127b-41dd-810c-afa49c7ae348.PNG)


## 2. Felhasználó bejelentkezés

Hasonló a folyamat a regisztrációhoz, csak most nem létező felhasználói adatok esetén küldünk vissza a felhasználónak sikertelen bejelentkezés üzenetet. Ha létezik a felhasználó akkor a következő lépés a jelszó ellenőrzése. Helytelen jelszó esetén sikertelen a bejelentkezés, helyes jelszó esetén pedig sikeres. Ekkor a webszerver a felhasználónak ad egy access tokent, amivel később azonosítani tudja magát.

_Felhasználó bejelentkezés szekvenciadiagramja:_
![02_User_Login](https://user-images.githubusercontent.com/32219422/137576804-191d74a2-3f4d-4b5a-b53d-68838d8d9dd1.PNG)


## 3. CAFF Fájl feltöltés

A webszerver felé indít a kliens egy fájl feltöltés kérést, ahol a fájl mellett egy access tokent is küldünk. A token alapján ellenőrízzük, hogy a felhasználó be van-e jelentkezve (ha például üres a token vagy helytelen, akkor tudjuk, hogy nincs). Ha a felhasználó be van jelentkezve, akkor a webszerver megkezdi az új fájl hozzáadása folyamatot, a CAFF adatkezelő komponenshez fordul ennek elvégzéséhez. A fájl feltöltése után jelezzük a kliensnek a sikeres fájl feltöltést.

_CAFF Fájl feltöltés szekvenciadiagramja:_
![03_Upload](https://user-images.githubusercontent.com/32219422/137576807-a8ab9aa2-6c26-42a4-9e8e-527be3ea5ae7.PNG)


## 4. CAFF Fájl letöltés

Hasonló a működés a letöltéshez. Itt is csak bejelentkezett felhasználó tud letölteni. A letöltéshez szükség van a fájl azonosítójának megadására is. Sikeres letöltés esetén a kliensnek az üzeneten kívül magát a fájlt is visszajuttatjuk.

_CAFF Fájl letöltés szekvenciadiagramja:_
![04_Download](https://user-images.githubusercontent.com/32219422/137576810-6706cc57-9fd1-4d8c-a637-f278340f0e18.PNG)


## 5. CAFF Fájl keresés

A CAFF fájl keresés a keresési kritériumok alapján történő szűrésen felül a megjelenítést is magában foglalja. A CAFF adatkezelőtől lekérjük a szűrési feltételeknek megfelelő fájlokat (ami itt a CAFF adatábázishoz fordul a háttérben), ezután a megjelenítéshez szükséges animációs fájlokat generáljuk a lekérdezett CAFF fájlokból. Ez a művelet a CAFF feldolgozó segítségével történik, ami az előnézet generálását hajtja végre. Az előnézet már a böngésző számára is megjeleníthető tartalmat, .gif kiterjesztésű fájlt jelent. Ilyen .gif fájlok listáját juttatjuk vissza a keresés végén a klienshez.

_CAFF Fájl keresés szekvenciadiagramja:_
![05_Search](https://user-images.githubusercontent.com/32219422/137576812-52c52dee-761a-44ae-a184-2022b57716ec.PNG)


## 6. CAFF Fájl törlés

Leírás: `TODO`

_CAFF Fájl törlés szekvenciadiagramja:_
![06_Delete](https://user-images.githubusercontent.com/32219422/137576814-fb9a4c77-56bd-4513-a101-f6e54e4f74cd.PNG)


## 7. Kommentelés

Leírás: `TODO`

_Kommentelés szekvenciadiagramja:_
![07_Comment](https://user-images.githubusercontent.com/32219422/137576828-df2c7447-3828-4035-b549-746740919a1d.PNG)


## 8. Felhasználói adatok módosítása

Leírás: `TODO`

_Felhasználói adatok módosításának szekvenciadiagramja:_
![08_User_Mod](https://user-images.githubusercontent.com/32219422/137576833-b17d3eb8-69b0-4826-aba6-b70db66bd62b.PNG)


## 9. Felhasználó törlése

Leírás: `TODO`

_Felhasználó törlésének szekvenciadiagramja:_
![09_User_Delete](https://user-images.githubusercontent.com/32219422/137576834-adce0644-511e-4847-8185-44bfab451758.PNG)
