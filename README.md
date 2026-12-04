# Note Management API

A .NET 10 ASP.NET Core Web API for personal notes and tags, using EF Core, SQL Server, Identity and JWT authentication.

## Build

Install a .NET 10 SDK, then run `dotnet restore NoteManagementAPI.slnx` and `dotnet build NoteManagementAPI.slnx --no-restore` from the repository root.

The API project lives in `src/NoteManagementAPI/`. See [SECURITY.md](SECURITY.md) for local secret configuration. Set the database connection string and signing key before running the API or EF migrations.

The previous solution referenced a test project outside this repository. That dangling reference has been removed; test projects will be added in a separate milestone. Build and runtime verification are pending.
