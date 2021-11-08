## CAFFParser futtatása (Ubuntu)

1. Klónozzuk a repót majd navigáljunk abba a mappába, ahol a CMakeLists.txt van (SUDOku/NativeComponent).
2. A Makefile-t a következő paranccsal hozhatjuk létre: -cmake CMakeLists.txt (Szükséges hozzá a cmake, telepíthető az apt install cmake paranncsal).
3. Futtassuk a következő parancsot: make
4. Futtassuk az alkalmazást a következő paranccsal: ./CAFFParser

A CMake elérhető Windows-ra is, ahol GUI segítségével tudjuk létrehozni az alkalmazás fordításához szükséges fájlokat például Visual Studio vagy CodeBlock segítségével. A konkrét alkalmazás build-elése a kiválaszott applikáció segítségével kell elvégezni.