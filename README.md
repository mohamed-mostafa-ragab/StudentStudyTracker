# Student Study Tracker

A full-stack study management platform designed to help students organize their academic journey, track lesson progress, and manage weekly study plans.

The project provides a structured curriculum system with separate Student and Admin roles, allowing students to monitor their learning progress while administrators manage academic content.

## Features

### Student Features
- **Authentication:** Register, login, and change password using JWT authentication.
- **Academic Curriculum:** Browse academic year levels, subjects, chapters, and lessons.
- **Lesson Progress Tracking:** Track whether a lesson has been attended, studied, and its exercises completed.
- **Dashboard:** View overall learning progress, subject progress, and study statistics.
- **Weekly Study Planner:** Create, update, complete, and delete weekly study plan items.
- **Role-Based Access:** Student-specific access to personal progress and study plans.

### Admin Features
- Manage academic year levels.
- Create and update subjects.
- Manage chapters and lessons.
- Publish or unpublish academic content.
- Access administrative endpoints protected by the Admin role.

### Frontend Features
- Arabic and English language support.
- RTL and LTR layouts.
- Dark and Light themes.
- Responsive interface for mobile and desktop.
- Authentication guards and HTTP interceptor.
- Toast notifications and error handling.

## Tech Stack

### Backend
- C#
- .NET 10
- ASP.NET Core Web API
- Entity Framework Core 10
- SQL Server
- ASP.NET Core Identity
- JWT Authentication
- Dependency Injection

### Architecture & Design
- Clean Architecture
- Domain-Driven Design principles
- Repository / Service-based separation
- DTOs
- Dependency Inversion

### Frontend
- Angular 22
- TypeScript
- RxJS
- SCSS
- Angular Router
- Angular Signals

### Tools
- Visual Studio
- SQL Server
- Git & GitHub
- Swagger / OpenAPI

## Project Architecture

The backend is organized into four main layers:

```text
StudentStudyTracker/
│
├── StudentStudyTracker.API/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Extensions/
│   └── Program.cs
│
├── StudentStudyTracker.Application/
│   ├── DTOs/
│   ├── Interfaces/
│   ├── Services/
│   └── Exceptions/
│
├── StudentStudyTracker.Domain/
│   ├── Entities/
│   └── Constants/
│
├── StudentStudyTracker.Infrastructure/
│   ├── Identity/
│   ├── Persistence/
│   ├── Configurations/
│   └── Migrations/
│
├── studytracker-web/
│   ├── src/
│   │   └── app/
│   │       ├── core/
│   │       ├── i18n/
│   │       ├── pages/
│   │       └── shared/
│   └── package.json
│
└── StudentStudyTracker.slnx
```

## Database Design

The application uses SQL Server with Entity Framework Core Code First.

Main entities include:

- AcademicYearLevel
- Subject
- Chapter
- Lesson
- StudentLessonProgress
- WeeklyPlan
- WeeklyPlanItem
- ApplicationUser (ASP.NET Identity)

The database context is `AppDbContext`, located in the Infrastructure layer.

## Getting Started

### Prerequisites

Make sure you have installed:

- .NET 10 SDK
- SQL Server
- Node.js and npm
- Angular CLI (if you want to use the CLI globally)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/mohamed-mostafa-ragab/StudentStudyTracker.git
cd StudentStudyTracker
```

### 2. Configure the Database

Open:

`StudentStudyTracker.API/appsettings.json`

Update the `DefaultConnection` connection string to match your SQL Server configuration.

Example:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=StudentStudyTrackerDb;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

### 3. Configure User Secrets

The API requires a JWT signing key of at least 32 characters.

From the repository root, run:

```powershell
dotnet user-secrets set "Jwt:Key" "YOUR_SECURE_RANDOM_KEY_AT_LEAST_32_CHARACTERS" --project StudentStudyTracker.API
```

To create the initial administrator account, configure:

```powershell
dotnet user-secrets set "AdminSeed:Email" "admin@example.com" --project StudentStudyTracker.API

dotnet user-secrets set "AdminSeed:Password" "YOUR_STRONG_ADMIN_PASSWORD" --project StudentStudyTracker.API

