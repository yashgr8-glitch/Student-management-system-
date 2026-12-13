# Student Record Management System

A college full-stack project for managing student records and demonstrating linear search and merge sort.

## Features

- Add, edit, delete, search and sort student records.
- Manage department relationships in MySQL.
- Responsive dashboard backed by a C++ REST API.

## Tech stack

React, Vite, C++17, Crow, CMake and MySQL Connector/C++.

## Run locally

1. Run `database/schema.sql` in MySQL.
2. Install a C++17 compiler, CMake, Crow and MySQL Connector/C++.
3. Copy `backend/.env.example` to `backend/.env` and export the database settings in your shell (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`). Do not commit credentials.
4. Build and start the API:

```sh
cd backend
cmake -S . -B build
cmake --build build
./build/student_api
```

In another terminal, from the repository root:

```sh
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite. Keep the API running on the configured proxy port. Adjust CMake dependency paths if required.

## API

| Method | Endpoint |
| --- | --- |
| GET | `/api/health` |
| GET, POST | `/api/students` |
| PUT, DELETE | `/api/students/:id` |

Learning project; local MySQL configuration and integration testing are required before deployment.
