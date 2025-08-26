# Task Tracker API

A simple **ASP.NET Core 8 Web API** for managing tasks with CRUD
operations, pagination, validation, and automated testing.\
Built as a portfolio project to demonstrate backend skills in the .NET
ecosystem.

------------------------------------------------------------------------

## Features

-   **Task Management**: Create, read, update, complete, and delete
    tasks.\
-   **Pagination & Filtering**: Query tasks by page, size, and
    completion status.\
-   **Validation**: Input validation using FluentValidation (title,
    description, due date).\
-   **Persistence**: SQLite database with Entity Framework Core
    (migrations enabled).\
-   **Swagger/OpenAPI**: Auto-generated API documentation.\
-   **Testing**: Integration tests with xUnit + in-memory SQLite.

------------------------------------------------------------------------

## Tech Stack

-   **Framework**: ASP.NET Core 8 (Web API)\
-   **Language**: C#\
-   **ORM**: Entity Framework Core (SQLite provider)\
-   **Validation**: FluentValidation\
-   **Testing**: xUnit, FluentAssertions, WebApplicationFactory\
-   **Documentation**: Swagger / OpenAPI\
-   **Database**: SQLite (in-memory for tests, file-based for dev)

------------------------------------------------------------------------

## Getting Started

### Prerequisites

-   .NET 8 SDK installed\
-   SQLite installed (optional, EF Core creates DB file automatically)

### Setup & Run

``` bash
# Clone repo
git clone https://github.com/<your-username>/task-tracker-api.git
cd task-tracker-api

# Restore dependencies
dotnet restore

# Run API (default: https://localhost:5183)
dotnet run --project src/TaskTracker.Api
```

Visit Swagger UI at:\
👉 https://localhost:5183/swagger

### Database Setup

``` bash
# Add migration
dotnet ef migrations add InitialCreate --project src/TaskTracker.Api --startup-project src/TaskTracker.Api

# Apply migration
dotnet ef database update --project src/TaskTracker.Api --startup-project src/TaskTracker.Api
```

SQLite DB file will be created at `tasktracker.db`.

### Running Tests

``` bash
dotnet test
```

------------------------------------------------------------------------

## API Endpoints

### Tasks

  Method   Endpoint                     Description
  -------- ---------------------------- -----------------------------
  GET      `/api/tasks`                 Get paginated list of tasks
  GET      `/api/tasks/{id}`            Get task by ID
  POST     `/api/tasks`                 Create a new task
  PUT      `/api/tasks/{id}`            Update a task
  PATCH    `/api/tasks/{id}/complete`   Mark task as completed
  DELETE   `/api/tasks/{id}`            Delete a task

#### Example Request (POST)

``` json
{
  "title": "Build .NET Resume",
  "description": "Convert Java resume into .NET developer version",
  "dueDate": "2025-08-30"
}
```

------------------------------------------------------------------------

## Roadmap

-   [x] CRUD operations\
-   [x] Pagination & filtering\
-   [x] FluentValidation\
-   [x] xUnit integration tests\
-   [ ] Dockerfile for containerized deployment\
-   [ ] Azure App Service deployment\
-   [ ] Authentication (JWT, role-based)

------------------------------------------------------------------------

## License

MIT License. Free to use and extend.
