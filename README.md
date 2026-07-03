# Empire Secrets

Empire Secrets is a secure cloud-based secrets management platform for developers. It allows you to securely store, organize, and access application secrets without relying on local `.env` files.

The platform provides a web dashboard for managing secrets, while applications retrieve them securely through the Empire Secrets SDK and API.

## Features

- Secure secret storage
- End-to-end encrypted secrets
- Project management
- Environment management
- API key management
- Email OTP verification
- Team collaboration (Coming Soon)
- Audit logs (Coming Soon)
- Node.js SDK (Coming Soon)
- REST API
- Secret versioning (Coming Soon)

## Tech Stack

### Frontend

- React
- Vite
- Tailwind CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Nodemailer

## Project Structure


empire-secrets/
├── frontend/
└── backend/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── templates/
│   ├── utils/
│   └── server.js
├── .env.example
├── package.json
└── README.md


## Backend Overview

### config

Application configuration including database connection, environment variables, and encryption settings.

### controllers

Handles incoming requests and returns API responses.

### middleware

Authentication, authorization, error handling, and rate limiting.

### models

MongoDB models for users, projects, environments, secrets, sessions, OTPs, and API keys.

### routes

REST API endpoints.

### services

Business logic including authentication, encryption, email delivery, project management, and secret management.

### templates

Reusable email templates such as:

- Verify OTP
- Reset Password
- Welcome Email
- Team Invitation
- API Key Created

### utils

Reusable helper functions shared across the backend.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/empiretechlabs/empire-secrets.git

Install frontend dependencies:

cd frontend
npm install

Install backend dependencies:

cd ../backend
npm install

Run the frontend:

npm run dev

Run the backend:

npm run dev

License

MIT License

