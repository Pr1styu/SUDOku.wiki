## CAFFParser futtatása (Ubuntu)

1. Klónozzuk a repót majd navigáljunk abba a mappába, ahol a CMakeLists.txt van (SUDOku/NativeComponent).
2. A Makefile-t a következő paranccsal hozhatjuk létre: -cmake CMakeLists.txt (Szükséges hozzá a cmake, telepíthető az apt install cmake paranncsal).
3. Futtassuk a következő parancsot: make
4. Futtassuk az alkalmazást a következő paranccsal: ./CAFFParser

## CAFFParser futtatása (Windows)

A CMake elérhető Windows-ra is, ahol GUI segítségével tudjuk létrehozni az alkalmazás fordításához szükséges fájlokat például Visual Studio vagy CodeBlock segítségével.
   1. Source code-nak tallózzunk be a NativeComonent mappát (ahol a CMakeList.txt fájl van)
   2. Where to build-nek tallózzunk be egy másik mappát
   3. Kattintsunk a Configure gombra, válasszuk ki a generátort (A generátort külön kell feltelepíteni, pl.: Visual Studio)
   4. Kattintsunk a Generate-re.
   5. A projekt megnyitása után a szokásos módon build-elhetjük az alkalmazást a kiválaszott programban (pl.: Visual Studio).

## A natív komponens használata

CAFFParser -i <caff fájl helye> <-of> <jpeg kimeneti helye és neve> <-ot> <metaadatoknak a kimeneti helye és neve>

Egyedül a caff fájl elérhetőségét kötelező megadni.

Példa: CAFFParser -of "hello.jpeg" -i "C:\Users\ABC\CLionProjects\SUDOku\NativeComponent\CAFFTest\3.caff" -ot "txtout.txt"

## Harmadik féltől származó könyvtárak
A libjpeg-9d mappában található a jpeg feldolgozó, ez egy jól ismert sokak által használt könytár a jpeg-ek kezelésére.
Link a könyvtárhoz: https://ijg.org/

