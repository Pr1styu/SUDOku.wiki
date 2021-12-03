## CAFF parser bemutatatása

A natív komponens a bemeneti caff fájból kiszedi az első CIFF fájlt (ha van) és azt lementi egy jpeg-be, a metadatait pedig egy json formátumú fájlba.

## CAFFParser futtatása (Ubuntu)

1. A projekthez tartozó GitHub repository klónozása utána navigáljunk abba a mappába, ahol a CMakeLists.txt található (SUDOku/NativeComponent).
2. A Makefile-t a következő paranccsal hozhatjuk létre: -cmake CMakeLists.txt (Szükséges hozzá a cmake, telepíthető az apt install cmake paranncsal).
3. Futtassuk a következő parancsot: make
4. Futtassuk az alkalmazást a következő paranccsal: ./CAFFParser

Lehetséges a CMakelists.txt feldolgozása CLion program segítségével is (alapból tartalmaz CMake-et).

## CAFFParser futtatása (Windows 10)

A CMake elérhető Windows-ra is, ahol GUI segítségével tudjuk létrehozni az alkalmazás fordításához szükséges fájlokat (például Visual Studio vagy CodeBlocks segítségével).
   1. Source code: a NativeComponent mappa (ahol a CMakeList.txt fájl található)
   2. Where to build: egy tetszőleges (Source code-tól eltérő) mappa
   3. Kattintsunk a Configure gombra, válasszuk ki a generátort (a generátort külön kell feltelepíteni, pl.: Visual Studio).
   4. Kattintsunk a Generate-re.
   5. A projekt megnyitása után a szokásos módon build-elhetjük az alkalmazást a kiválaszott programban (pl.: Visual Studio).

A Visual studio esetében szükséges telepíteni a C++ fordító komponenseket (MSVC-nek elégnek kell lennie) és a Windows 10 SDK-t.

Lehetséges a CMakelists.txt feldolgozása Visual Studio-n (CMake tools és Windows 10 SDK komponens telepítése szükséges hozzá a Visual Studio installerrel), vagy CLion-on (alapból tartalmaz CMake-et).

A CAFFParser.exe futtatásához szükség van a Common C Runtime könyvtárakra. Ha nem fut a CAFFParser alapból a Windows 10 SDK telepítése szükséges.


## A natív komponens használata

CAFFParser -i <caff fájl helye> <-of> <jpeg kimeneti helye és neve> <-ot> <metaadatoknak a kimeneti helye és neve>

Egyedül a caff fájl elérhetőségét kötelező megadni, ha nem adunk meg kimenetet a jpeg-nek vagy a txt-nek, akkor azok nem kerülnek létrehozásra.

Példa: CAFFParser -of "hello.jpeg" -i "C:\Users\ABC\CLionProjects\SUDOku\NativeComponent\CAFFTest\3.caff" -ot "txtout.txt"

## Harmadik féltől származó könyvtárak
A libjpeg-9d mappában található a jpeg feldolgozó, ez egy jól ismert sokak által használt könytár a jpeg-ek kezelésére.
Link a könyvtárhoz: https://ijg.org/

## Hibakódok

Előfordulhat, hogy az alkalmazás valamilyen hibába fut, ilyenkor a visszatérési értéke alapján megállapítható a hiba. Ha 0 a visszatérési érték, akkor a program megfelelően futott le.

A következő visszatérési értékek lehetségesek:
* 1 -i kapcsoló nem található.
* 2 Nem megfelelő az argumentumok száma (3, 5 vagy 7 lehet a kapcsolókkal és a program elérési útjával együtt).
* 3 Az input fájl nem nyitható meg.
* 4 Az argumentumok formátuma hibás (Az -i kapcsoló rossz helyen van 3 argumentum esetében)
* 5 Az input fájl nem nyitható meg (>3 argumentum esetén).
* 6 Az -i kapcsoló az argumentum lista legvégén található.
* 8 A kimenet elérési útjában nem szerepel a fájl neve.
* 9 A kimeti fájlnak hibás a kiterjesztése (pl.: jpeg helyett png).
* 10 Az -of kapcsoló az agrumentum lista legvégén található.
* 11 Az -ot kapcsoló az agrumentum lista legvégén található.
* 50 A CAFF fájl első blokkja nem a fejléc.
* 51 A magic rész nem a CAFF szót tartalmazza.
* 52 A második blokk nem a credits blokk.
* 53 Nem animációs (CIFF) blokk az adott blokk.
* 54 A magic rész az animációs blokkon belül nem a CIFF értéket tartalmazza.
* 55 Hibás tartalom méret.
* 56 A fájlvége és az olvasás vége nem ugyanott található
* 57 Nem nyitható meg a jpeg kimeneti fájl (pl.: Hiányzó mappák miatt)
* 58 Nem nyitható meg a txt kimeneti fájl (pl.: Hiányzó mappák miatt)

## Tesztelés
A _CLion static analysis tool_ alapján az elkészült komponens kódjában nincsen error, a jelzett warning-ok (pl. változónév typo, struct adattagja nem private) a működésben problémát nem okoznak.

A _Valgrind_-ot lefuttatva nem találtunk memóriaszivárgást.

A backend-en is tesztelésre került a natív komponens meta adat része, a json előállítása hibás volt, ezt javítottuk. 