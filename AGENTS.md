# CrudOperationAdo

ASP.NET Core MVC (`net6.0`) web application scaffold. The runnable app is the
default MVC site (`HomeController` -> `Index`/`Privacy`/`Error` views).

## Cursor Cloud specific instructions

### Services
- Single service: the `CrudOperationAdo` ASP.NET Core MVC web app.

### Build / run / test
- Build: `dotnet build` (run from repo root, uses `CrudOperationAdo.sln`).
- Run (dev): from `CrudOperationAdo/`, `ASPNETCORE_ENVIRONMENT=Development dotnet run`.
  - The default `CrudOperationAdo` launch profile binds `http://localhost:5113`.
  - To expose on all interfaces use `ASPNETCORE_URLS=http://0.0.0.0:5113 dotnet run --no-launch-profile`
    (note: `--no-launch-profile` drops the profile's `ASPNETCORE_ENVIRONMENT`, so set it explicitly).
- Lint: no separate linter; `dotnet build` surfaces analyzer/nullable warnings.
- Tests: there is no test project in this repo.

### Gotchas
- `Models/EmployeeCon.cs` is unfinished, non-compiling scaffolding (syntax errors)
  and is unused by the app. It is excluded from compilation via a `<Compile Remove>`
  entry in `CrudOperationAdo.csproj` so the project builds. If you intend to finish
  the data-access layer, fix that file and remove the exclusion.
- `bin/`, `obj/`, and `.vs/` are currently tracked in git; building locally will show
  these as modified. Avoid committing that build-artifact churn.
- The `.NET 6` SDK is end-of-life and is installed via the dotnet-install script (see
  the startup update script), not via apt.
