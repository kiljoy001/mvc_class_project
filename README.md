# mvc_class_project

ASP.NET MVC 5 music-store application described in the existing README as a "rehosting of project". It uses Entity Framework 6 with a `DBModel` context for albums, artists, genres, carts and orders, and adds an administrator login page.

## What it does

- `HomeController` serves the home page, lists genres (`Browse`), lists albums in a genre (`GenreDetails`) and looks up an album by title (`AlbumDetails`). All queries go through `Models/DBModel.cs`.
- `AdminController` shows a login form, verifies the supplied password with `BCrypt.Net.BCrypt.Verify`, then renders a configuration page. The form posts to `Update_Discogs`, which saves a boolean `Discogs` flag on the `Admin` record.
- Models include `Admin`, `AdminLogin`, `Album`, `Artist`, `Genre`, `Cart`, `Order`, `OrderDetail` and the EF migration-history entity.
- The `Migrations` folder contains an `InitialCreate` migration that creates the `Album`, `Artist`, `Genre`, `Cart`, `Order` and related tables. Automatic migrations are disabled and the seed method is empty.
- Razor views exist for Home, Admin and the shared layout/admin navigation.

## Layout

- `mvc_tutorial_restart.sln` - application solution.
- `mvc_tutorial_restart/` - MVC project, `App_Start`, `Controllers`, `Models`, `Migrations`, `Views`, `Content`, `Scripts` and configuration.
- `mvc_tutorial_restart.Tests/` - separate MSTest project and solution.
- `mvc_tutorial_restart/packages.config` - NuGet dependencies, including MVC 5.2.3, Entity Framework 6.1.3, BCrypt-Official, DiscogsClient, RestSharp, OWIN and Newtonsoft.Json.

## Requirements

- Windows with .NET Framework 4.6.2.
- Visual Studio 2017 (the solution uses VS 15 format) or MSBuild with NuGet restore.
- A SQL Server instance reachable through the `DBModel` connection string in `Web.config`.
- NuGet packages listed in `packages.config`.

## Build / Run

Open `mvc_tutorial_restart.sln` in Visual Studio, restore NuGet packages, build the solution and run the web project with IIS Express. No command-line build script is included. The database schema is expected to come from the `InitialCreate` migration or an existing database matching `DBModel`.

## Tests

`mvc_tutorial_restart.Tests` contains one MSTest class, `UnitTest1`, with an empty `TestMethod1` and no assertions.

## Status / Notes

The source contains duplicate generated model classes (`Album1`, `Artist1`, `Genre1` and `admin.cs` alongside `Album`, `Artist`, `Genre` and `Admin`), which suggests repeated scaffolding during the tutorial. `Web.config` commits connection strings with credentials for an external SQL Server; those values should be replaced with local settings and treated as compromised. `mvc_tutorial_restart/LICENSE.txt` is the third-party jBCrypt license, not a project license.
