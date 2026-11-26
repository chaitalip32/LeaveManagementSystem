# Leave Management System

## 📌 Project Overview

The **Leave Management System** is a web-based application developed using ASP.NET, C#, ADO.NET, and SQL Server to automate employee leave management and streamline the leave approval process.

The application provides separate modules for Employees, Managers, HR, and Administrators. Employees can apply for leave, managers can review requests, and HR can manage the final approval process.

It also includes email notifications to keep employees informed about leave application updates.

## 🚀 Key Features

- **Employee Management:** Manage employee information and accounts.
- **Leave Application:** Apply for half-day, full-day, and multiple-day leaves.
- **Multi-Level Approval:** Structured leave approval workflow involving Managers and HR.
- **Manager Module:** Review, approve, and reject employee leave requests.
- **HR Module:** Manage leave requests and handle final approval.
- **Email Notifications:** Send email notifications regarding leave request updates.
- **Leave Balance Management:** Maintain and display employee leave balance information.
- **Admin Dashboard:** Manage application-related information and administrative operations.
- **Form Validation:** Validate leave applications and employee information.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ASP.NET Web Forms | Web application development |
| C# | Backend programming |
| ADO.NET | Database connectivity |
| SQL Server | Database management |
| Bootstrap | Responsive UI |
| HTML5 | Page structure |
| CSS3 | Styling |
| JavaScript | Client-side functionality |

## 📂 Project Structure

```text
LeaveManagementSystem/
│
├── Account/              # User account-related functionality
├── Admin/                # Administrator module
├── BLL/                  # Business Logic Layer
├── Common/               # Common application functionality
├── DAL/                  # Data Access Layer
├── Employee/             # Employee module
├── HR/                   # HR module
├── Helpers/              # Helper classes and utilities
├── Images/               # Application images and resources
├── Manager/              # Manager module
├── Models/               # Application models
├── Properties/           # Project properties
├── Styles/               # CSS and styling files
├── Uploads/              # Uploaded files
│   └── ProfileImages/    # Employee profile images
├── scripts/              # JavaScript resources
│
├── Web.config            # Application configuration
├── GenerateHash.aspx     # Hash generation utility
└── ...
```

## 🔄 Application Workflow

1. Employees log in to the application.
2. Employees submit leave applications with the required details.
3. The system validates the leave application.
4. The request is forwarded to the Manager for approval.
5. The Manager reviews and approves or rejects the request.
6. Approved requests proceed to HR for further approval.
7. Email notifications are sent to communicate leave application updates.
8. Employees can track their leave request status.

## ⚙️ Installation and Setup

### Prerequisites

- Visual Studio
- .NET Framework compatible with the project
- SQL Server
- SQL Server Management Studio (SSMS)
- IIS Express

### Steps to Run the Project

**1. Clone the repository**

```bash
git clone https://myaccount.google.com/security?utm_source=chatgpt.com
```

**2. Open the project**

Open `LeaveManagementSystem.sln` in Visual Studio.

**3. Configure the database**

- Create the required database in SQL Server.
- Execute the SQL queries provided in `Table queries file.sql`.
- Update the database connection string with your SQL Server details.

**4. Configure application settings**

Configure the required application settings and email credentials securely. Do not commit passwords or other sensitive credentials to GitHub.

**5. Run the application**

- Build the solution.
- Run the application using IIS Express.
- Access the application through the local browser.

## 🔐 Security Considerations

- Avoid storing database passwords and email credentials directly in publicly accessible source code.
- Use secure configuration management for sensitive information.
- Implement appropriate authentication and authorization for application modules.

## 🎯 Project Objectives

- Automate employee leave management.
- Simplify the leave application and approval process.
- Reduce manual administrative work.
- Provide a structured Manager and HR approval workflow.
- Improve communication through email notifications.
- Maintain organized employee leave records.

## 👩‍💻 Developer

**Chaitali Pednekar**

GitHub: [chaitalip32](https://github.com/chaitalip32)

## 📅 Project Duration

February 2026 – March 2026