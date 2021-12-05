# Fejlesztési metodológia

# Architektúra
![Architektúra](https://github.com/Pr1styu/SUDOku/blob/main/wiki/arch.drawio.png)
# Rétegezés

# REST API

# Adatmodell

# CAFF Feldolgozó

# Biztonsági megfontolások


# Tesztelés
A backend megfelelő működésének belátására a következő teszteket használtuk:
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
1. CAFFServiceTest
    1. testFindById
    1. testMetaData
    1. testCRUD
    1. testSearchByMetaData
    1. shouldDeleteOwnFileAsAdmin
    1. shouldDeleteOthersFileAsAdmin
    1. shouldDeleteOwnFile
    1. shouldFailOnDeleteOthersFile
1. CommentServiceTest
    1. testGetALlCommentsForCaffFile
    1. testAddCommentToCaffFile
    1. testTryAddCommentToNonExistingCaffFile

## Lefedettség

## Sonarqube