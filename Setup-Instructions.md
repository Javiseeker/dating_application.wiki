# Steps To Run Application

1 Go to the path /dating_application/DatingApp.API

1.1 Install .NET Core packages

`dotnet restore && dotnet build`

1.2 Install dotnet EF tools

`dotnet tool install --global dotnet-ef`

2. Add Local SQLite DB for the API

`dotnet ef migrations add InitialCreate`

3. Run Migration for the Local SQLite

`dotnet ef database update`

Note: this may change because it may be better to add migrations to the repo. For now, I won't add them.

4. Install DB Browser and open this SQLite db. Once Here, create dummy data.

5. Go to the path /dating_application/DatingApp-SPA

5.1 Install dependencies for the angular project.

`npm install`

5.2 Build the angular project.

`ng build`
