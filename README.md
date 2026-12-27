# Sala7ly — Backend

The backend of Sala7ly, a platform that connects customers with home-maintenance technicians. It exposes the REST API that handles service requests, technician matching, and the request lifecycle, and it includes an AI price-estimation feature.

This is the backend part of a team graduation project from the ITI .NET Full Stack Web Development track, kept as a copy on my account so my contribution is easy to review. The commit history belongs to the whole team.

## Tech Stack
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- 3-tier architecture
- Retrieval-Augmented Generation (RAG) for price estimation

## My Contribution
- Built backend modules and API endpoints in ASP.NET Core for the request and technician-matching flows.
- Designed the Entity Framework Core models and the SQL Server schema, and worked on separating the data, business and presentation layers.
- Reviewed and fixed parts of the codebase that did not serve their purpose, and fixed integration, authentication and database errors that were blocking the team.
- Improved the project's problem statement and description with AI assistance, to make the scope and the value of the project clearer.

## Team
Graduation project, ITI .NET Full Stack Web Development track, 2026.

## Running the API
1. Open the solution in Visual Studio.
2. Set the connection string in appsettings.json to your SQL Server instance.
3. Apply the EF Core migrations to create the database.
4. Run the project and open Swagger to try the endpoints.
2. Set the connection string in appsettings.json to your SQL Server instance.
3. Apply the EF Core migrations to create the database.
4. Run the project and open Swagger to try the endpoints.
