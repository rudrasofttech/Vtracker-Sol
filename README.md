# WebStats (Vtracker)

WebStats is an open-source website analytics service built with ASP.NET Core and SQL Server. Add one script tag to a website and WebStats shows which pages people read, where they come from, how far they scroll and what they tap, so site owners know what to improve.

It runs live at [webstats.co.in](https://www.webstats.co.in), where you can open real reports.

## What it does

- **Visit reports:** visits, unique visitors, page views, time on site and bounce rate, compared with the previous period. Date ranges include today, the last 7, 14, 30 and 90 days, this or last week or month, or a custom range.
- **Traffic sources:** paid and organic search, social networks (including Instagram and Facebook in-app browsers), email, referrals and UTM campaigns.
- **Visit journeys:** every page in a visit, in order, with time on page, scroll depth, clicks, tab switches and when the visitor reached the bottom of the page.
- **Page behaviour:** a click map for mobile and desktop, scroll reach, where visitors came from and went next, rage clicks, and taps on things that aren't links.
- **Audience:** device type, operating system, browser, country, state and city, plus a day-by-hour grid of when people visit.
- **Bot filtering:** crawlers and automated traffic are flagged and left out of reports by default.
- **Embeddable view counts:** show "1,234 views" on a blog post or product page with a script tag and a `<span>`.

## How it works

1. A site owner adds a small loader script to their pages. It loads the tracker (`VisitTracker.Web/wwwroot/vt.js`) from the WebStats server.
2. The tracker reports page loads, a ping every 15 seconds while the page is visible, clicks, tab switches and scrolling to the `RVController` endpoints (`/rv/...`).
3. Visits, page views and actions are stored in SQL Server, then turned into reports by the Razor Pages in `VisitTracker.Web/Pages`.

## Project structure

| Folder | Contents |
|---|---|
| `VisitTracker.Web` | The main ASP.NET Core 9 app: report pages, the tracking endpoints, the embed API and the tracker script. |
| `VisitTracker.DataContext` | Entity Framework Core `DbContext` and data-access classes. |
| `VisitTracker.Models` | Entity and view models shared by the other projects. |
| `db` | SQL scripts that bring an existing database up to date (indexes, new columns, backfills). Run them in order. |
| `VisitTracker.Blazor` | An earlier Blazor experiment. Not used in production. |
| `VTracker` | The original .NET Framework version. Obsolete, kept for reference. |

## Getting started

### Requirements

- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- SQL Server 2017 or later. SQL Server Express or LocalDB works for development.
- Visual Studio 2022 or VS Code with the C# extension
- Node.js with TypeScript (`npm install -g typescript`), only if you change the tracker's `.ts` files

### 1. Clone the repository

```bash
git clone https://github.com/rudrasofttech/Vtracker-Sol.git
cd Vtracker-Sol
```

### 2. Set up the database

Create an empty database, for example `VisitTracker`, then run the scripts in `db` in numeric order. `db/000_schema.sql` creates the tables and views; the later scripts add indexes and newer columns.

### 3. Configure local secrets

Keys and connection strings are kept out of `appsettings*.json`. Store them as .NET user secrets, which live outside the repository:

```bash
dotnet user-secrets init --project VisitTracker.Web
dotnet user-secrets set "ConnectionStrings:DefaultConnection" 'Server=(localdb)\MSSQLLocalDB;Database=VisitTracker;Trusted_Connection=True;Encrypt=false;' --project VisitTracker.Web
dotnet user-secrets set "Jwt:Key" "<a random string of at least 32 characters>" --project VisitTracker.Web
dotnet user-secrets set "IP2LocationKey" "<your ip2location.io key>" --project VisitTracker.Web
```

`IP2LocationKey` is optional. Without it, visits are recorded without a location. Free keys are available from [ip2location.io](https://www.ip2location.io).

### 4. Run it

```bash
dotnet run --project VisitTracker.Web
```

The app starts on `http://localhost:5081` (and `https://localhost:7190` with the `https` profile).

To generate test visits against your local copy:

1. Add a website for `localhost`. The tracker only loads on pages whose host matches the website's name:
   ```sql
   INSERT INTO dbo.Website (Name, DateCreated, Status, TimeZone)
   VALUES ('localhost', SYSUTCDATETIME(), 1, 'India Standard Time');
   SELECT SCOPE_IDENTITY() AS WebsiteID;
   ```
2. In `VisitTracker.Web/wwwroot/tracker-test.html`, set `vt_website_id` and the `/rv/getjs/<id>` script address to that ID.
3. Open `/tracker-test.html`, scroll and click around, then open `/report?id=<id>`.

Build the `VisitTracker.Web` project rather than the whole solution: the obsolete `VTracker` project targets .NET Framework and only builds on Windows with the older tooling installed.

### Production settings

On a server, provide the same values as environment variables:

- `ConnectionStrings__DefaultConnection`
- `Jwt__Key`
- `IP2LocationKey`

`Jwt:Issuer` and `Jwt:Audience` stay in `appsettings.json` and can be overridden the same way. Serilog writes daily log files to the path set in `Serilog:WriteTo`; keep it outside `wwwroot`.

## Contributing

Contributions are welcome: bug reports, fixes, new report features, documentation and translations. Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started, and look for issues labelled `good first issue`.

Please report security problems privately, as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

WebStats is released under the [Apache License 2.0](LICENSE). Copyright 2018-2026 Rudra Softtech LLP.
