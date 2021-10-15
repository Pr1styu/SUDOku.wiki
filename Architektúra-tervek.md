//komponens diagram és szekvencia diagram

# A rendszer struktúrája
//BDD/IBD, felhasználói interfészeket össze kell gyűjteni (mit tud csinálni)

# A rendszer viselkedése
A rendszer viselkedésének bemutatásához szekvenciadiagramokat használunk. Minden use-casehez egy diagram készült, ami megmutatja a rendszer komponenseinek  interakcióját normális és kivételes esetekben is.

## 1. Regisztráció
A felhasználó a webes kliensről hívja a webszervert a regisztációs formban megadott adatokkal. A webszerver meghívja az autentikációs komponenst a feldolgozott adatokkal. Az autentikációs komponens pedig az adatbázisban megkeresi, hogy van-e már olyan felhasználó, akinek az adatai (tulajdonképpen a megadott felhasználónév) szerepel-e már a felhasználói adatokat tároló táblában. Ha igen, akkor erről értesíti az autentikációs komponenst, ami pedig a webszervert, ami végül visszaküldi a sikertelen regisztrációs üzenetet a felhasználói klienshez. Ha az adatbázisban nem szerepel az adat, akkor hasonló a működés, de a sikeres regisztrációs üzenetet küldjük végig a komponenseken keresztül, majd végül a felhasználónak.

![seq_diagram_1_registration](https://user-images.githubusercontent.com/32219422/137457678-948a9c34-8f06-4a2a-a39b-42491bb63c10.png)
