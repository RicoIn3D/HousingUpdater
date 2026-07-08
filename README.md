# 3DUpdateTenenciesWithExcel

An ASP.NET Core MVC (.NET 8) web application for updating tenancy data via Excel file uploads. It uses Entity Framework Core with SQL Server and ClosedXML to parse uploaded Excel workbooks and synchronize tenancy, department, and address records for a specific client.

## Key Features

- Upload Excel files to bulk update tenancy records
- Parses columns such as company, department, tenancy number, address, deposit, rent, BBR size, gross size, rooms, and apartment type
- Creates or updates `Department` and `Address` entities as needed
- Associates tenancies with a configured client ID
- MVC structure with `HomeController` and `TenancyController`
- SQL Server persistence via `ApplicationDbContext`

## Project Structure

- `Controllers/` — `HomeController` and `TenancyController` handling requests and Excel upload processing
- `Models/` — Entity models: `Tenancy`, `Department`, `Address`, `Client`, and `ApplicationDbContext`
- `Views/` — Razor views for Home, Tenancy, and shared layouts
- `Program.cs` — App startup, service registration, and routing configuration
- `appsettings.json` — Connection string and logging configuration

## Dependencies

- `ClosedXML` (0.104.1) — Excel file parsing
- `Microsoft.EntityFrameworkCore.SqlServer` (8.0.10) — SQL Server database provider

## Running

Configure the `DefaultConnection` connection string in `appsettings.json` or `appsettings.Development.json`, then run the application. The default route maps to `Home/Index`.