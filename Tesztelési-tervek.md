A következő fejezetekben az általunk fejleszteni kívánt komponensek tesztelési terveik olvashatók.

## Natív komponens
A natív komponens statikus teszteléséhez a következő eszközöket használjuk:
* CLion default static analysis
* Sonarqube

A dinamikus teszteléshet pedig:
* Valgrind (memóriaszivárgás ellen)

## Backend komponens
`TODO`

## Frontend komponens
Ebben a komponensben nem használunk automatizált teszteket. A követelmények alapján létrehozunk egy ellenőrző listát (ami példa folyamatokat ír le különböző feltételekkel), amit manuálisan végigfutva (miközben a lépéseket végrehajtjuk) teszteljük az elvárt működést.