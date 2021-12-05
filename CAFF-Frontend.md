# Frontend bemutatás és teszt

## Általános információk
### Felhasznált könyvtár és segédkönyvtárak
Az alkalmazás egy webalkalmazás, SPA (Single-Page Application), React.js-el készült, ami az egyik legnépszerűbb nyílt forráskódú front-end JavaScript könyvtár. A React egy komponens alapú megközelítés, amely szerint a weboldalon minden elem egy „React Component”, aminek állapota és ehhez kapcsolódoan életciklusa van, amiket tudunk változtatni. A megjelenítési DOM (Document Object Model) mellett a React kezel egy úgynevezett virtuális DOM-ot, ami gyorsaság céljából létezik: csak azokat a komponenseket módosítjuk, amelyek valójában változnak. A React mellett számos segédtechnológiát is felhasználtunk. Az alábbiakban felsoroljuk és bemutatjuk a főbb a segédtechnológiákat és az alkalmazás felhasználását egy példán keresztül, képekkel illusztrálva.
* **React functional components és hooks:** A modernebb weboldalak már függvény alapú komponenseken dolgoznak, az állapotot, életciklust pedig úgynevezett „hook” -ok segítségével érjük el.
* **Redux:** Ahhoz használható, hogy egy globális állapotterünk legyen, ami bárhol elérhető. Az állapot megőrzése céljából használjuk, pl. amikor navigálunk oldalak között, de az állapotot nem akarjuk elveszteni a visszanavigálás során. Működése a következő: A globális állapot egy Store-ban tárolódik. Bizonyos folyamatok kiváltanak eseményeket, amelyek Action formában jelennek meg. Action-öket az Action Creator-ok segítségével tudunk létrehozni, amelyek a Dispatcher meghívásával juttathatók el a Reducer-hez. A Reducer feladat pedig a jelenlegi állapotból és az Action típusából és esetleg hozzá kapott adatból (payload) kiszámolni a következő állapotát a Store-nak. A Redux-hoz kapcsolhatók middleware szolgáltatások, ilyen pl. a Redux Chrome plugin, ami a Redux működését segíti nyomon követni a Chrome böngészőben, vagy a Thunk, amely segítségével aszinkron eseményeket köthetünk sorba.
* **React Router:** Kliensoldali routing-ot lehet vele megvalósítani, a modern SPA alkalmazásoknak ez kötelező része. Ezen felül számos más dologra is jó, a routing minden paraméterét el lehet vele érni, átirányítást is tud.
* **Axios:** Promise alapú http kliens, segítségével kommunikál a front-end a back-enddel.
* **Material UI:** UI library, ami segítségével előre elkészült komponensekből dolgozhatunk, egységes dizájn-t adva az alkalmazásunknak. Ilyenek például a Paper, Button, TextField, Typography stb. komponensek.
* **Typescript:** A Microsoft által kifejlesztett javascript kiegészítés, segítségével erősen típusossá tehetjük a nyelvet, így a típushibák nagy része kiszűrhető, a nullértékeket is ide véve, ami nagyon gyakori hiba a javascriptben.
* **ESLint, Prettier:** Code Standard és Code Style betartását segítik elő.

## Regisztráció
URL: http://localhost:4200/register

