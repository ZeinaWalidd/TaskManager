# Task Manager

Secure REST API for a task management application using modern JavaScript (ESM).

## Features
- User registration and login with JWT authentication
- Protected CRUD operations for personal tasks
- Password hashing with bcrypt
- Input validation (password length atleast 8 characters, one letter, one special character)
- Modern ESM syntax with clean architecture

## Tech Stack
- Node.js + Express (ESM)
- Prisma ORM
- MySQL database
- JWT for authentication
- bcryptjs for password hashing

## Setup Instructions

### 1. Prerequisites
- Node.js (v18+ recommended for full ESM support)
- MySQL running (e.g., via XAMPP)

### 2. Installation
```bash
npm install
npx prisma generate
npx prisma migrate dev --name init
