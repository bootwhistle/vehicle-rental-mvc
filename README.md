# Vehicle Rental Management System

A web app for running a small vehicle rental business: manage the fleet and customers, book reservations, generate invoices, and see the business at a glance on a dashboard. Built as a team project at Bow Valley College.

## Features

- **Fleet:** add, edit and remove vehicles
- **Customers:** full create, edit and delete management
- **Reservations:** book vehicles for customers and edit bookings
- **Billing:** bills per reservation, with a printable invoice view
- **Dashboard:** fleet size, available vehicles, active reservations, new customers this month and recent bookings
- **Reports:** filter by date range and vehicle category to see revenue, the most-rented vehicle and the top customer
- **Accounts:** register and log in with ASP.NET Core Identity; Admin and Staff roles are seeded at startup, and every business page requires a signed-in user

## Tech

ASP.NET Core MVC (.NET 8) · C# · Entity Framework Core · ASP.NET Core Identity · SQL Server (LocalDB) · Razor views · Bootstrap

## Project layout

```
Controllers/   Account, Vehicles, Customers, Reservations, Billing, Dashboard, Reports
Models/        Domain entities and view models
Data/          EF Core DbContext
Views/         Razor views per controller
```

## Run it locally

Requires the .NET 8 SDK and SQL Server LocalDB (included with Visual Studio).

```bash
dotnet tool install --global dotnet-ef   # once
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet run
```

Then open the URL shown in the terminal, register an account and sign in.
