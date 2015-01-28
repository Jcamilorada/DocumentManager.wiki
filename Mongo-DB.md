For testing porpose the is cloud mongo service at https://mongolab.com/.
* To connect using the shell: mongo ds031671.mongolab.com:31671/dev_1 -u <dbuser> -p <dbpassword>
* To connect using a driver via the standard URI: mongodb://dbuser:dbpassword
@ds031671.mongolab.com:31671/dev_1 (User** **User:** dev_1 **Password:** dev_1)

***
### Test Data

{
    "_id" : ObjectId("54c8327b971bee8cea786eb3"),
    "_class" : "persistence.mongodb.security.DocumentAccessPermissionBean",
    "documentId" : "test_repository/document_1.md",
    "owner" : "Another",
    "ableToRead" : false,
    "ableToUpdate" : false,
    "ableToDelete" : false
}
***
{
    "_id" : ObjectId("54c8327c971bee8cea786eb4"),
    "_class" : "persistence.mongodb.security.DocumentAccessPermissionBean",
    "documentId" : "test_repository/document_2.md",
    "owner" : "Default",
    "ableToRead" : false,
    "ableToUpdate" : false,
    "ableToDelete" : false
}
***
{
    "_id" : ObjectId("54c8327c971bee8cea786eb5"),
    "_class" : "persistence.mongodb.security.DocumentAccessPermissionBean",
    "documentId" : "test_repository/document_3.md",
    "owner" : "Default",
    "ableToRead" : false,
    "ableToUpdate" : false,
    "ableToDelete" : false
}


***
### Access Mongo Db cloud DV

You can use any Mongo managment tool. We recomend RoboMongo http://robomongo.org/.

***
### Cloud service account information.
 * **Account Name:** DocumentManager
 * **User Name:** DocumentManager
 * **Password:** DocumentManager10
 * **Email:** jcamilorada@live.com