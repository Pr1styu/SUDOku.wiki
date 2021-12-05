# Fejlesztési metodológia

# Architektúra
![Architektúra](https://github.com/Pr1styu/SUDOku/blob/main/wiki/arch.drawio.png)
# Rétegezés

# REST API

# Adatmodell

# CAFF Feldolgozó

# Biztonsági megfontolások


# Tesztelés
A backendet alapos tesztelésnek vetettük alá, hogy minden egyes hibalehetőséget kiaknázhassunk. A teszteket úgy építettük fel, hogy a Repository-k szintjéről indulunk unit testekkel, utána teszteljük a Service-t, amiben a használt (már letesztelt) Repository mockolva van, végül pedig elérkezünk a Controller szintjére, ahol már a Service is mockolva van.

A backend megfelelő működésének belátására a következő teszteket használtuk:
## CAFF Service
### CAFFRepositoryTest
#### Inicializáció
A tesztek működéséhez írtunk egy init blokkot, ami előkészíti az adatbázist a megfelelő adatokkal.

Mindenekelőtt egy törléssel indítunk, hogy az egyes tesztek végeredményei ne befolyásolják a többi tesztet, majd hozzáadunk 3 tesztfájlt a repository-hoz.

#### Tesztek
  1. testFindByName: ellenőrizzük, hogy névre történő szűrés esetén a megfelelő rekordot adja vissza.
  1. testFindAll: megnézzük, hogy a `findAll()` visszaadja-e mindhárom tesztadatot.
  1. testRemove: megvizsgáljuk, hogy törlés után eltűnik-e az elem.
  1. testInsert: új rekord beszúrása esetén eggyel hosszabb listánk kell, hogy legyen.
  1. testFindByMetadata: metadatára való szűrés esetén mindegyik rekordot vissza kell kapnunk.
### CommentRepositoryTest
  1. testFindByText
  1. testFindAll
  1. testRemove
  1. testInsert
  1. testFindAllByCaffFileId
### CAFFServiceTest
  1. testFindById
  1. testMetaData
  1. testCRUD
  1. testSearchByMetaData
  1. shouldDeleteOwnFileAsAdmin
  1. shouldDeleteOthersFileAsAdmin
  1. shouldDeleteOwnFile
  1. shouldFailOnDeleteOthersFile
  1. shouldThrowCaffFileNotFoundException
### CommentServiceTest
  1. testGetALlCommentsForCaffFile
  1. testAddCommentToCaffFile
  1. testTryAddCommentToNonExistingCaffFile
### CAFFControllerTest
  1. shouldListAllFiles
  1. shouldReturnCaffById
  1. should404WhenMissingFile
  1. shouldReturnBadRequestForUpload
  1. shouldUploadSuccessfully
  1. shouldDownloadCaff
  1. shouldDeleteFileAsAdmin
  1. shouldDeleteOwnFile
  1. shouldFailOnDeleteOthersFile
  1. shouldReturnCaffByMetadata
  1. shouldReturnCommentsForCaffFile
  1. shouldAddCommentSuccessfully
  1. shouldReturnNotFoundWhenAddingComment

## Auth Server
### UserRepositoryTest
  1. testFindByUsername
  1. testFindAll
  1. testRemove
  1. testInsert

## Lefedettség

## Sonarqube