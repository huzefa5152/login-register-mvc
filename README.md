# Login & Registration System

![.NET](https://img.shields.io/badge/.NET_Framework-4.7.2-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-6-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A complete user authentication system built with **ASP.NET MVC 5**, featuring login, registration, session management, and role-based admin access using Entity Framework 6 Code-First approach.

---

## Features

- **User Registration** — Create new accounts with form validation
- **User Login** — Session-based authentication with password hashing (SHA1)
- **Admin Auto-Creation** — Default admin user created on first login attempt
- **Role-Based Access** — Admin role support for protected areas
- **Session Management** — Login/logout with server-side session tracking
- **Database Migrations** — EF6 Code-First with automatic schema management
- **Responsive UI** — Bootstrap-powered Razor Views

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | ASP.NET MVC 5 (.NET Framework 4.7.2) |
| ORM | Entity Framework 6 (Code-First) |
| Database | SQL Server 2014+ |
| Auth | SHA1 password hashing + session-based auth |
| Frontend | Razor Views, Bootstrap, jQuery |
| IDE | Visual Studio 2017+ |

## Getting Started

### Prerequisites
- Windows OS
- Visual Studio 2017 or later
- SQL Server 2014 or later
- .NET Framework 4.7.2

### Setup
1. Clone the repository
   ```bash
   git clone https://github.com/huzefa5152/login-register-mvc.git
   ```
2. Open `LoginandRegisterMVC.sln` in Visual Studio
3. Update the connection string in `Web.config`:
   ```xml
   <add name="UserContext" connectionString="Data Source=YOUR_SERVER;Initial Catalog=LoginRegisterDB;Integrated Security=True" providerName="System.Data.SqlClient" />
   ```
   > **Note:** Use a database name that doesn't already exist — EF will create it automatically.
4. Clean and rebuild the solution
5. Press **F5** to run

## Project Structure

```
LoginandRegisterMVC/
├── Controllers/
│   ├── HomeController.cs          # Landing pages
│   └── UsersController.cs         # Login, Register, Logout actions
├── Models/
│   ├── User.cs                    # User entity model
│   └── UserContext.cs             # EF DbContext
├── Views/
│   ├── Home/                      # Home page views
│   ├── Users/
│   │   ├── Login.cshtml           # Login form
│   │   ├── Register.cshtml        # Registration form
│   │   └── Index.cshtml           # User dashboard
│   └── Shared/
│       └── _Layout.cshtml         # Master layout
├── Migrations/                    # EF Code-First migrations
├── App_Start/                     # Route, bundle, filter configs
└── Web.config                     # Connection string & app settings
```

## License

This project is licensed under the MIT License.