dotnet user-secrets set "AdminSeed:FullName" "System Administrator" --project StudentStudyTracker.API
```

Use your own secure credentials. Do not commit secrets or real passwords to GitHub.

### 4. Apply Database Migrations

The repository already includes an initial migration named `InitialCreate`.

Install the Entity Framework Core CLI tool if you do not have it:

```bash
dotnet tool install --global dotnet-ef --version 10.0.13
```

Restore dependencies:

```bash
dotnet restore
```

Apply the existing migrations:

```bash
dotnet ef database update --project StudentStudyTracker.Infrastructure --startup-project StudentStudyTracker.API --context AppDbContext
```

This creates or updates the database schema.

**Important:** Run the migration before starting the API for the first time. The application seeds Identity roles and the optional administrator account during startup, but it does not automatically apply database migrations.

### 5. Run the Backend

```bash
dotnet run --project StudentStudyTracker.API
```

The configured development URLs are:

- HTTPS: `https://localhost:7177`
- HTTP: `http://localhost:5059`

The OpenAPI document is available in Development at:

`https://localhost:7177/openapi/v1.json`

### 6. Run the Angular Frontend

Open another terminal:

```bash
cd studytracker-web
npm install
npm start
```

Open:

`http://localhost:4200`

The frontend API URL is configured in:

`studytracker-web/src/environments/environment.ts`

Default API URL:

```typescript
apiUrl: 'https://localhost:7177'
```

Make sure the backend is running and that the frontend origin is included in the API's CORS configuration.

If your browser does not trust the local HTTPS development certificate, run:

```bash
dotnet dev-certs https --trust
```

## API Endpoints

All endpoints use the `/api` prefix.

### Authentication

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET | `/api/auth/me` | Authenticated |
| POST | `/api/auth/change-password` | Authenticated |

### Academic Curriculum

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/year-levels` | Authenticated |
| GET | `/api/year-levels/{yearLevelId}/subjects` | Authenticated |
| GET | `/api/subjects/{subjectId}/chapters` | Authenticated |
| GET | `/api/chapters/{chapterId}/lessons` | Authenticated |

### Student Progress

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/progress/lessons/{lessonId}` | Student |
| PUT | `/api/progress/lessons/{lessonId}` | Student |
| GET | `/api/progress/chapters/{chapterId}` | Student |

### Weekly Study Plans

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/weekly-plans` | Student |
| POST | `/api/weekly-plans/items` | Student |
| PUT | `/api/weekly-plans/items/{id}` | Student |
| POST | `/api/weekly-plans/items/{id}/complete` | Student |
| DELETE | `/api/weekly-plans/items/{id}/complete` | Student |
| DELETE | `/api/weekly-plans/items/{id}` | Student |

### Dashboard

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/dashboard` | Student |

Optional query parameters:
- `yearLevelId`: Filter dashboard statistics by academic year level.

### Admin Management

All endpoints in this section require the Admin role.

| Method | Endpoint |
|---|---|
| GET | `/api/admin/year-levels` |
| POST | `/api/admin/year-levels` |
| PUT | `/api/admin/year-levels/{id}` |
| GET | `/api/admin/year-levels/{yearLevelId}/subjects` |
| POST | `/api/admin/subjects` |
| PUT | `/api/admin/subjects/{id}` |
| GET | `/api/admin/subjects/{subjectId}/chapters` |
| POST | `/api/admin/chapters` |
| PUT | `/api/admin/chapters/{id}` |
| GET | `/api/admin/chapters/{chapterId}/lessons` |
| POST | `/api/admin/lessons` |
| PUT | `/api/admin/lessons/{id}` |

## Authentication & Authorization

The application uses ASP.NET Core Identity for user management and JWT Bearer tokens for API authentication.

Two main roles are supported:

- **Student:** Can access published curriculum, personal progress, dashboard, and weekly study plans.
- **Admin:** Can manage academic year levels, subjects, chapters, and lessons.

Newly registered users are assigned the Student role automatically.

The initial Admin account can be created through the `AdminSeed` User Secrets configuration.

## Project Goals

This project was built to practice and demonstrate:

- Building a full-stack application using .NET and Angular.
- Applying Clean Architecture principles.
- Implementing authentication and role-based authorization.
- Designing relational databases using EF Core.
- Building RESTful APIs.
- Connecting an Angular frontend to an ASP.NET Core backend.
- Managing real-world academic workflows.

## Author

**Mohamed Mostafa Ragab**

- GitHub: [mohamed-mostafa-ragab](https://github.com/mohamed-mostafa-ragab)
- Portfolio: [Personal Portfolio](https://mohamed-mostafa-fullstack-portfolio.vercel.app/)

---

If you find this project useful or interesting, feel free to explore the repository and share your feedback.
