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