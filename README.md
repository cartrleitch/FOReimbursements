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
| DB_CONNECTION_STRING | Connection string for DB|
| SmtpSettings__Host | SMTP service host URL |
| SmtpSettings__Port | 587, most likely|
| SmtpSettings__EnableSsl | true, most likely to enable SSL|
| SmtpSettings__Username | Email to be used for sending emails from app |
| SmtpSettings__Password | SMTP password for email |
| Jwt__Key | Key for using JWT |
| Jwt__Issuer | RS25 |
| Jwt__Audience | RS25Client |
| VITE_API_URL | http://localhost:5000 when running locally |
| VITE_BUG_REPORT_EMAIL | Email for receiving bug reports |
| VITE_REIMBURSEMENT_REPORT_EMAIL | Email for receiving reimbursement requests |

### 3. Docker compose up
At root run:
docker compose up --build

## Project Structure
FOReimbursements/  
│  
├── rs25-client/  
│   ├── src/  
│   │   ├── App/  
│   │   ├── Auth/  
│   │   ├── Components/  
│   │   ├── HelperFunctions/  
│   │   ├── services/  
│   └── package.json  
│  
├── RS25/  
│   ├── Controllers/  
│   ├── Models/  
│   ├── Services/  
│   ├── Data/  
│   └── Program.cs  
│  
├── docs/  
│   └── images/  
│  
└── README.md  

## Screenshots

### Dashboard
![Dashboard](docs/images/reim_dashboard.png)

### Account
![Account](docs/images/reim_account.png)

### AI Autofill from Receipt
![AIAutoFill](docs/images/reim_aiautofill.png)

## Planned Features
- Using QuickBooks API to automatically submit reimbursement info upon approval
- Automatically determine account for payment
- Send receipt files in reimbursement request emails, not just as part of the PDF
- Enable bulk upload of receipts
- Allow users to submitting missing info for reimbursement requests if necessary
