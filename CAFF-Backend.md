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
1. CAFFRepositoryTest
    1. testFindByName
    1. testFindAll
    1. testRemove
    1. testInsert
    1. testFindByMetadata
1. CommentRepositoryTest
    1. testFindByText
    1. testFindAll
    1. testRemove
    1. testInsert
    1. testFindAllByCaffFileId
1. CAFFServiceTest
    1. testFindById
    1. testMetaData
    1. testCRUD
    1. testSearchByMetaData
    1. shouldDeleteOwnFileAsAdmin
    1. shouldDeleteOthersFileAsAdmin
    1. shouldDeleteOwnFile
    1. shouldFailOnDeleteOthersFile
    1. shouldThrowCaffFileNotFoundException
1. CommentServiceTest
    1. testGetALlCommentsForCaffFile
    1. testAddCommentToCaffFile
    1. testTryAddCommentToNonExistingCaffFile
1. CAFFControllerTest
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
1. UserRepositoryTest
    1. testFindByUsername
    1. testFindAll
    1. testRemove
    1. testInsert

## Lefedettség

## Sonarqube