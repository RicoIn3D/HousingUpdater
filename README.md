# 3DUpdateTenenciesWithExcel

An ASP.NET Core 8.0 MVC web application that updates tenancy data from Excel
files into a SQL Server database using Entity Framework Core and ClosedXML.

## Overview

The application reads uploaded Excel spreadsheets containing tenancy
information (company, department, tenancy number, address, rent, deposit,
size, rooms, apartment type, etc.) and updates or creates corresponding
`Tenancy`, `Department`, and `Address` records in the database for a specific
client.

## Tech Stack

- **.NET 8.0** (ASP.NET Core MVC)
- **Entity Framework Core** (SQL Server provider)
- **ClosedXML** for Excel file parsing

## Project Structure

```
Controllers/
  HomeController.cs        Default home and privacy views, error handling
  TenancyController.cs    Excel upload and tenancy update logic
Models/
  Address.cs              Address entity
  ApplicationDbContext.cs EF Core DbContext (Addresses, Tenancies, Departments, Clients)
  Client.cs               Client entity
  Department.cs           Department entity
  Tenancy.cs              Tenancy entity
  ErrorViewModel.cs       Error view model
Views/                    Razor views (Home, Tenancy, Shared)
Program.cs               App startup and service configuration
```

## Configuration

Database connection strings are defined in `appsettings.json` (production) and
`appsettings.Development.json` (development) under
`ConnectionStrings:DefaultConnection`.

## Running

```bash
dotnet restore
dotnet run
```

The application starts on `http://localhost:5198` (or `https://localhost:7041`
in the HTTPS profile) in development mode.