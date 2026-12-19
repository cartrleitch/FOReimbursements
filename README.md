## Five Oaks Reimbursement System
Web app built for Five Oaks Church to improve its existing expense reimbursement system for employees and volunteers. 

Tech stack: React, TypeScript, ASP.NET Core, and PostgreSQL.

## Features
- User authentication and authorization
- AI autofill of purchase details from receipts using OpenAI API
- View reimbursement request history
- Manage submitted reimbursement requests
- Automatically consolidates data into a readable format and emails it to admin for further processing
- Administrative dashboard for managing users and reimbursement requests

## Tech stack

### Frontend
- React
- CSS
- TypeScript
- HTML

### Backend
- ASP.NET Core
- C#
- Entity Framework Core

### Database
- PostgreSQL

### Tools
- Docker
- GitHub

## Installation and Setup

### 1. Clone the repo


| Variable | Description |
|---|---|
| DATABASE_URL | PostgreSQL connection string |
| API_URL | Backend API address |
| JWT_SECRET | Authentication signing secret |
## Screenshots

### Dashboard
![Dashboard](docs/images/reim_dashboard.png)

### Account
![Account](docs/images/reim_account.png)

### AI Autofill from Receipt
![AIAutoFill](docs/images/reim_aiautofill.png)
