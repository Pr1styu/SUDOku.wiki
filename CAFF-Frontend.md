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

### Security-vel kapcsolatos funkciók
* Oauth2 flow szerint történik a bejelentkezés: Az auth szerver oldalán beírva a felhasználónevet és jelszót átirányít minket a weboldal ("/authorized") végpontjára, ahol query paraméterben megkapott "code" paraméterrel kérést küldve az auth szerver "/token" végpontjára kapjuk meg a különböző tokeneket  (access_token, refresh_token, id_token), amiből mi az első kettőt használjuk a projektben.
* A tokeneket localStorage-ben tároljuk, amit kiürítünk kijelentkezéskor.
* Az access_token használatával vagyunk jogosultak a backend szolgáltatásaira, ezért ezt Bearer típusú tokenként szerepeltetjük a kérések Header-jeiben.
* Az access_token lejáratának vizsgálata segítségével a "/token" végpontról automatikusan új tokeneket kér az alkalmazás, ha az lejárt. Ezt minden kérés elküldése előtt vizsgálja, így ez nem befolyásolja a működést, hiszen mindig érvényes tokent küldünk a Header-ben.
* XSRF elleni védekezés érdekében cookie-ban utaztatunk XSRF-tokent.
* CORS kérésekhez végül csak proxy-t használunk, de a back-enden kiépítettük a megfelelő védekezést.
* A szerephez köthető (ADMIN, USER) jogokat a profil adatokból tudjuk, ez alapján a HTML kódban védekezünk (~letiltott gomb); természetesen ettől még a kérések átírásával megváltoztathatnánk a szerepkört, ekkor a backendben fog elakadni a kérés (például 403 Forbidden) hibával, amiről egy Snackbar (értesítéseket jelző információs sáv a bal alsó sarokban) tájékoztat a frontenden.

## Regisztráció
URL: http://localhost:4200/register
<br />  
A regisztráció az alábbi alábbi formon történik:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144760998-920aed9c-e8ed-4fe6-80d5-560c5d432fde.png" width="500"><br /><br />
Példaadatokal kitöltve:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144761586-bd24b15d-0189-4a2f-92c2-fa4f25d73e2f.png" width="500"><br /><br />
Sikeres regisztráció után:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144761750-2883e788-20ce-4f11-b751-44a7a53dc4bd.png" width="500"><br /><br />
Hibás adatok esetén (pl. létező felhasználó vagy e-mail cím):  
<br /><img src="https://user-images.githubusercontent.com/32219422/144762149-999ec0eb-cc4a-4ce6-80a4-e1698a188cad.png" width="500"><br />
<br /><img src="https://user-images.githubusercontent.com/32219422/144762424-43d0b9ba-cc43-4231-8524-81407aff48b1.png" width="500"><br /><br />

## Bejelentkezés
URL: http://localhost:4200/register
<br />  
Az alábbi gomb segítségével tudunk bejelentkezni:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144763222-9db248ed-85b6-47e8-8584-d9285d4f5fbf.png" width="500"><br /><br />
Átírányítást kapunk az auth server bejelentkező formjára:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144763296-1206e8d5-b431-4413-893c-fba956b4b048.png" width="500"><br /><br />
Belépés után a profil oldalra kerülünk.

## Oldalak bemutatása
URL: http://localhost:4200/home  
Az alkalmazás kinézete és kezdőlap:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144764154-77283245-214d-4d12-9e47-86dcdf1ee27d.png" width="800"><br /><br />
URL: http://localhost:4200/profile  
Profil oldal:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144764203-44f54113-c95b-443b-adb8-679d9c445a76.png" width="800"><br /><br />
URL: http://localhost:4200/browse  
CAFF fájlok böngészése oldal:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144764433-e0a49a92-97fe-44d3-8379-6b2bd7c92107.png" width="800"><br /><br />
URL: http://localhost:4200/addcaff  
CAFF fájlok feltöltése oldal:  
<br /><img src="https://user-images.githubusercontent.com/32219422/144764518-9a9f4f90-1faa-4240-9793-69ae02533895.png" width="800"><br /><br />

## Funkciók tesztelése adminként
* Profil módosítás (teljes név hozzáadása): SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144764751-20f15604-a39c-4c32-b269-35989c61449c.png" width="300">
<br /><img src="https://user-images.githubusercontent.com/32219422/144764804-44f93335-cd5b-4702-bbad-a1c8f0fbb893.png" width="800"><br /><br />
* Profil módosítás (névváltás): SIKERES  
* Profil módosítás (email csere): SIKERES  
* Fájlok böngészése: SIKERES
* Komment hozzáadása: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144764973-36105b34-0325-449c-a59e-46e7ef1fdf6c.png" width="300">
<br /><img src="https://user-images.githubusercontent.com/32219422/144764968-3a16019d-4f31-4c2f-9deb-45781f26afa4.png" width="800">
<br /><img src="https://user-images.githubusercontent.com/32219422/144764979-7f71066a-d4ce-44b6-b55c-176212f7db9a.png" width="500"><br /><br />
* Keresés a fájlok között: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144765304-33c1aab4-4dba-450c-9026-ef09e917ed46.png" width="800"><br /><br />
* Saját fájl törlése: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144765067-4029bf56-b5a6-40d0-880b-511bc5350086.png" width="300"><br /><br />
* Nem saját fájl törlése: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144765067-4029bf56-b5a6-40d0-880b-511bc5350086.png" width="300"><br /><br />
* Fájl feltöltése: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144765078-ab186fbf-f15a-46a4-afc7-b199af5e7b56.png" width="300">
<br /><img src="https://user-images.githubusercontent.com/32219422/144765082-e571d23a-a242-4cc4-ad29-861ff5e94a21.png" width="800"><br /><br />
* Fájl letöltése: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144765013-3074e1a1-936e-4911-9635-62161ed7475d.png" width="500"><br /><br />
* Kép letöltése: SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144765034-9c006d4e-0d03-4441-b822-fd31a6e96ed6.png" width="800">
<br /><img src="https://user-images.githubusercontent.com/32219422/144765043-b2626dc5-a9f8-42ba-866a-bc14a9d3fc15.png" width="500"><br /><br />

## Funkciók tesztelése userként:
* Profil módosítás (teljes név hozzáadása): SIKERES  
* Profil módosítás (névváltás): SIKERES  
* Profil módosítás (email csere): SIKERES  
* Fájlok böngészése: SIKERES
* Komment hozzáadása: SIKERES  
* Keresés a fájlok között: SIKERES  
* Saját fájl törlése: SIKERES  
* Nem saját fájl törlése (nem engedélyezett): SIKERES  
<br /><img src="https://user-images.githubusercontent.com/32219422/144766351-6e535c3e-7c2b-4902-8217-85a6876cc924.png" width="300"><br /><br />
* Fájl feltöltése: SIKERES  
* Fájl letöltése: SIKERES  
* Kép letöltése: SIKERES  