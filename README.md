# MongoSync

A small ASP.NET Core API I built in 2022 to compare two ways of searching users in MongoDB: a normal query and MongoDB Atlas Search.

## Endpoints

| Endpoint | What it does |
|---|---|
| `GET /Sync/TestConnection` | Counts the users, to check the connection |
| `GET /Sync/GetUsers` | Returns the first user |
| `GET /Sync/RunSimulation?query=` | Finds users whose first or last name contains the text |
| `GET /Sync/RunSearch?query=` | Runs the same search through Atlas Search. It is a timing test, so it does not return the results |
| `GET /Sync/Upload` | Loads users from a JSON file. The path is fixed in `SyncController.cs`, so change it first |

## Run it

You need the .NET 6 SDK and a MongoDB database. `RunSearch` also needs MongoDB Atlas with a search index named `NameSearch`.

Keep your connection string out of the code:

```bash
cd MongoSync
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:MongoDb" "your-connection-string"
dotnet run
```

## Status

An experiment, no longer maintained.
