# 🎓 CourseConnect – Online Learning Platform

**Connecting Students, Instructors, and Learning Opportunities.**

CourseConnect is a web-based Learning Management System (LMS) designed to provide a centralized platform for online education. It enables students to discover and enroll in courses, instructors to create and manage educational content, and administrators to manage the overall learning environment.

The platform provides role-based dashboards, course management, learning progress tracking, assessments, assignments, notifications, and analytics.

## 🚀 Key Features

### 👨‍🎓 Student Module
- Student registration and secure login.
- Browse and explore available courses.
- Enroll in courses and manage enrolled courses.
- Access course modules, lessons, and learning materials.
- Track learning progress and completed lessons.
- Attempt quizzes and view results.
- Submit assignments and view grades.
- Receive notifications.

### 👨‍🏫 Instructor Module
- Instructor registration and authentication.
- Create, edit, and manage courses.
- Organize courses into modules and lessons.
- Upload learning materials.
- Create quizzes and assignments.
- Evaluate student submissions and provide feedback.
- Monitor student enrollment and performance.
- Access course analytics.

### 🛡️ Admin Module
- Dedicated administrator dashboard.
- Manage students and instructors.
- Manage courses and categories.
- Approve or reject submitted courses.
- Configure platform settings.
- Monitor platform activity.
- Access reports and analytics.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | C# |
| Framework | ASP.NET Core MVC (.NET 10) |
| Frontend | HTML, CSS, JavaScript, Razor Views |
| UI Framework | Bootstrap 5 |
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Authentication | ASP.NET Core Identity |
| Data Visualization | Chart.js |
| Icons | Bootstrap Icons |
| Development Environment | Visual Studio 2022 |

## 🏗️ Project Architecture

```text
CourseConnect/
│
├── Controllers/
│   ├── AccountController.cs
│   ├── AdminController.cs
│   ├── CoursesController.cs
│   ├── StudentController.cs
│   ├── InstructorController.cs
│   ├── LearnController.cs
│   └── FilesController.cs
│
├── Data/
│   ├── ApplicationDbContext.cs
│   └── DbSeeder.cs
│
├── Models/
│   ├── ApplicationUser.cs
│   ├── Course.cs
│   ├── Category.cs
│   ├── Enrollment.cs
│   ├── Module.cs
│   ├── Lesson.cs
│   ├── Quiz.cs
│   └── Assignment.cs
│
├── Services/
│   ├── CourseService.cs
│   ├── EnrollmentService.cs
│   ├── ProgressService.cs
│   ├── QuizService.cs
│   ├── NotificationService.cs
│   └── AnalyticsService.cs
│
├── ViewModels/
├── Views/
├── ViewComponents/
├── wwwroot/
├── App_Data/
│
├── Program.cs
├── appsettings.json
└── CourseConnect.csproj
```

## ⚙️ Installation and Setup

Follow these steps to run CourseConnect locally.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd CourseConnect
```

### 2. Prerequisites

Make sure you have installed:

- Visual Studio 2022 (17.14 or later).
- .NET 10 SDK.
- Microsoft SQL Server or SQL Server LocalDB.
- SQL Server Management Studio (SSMS), recommended.

### 3. Restore Dependencies

```bash
dotnet restore
```

### 4. Configure the Database

The project uses Microsoft SQL Server with Entity Framework Core.

The default development connection string uses SQL Server LocalDB:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=CourseConnectDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
}
```

Update the connection string according to your SQL Server configuration if required.

### 5. Configure Administrator Account

Set the initial administrator credentials using .NET User Secrets:

```bash
dotnet user-secrets set "SeedAdmin:Email" "admin@courseconnect.local"
dotnet user-secrets set "SeedAdmin:Password" "YourStrongPassword123!"
```

Never commit real passwords or database credentials to GitHub.

### 6. Apply Database Migrations

Install Entity Framework Core CLI if required:

```bash
dotnet tool install --global dotnet-ef
```

Create and apply migrations:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### 7. Run the Application

```bash
dotnet run
```

Open the local URL displayed in your terminal to access CourseConnect.

## 🔐 Security Features

- Secure authentication using ASP.NET Core Identity.
- Role-based authorization for Admin, Instructor, and Student.
- Password hashing and account lockout.
- Anti-forgery validation.
- Protected file uploads and downloads.
- Server-side quiz evaluation.
- Course ownership validation.
- Secure database configuration using environment variables or User Secrets.

## 📈 Future Enhancements

The platform can be extended with:

- AI-powered personalized course recommendations.
- Live online classes and video conferencing.
- Real-time chat between students and instructors.
- Automated certificates after course completion.
- Advanced learning analytics.
- Mobile application integration.
- Payment gateway integration.
- AI-based student performance analysis.

## 🎯 Project Objective

The primary objective of CourseConnect is to simplify online education by bringing students, instructors, courses, and learning management tools together in one centralized platform.

It aims to improve accessibility, learning management, student engagement, and educational resource organization through a structured digital learning environment.

## 👥 Contributors

Developed as a collaborative academic project by a team of Computer Science and Engineering students.

**Project Name:** CourseConnect

**Project Type:** Web-Based Learning Management System

## 📄 License

This project is developed for academic and educational purposes.
