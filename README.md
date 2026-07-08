# 3DUpdateTenenciesWithExcel

ASP.NET Core 8 MVC application that imports and updates tenancy data from Excel
files into a SQL Server database using Entity Framework Core and ClosedXML.

## Overview

The application reads tenancy information from an uploaded Excel workbook
(`.xlsx`) and synchronizes it with the database. For each row it parses company,
department, tenancy number, address, rent, deposit, size, rooms, apartment type,
floor, and availability, then creates or updates the corresponding `Department`,
`Address`, and `Tenancy` records for a configured client.

## Tech Stack

- .NET 8 / ASP.NET Core MVC
- Entity Framework Core (SQL Server provider)
- ClosedXML for Excel parsing
- Bootstrap / jQuery client-side validation

## Project Structure

- `Controllers/` — `HomeController` and `TenancyController` (Excel upload handling)
- `Models/` — Entity models (`Tenancy`, `Department`, `Address`, `Client`) and
  `ApplicationDbContext`
- `Views/` — Razor views for Home and Tenancy (including `UploadExcel.cshtml`)
- `Program.cs` — App startup, service registration, and routing
- `appsettings.json` / `appsettings.Development.json` — Connection strings and logging

## Getting Started

1. Configure the SQL Server connection string under
   `ConnectionStrings:DefaultConnection` in `appsettings.json` or
   `appsettings.Development.json`.
2. Build and run the application.
3. Navigate to `/Tenancy/UploadExcel` to upload an Excel file and update tenancies.