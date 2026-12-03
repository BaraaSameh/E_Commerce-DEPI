
# E-Commerce Platform (DEPI Graduation Project)

A team-built e-commerce backend with a web frontend, developed as a graduation project for the DEPI program.

## Tech stack
- ASP.NET Core Web API (.NET 9)
- Entity Framework Core with SQL Server
- JWT authentication
- PayPal payments
- Swagger / OpenAPI

## What the API covers
Authentication, products and categories, shopping cart, checkout and orders, addresses, shipping, reviews, returns, and PayPal payment webhooks.

## Project structure
- `DepiFinalProject` - API (controllers, startup)
- `DepiFinalProject.core` - models, DTOs, interfaces
- `DepiFinalProject.domain` - services (including payment)
- `DepiFinalProject.InfraStructure` - data access, migrations, repositories

## My contributions
- Integrated the backend and frontend teams' work so the two sides worked together.
- Built the shopping cart.
- Worked on payment (PayPal checkout).

## Team
Built by a team as part of DEPI. This repo is the team's shared codebase.

## Run locally
1. Set the SQL Server connection string and PayPal settings in `appsettings.Development.json`.
2. Apply migrations: `dotnet ef database update`
3. Run the API: `dotnet run --project DepiFinalProject`
