The Java **Develop** is used using Domain Driven Development. The main idea is that domain layers represent business scenarios. 
The Application contains tree main layers.

1. **Rest Services** Send and receive data front ui side or external server.
2. **Presistence Mongo** Interact with Mongo db data.
3. **Presistence Git** Interact with git repository accessing files information, commits or general repository data.
4. **Domain** Interact with persistence beans in order to complete user scenarios. ie get documents by user name.

### Test Rest Services.
The rest services generate the information for documents stores (commited) on test_repository on the root folder of the project.  **before** test the rest services first configure the folder path. this property that store this information is repository.path in **DocumentManager\java\src\main\resources** folder.