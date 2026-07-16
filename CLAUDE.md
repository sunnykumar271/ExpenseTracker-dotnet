# ExpenseTracker Project Documentation

## Project Overview
ExpenseTracker is a web-based expense management application built with ASP.NET MVC 5 and Entity Framework 6. It helps users register, log in, create budgets, record expenses, view summaries, and analyze spending patterns. The project demonstrates core MVC concepts, database-driven development, form handling, session management, and simple reporting features.

## Tech Stack
- Language: C#
- Framework: ASP.NET MVC 5
- .NET Version: 4.7.2
- ORM: Entity Framework 6
- Database: SQL Server
- Frontend: Razor Views, Bootstrap, jQuery

## Project Architecture
The application follows a standard Model-View-Controller (MVC) architecture:
- Controllers manage requests and application flow
- Models define business entities and view models
- Views render the user interface
- DatabaseContext handles database access using Entity Framework

## Folder Structure

### Root Files
- ExpenseTracker.sln — Visual Studio solution file
- ExpenseTracker.csproj — Project file
- ExpenseTracker.csproj.user — User-specific project settings
- Global.asax — Application entry point for ASP.NET
- Global.asax.cs — MVC application startup configuration
- Web.config — Main application configuration and database connection string
- Web.Debug.config — Debug-specific configuration
- Web.Release.config — Release-specific configuration
- packages.config — NuGet package references
- README.md — Project description and screenshots
- ExpenseCategoryHelper.cs — Helper for predefined expense categories

### App_Start
- BundleConfig.cs — Registering CSS/JS bundles
- FilterConfig.cs — Global filters
- RouteConfig.cs — URL routing configuration

### Controllers
- AccountController.cs — User registration, login, dashboard
- BudgetController.cs — Budget creation, update, delete, summaries
- ExpenseController.cs — Expense CRUD operations and budget validation
- HomeController.cs — Home page actions
- ReportsController.cs — Reporting-related views/actions

### Models
- Budget.cs
- BudgetCategory.cs
- BudgetCategoryViewModel.cs
- BudgetSummaryViewModel.cs
- BudgetTrackingViewModel.cs
- CategoryExpense.cs
- CreateCustomBudgetViewModel.cs
- Expense.cs
- ExpensesSummaryViewModel.cs
- LoginViewModel.cs
- RegisterViewModel.cs
- User.cs
- UserDashboardViewModel.cs

### DatabaseContext
- AppDbContext.cs — Entity Framework database context and DbSet definitions

### Views
- Account/ — Login and registration pages
- Budget/ — Budget management pages
- Expense/ — Expense management pages
- Home/ — Home page views
- Reports/ — Reports-related pages
- Shared/ — Shared layout and partial views
- _ViewStart.cshtml — Common view startup logic
- Web.config — View-specific web.config

### Content
- bootstrap.css / bootstrap.min.css
- bootstrap-theme.css / bootstrap-theme.min.css
- Site.css — Custom styling

### Scripts
- JavaScript and jQuery files used by the UI

### Fonts
- Custom font files for the application UI

### Properties
- AssemblyInfo.cs — Assembly metadata

### UserInterfaceScreenshots
- Screenshot images for the application UI

### bin / obj / packages
- Build output and NuGet package directories

## Core Features
- User registration and login
- Expense entry and categorization
- Budget creation with allocation percentages
- Dashboard with summary insights
- Expense and budget management
- Basic reporting and spending analysis

## Important Notes
- The project uses session-based authentication for a simple learning/demo purpose.
- Passwords are stored and compared directly in the current implementation, so it is not production-grade security.
- The connection string is stored in Web.config and should be kept private in real deployments.


