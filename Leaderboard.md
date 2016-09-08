You can use the following datastores:
* Mongodb 
* documentDB protocol support for MongoDB (Azure) -https://azure.microsoft.com/en-us/documentation/articles/documentdb-protocol-mongodb/

Both stores use the same client library (Mongodb .NET Client)

**Setting up to work with Mongodb**
* Install scoop (http://scoop.sh/)
* scoop install Mongodb
* Start your database : mongod (a database _test_ is created by default)
* Update the "MongoDbConnectionString" in your appsettings.json file to the correct connection string
* Update the "MongoDatabaseName" in your appsettings.json file to the correct database name


**Setting up to work with documentDB**
* Follow the instructions in the following article to setup your documenetDB https://azure.microsoft.com/en-us/documentation/articles/documentdb-protocol-mongodb/  
* Update the "MongoDbConnectionString" in your appsettings.json file to the correct connection string
* Update the "MongoDatabaseName" in your appsettings.json file to the correct database name
