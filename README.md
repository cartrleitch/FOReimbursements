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
git clone https://github.com/cartrleitch/FOReimbursements.git

cd FOReimbursements

### 2. Setup environment variables
.env in root

| Variable | Description |
|---|---|
| OPENAI_API_KEY | API key for using OpenAI AI features|
| DB_CONNECTION_STRING | API key for using OpenAI AI features|
| SmtpSettings__Host | API key for using OpenAI AI features|
| SmtpSettings__Port | API key for using OpenAI AI features|
| SmtpSettings__EnableSsl | API key for using OpenAI AI features|
| SmtpSettings__Username | API key for using OpenAI AI features|
| SmtpSettings__Password | API key for using OpenAI AI features|
| Jwt__Key | API key for using OpenAI AI features|
| Jwt__Issuer | API key for using OpenAI AI features|
| Jwt__Audience | API key for using OpenAI AI features|
| VITE_API_URL | API key for using OpenAI AI features|
| VITE_BUG_REPORT_EMAIL | API key for using OpenAI AI features|
| VITE_REIMBURSEMENT_REPORT_EMAIL | API key for using OpenAI AI features|

## Screenshots

### Dashboard
![Dashboard](docs/images/reim_dashboard.png)

### Account
![Account](docs/images/reim_account.png)

### AI Autofill from Receipt
![AIAutoFill](docs/images/reim_aiautofill.png)
