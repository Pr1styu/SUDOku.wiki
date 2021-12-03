A dokumentációt 3 részre osztottuk, ezek alább olvashatóak.

# [[CAFF Parser (Natív komponens)]]
# [[CAFF Backend]]
## Tesztelés
A backend megfelelő működésének belátására a következő teszteket használtuk:
1. CAFFRepositoryTest
1. 1. testFindByName
1.1 testFindAll
1.1 testRemove
1.1 testInsert
1.1 testFindByMetadata
1. CommentRepositoryTest
1.1 testFindByText
1.1 testFindAll
1.1 testRemove
1.1 testInsert
1.1 testFindAllByCaffFileId
1.1 CAFFControllerTest
1.1 shouldListAllFiles
1.1 shouldReturnCaffById
1.1 should404WhenMissingFile
1.1 shouldReturnBadRequestForUpload
1.1 shouldUploadSuccessfully
1.1 shouldDownloadCaff
1.1 shouldDeleteFileAsAdmin
1.1 shouldDeleteOwnFile
1.1 shouldFailOnDeleteOthersFile
1.1 shouldReturnCaffByMetadata
1.1 shouldReturnCommentsForCaffFile
1.1 shouldAddCommentSuccessfully
1.1 shouldReturnNotFoundWhenAddingComment
1. CAFFServiceTest
1.1 testFindById
1.1 testMetaData
1.1 testCRUD
1.1 testSearchByMetaData
1.1 shouldDeleteOwnFileAsAdmin
1.1 shouldDeleteOthersFileAsAdmin
1.1 shouldDeleteOwnFile
1.1 shouldFailOnDeleteOthersFile
1. CommentServiceTest
1.1 testGetALlCommentsForCaffFile
1.1 testAddCommentToCaffFile
1.1 testTryAddCommentToNonExistingCaffFile
# [[CAFF Frontend]]

# Munkanapló
Közös megegyezés alapján a pontszámokat a következőképpen osztottuk el:

* Bereckei Sándor Máté: 20%
* Orosz Péter: 20%
* Szilágyi Borbála: 20%
* Nyizsnyik Benjámin: 20%
* Pristyák Dávid: 20%