# ECommerce API (ASP.NET Core 8 Web API)

Backend for an online store (a Talabat-style ordering flow): products, baskets, orders, authentication and Stripe payments. Swagger UI is enabled in development, and CORS allows a local Angular front end on `http://localhost:4200`.

## Features

- **Products**: list with filtering by brand and type, search, sorting and pagination; get by id; list brands and types. The product list endpoint is cached in Redis.
- **Basket**: get, update and delete a basket, stored in Redis.
- **Authentication**: register, login, email-exists check, current user, get and update address. JWT bearer tokens with ASP.NET Core Identity, and an Admin role check on a protected endpoint.
- **Orders**: create an order from a basket, list your orders, get an order by id, list delivery methods (authorized users).
- **Payments**: create or update a Stripe payment intent for a basket, and a Stripe webhook that updates the order's payment status.
- Custom exception-handling middleware and a standard validation error response.
- Database seeding for products, brands, types and delivery methods from JSON files.

## Architecture

Layered solution:

```
ECommerce Web           host: Program.cs, middleware, factories
Infrastructure/Presentation   controllers
Core/Services           business logic, specifications, AutoMapper profiles
Core/ServicesAbstraction      service interfaces
Core/Domain             entities, contracts, exceptions
Infrastructure/Persistence    EF Core DbContext, repositories, migrations, seeding
Shared                  DTOs, enums, error models
```

Patterns: Generic Repository, Unit of Work, Specification pattern, DTOs with AutoMapper.

## Stack

C#, .NET 8, EF Core 8 (SQL Server), ASP.NET Core Identity, JWT, Redis (StackExchange.Redis), Stripe.net, AutoMapper, Swagger.

## Run

1. Install the .NET 8 SDK, SQL Server and Redis.
2. In `ECommerce Web/appsettings.json` set your own SQL Server and Redis connection strings. Put the JWT secret and Stripe keys in user secrets or environment variables (`JWTOptions:SecretKey`, `Stripe:SecretKey`, `Stripe:EndPointSecret`), never in the repo.
3. `dotnet run --project "ECommerce Web"` then open the Swagger UI. The database is created and seeded on start.
