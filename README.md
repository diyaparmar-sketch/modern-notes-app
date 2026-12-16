# 📝 NotesAI - Notes Management System

A modern **Notes Management System** built with **Node.js**, **Express.js**, **MongoDB**, and **JWT Authentication**. The application provides secure authentication, complete CRUD functionality, note organization, analytics, and a responsive frontend interface.

---

## 🚀 Features

### 🔐 Authentication

* User Registration
* Secure Login
* JWT Authentication
* Protected Routes
* Password Hashing with bcrypt
* Auto Login
* Logout

### 📝 Notes Management

* Create Notes
* View All Notes
* Update Notes
* Delete Notes (Soft Delete)
* Archive Notes
* Restore Archived Notes
* Search Notes
* Notes by Category
* Notes by Month
* Tags Support

### 📊 Analytics

* Total Notes
* Active Notes
* Archived Notes
* Total Tags
* Monthly Statistics

### 🎨 Frontend

* Modern Dashboard
* Responsive UI
* Dark Theme
* Analytics Cards
* Sidebar Navigation
* User Profile Section

### 🧪 API Testing

* Complete API Collection using **Bruno**

---

# 🛠 Tech Stack

## Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcrypt
* cookie-parser
* dotenv
* CORS

## Frontend

* HTML5
* CSS3
* JavaScript

## Tools

* Bruno API Client
* VS Code
* Git & GitHub

---

# 📂 Project Structure

```text
Notes-App/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   ├── noteController.js
│   └── analyticsController.js
│
├── middleware/
│   └── authMiddleware.js
│
├── models/
│   ├── User.js
│   └── Note.js
│
├── routes/
│   ├── authRoutes.js
│   ├── noteRoutes.js
│   └── analyticsRoutes.js
│
├── public/
│   └── notes-app.html
│
├── .env
├── package.json
└── server.js
```

---

# 📡 API Endpoints

## Authentication

* POST `/api/auth/register`
* POST `/api/auth/login`

## Notes

* POST `/api/notes`
* GET `/api/notes`
* GET `/api/notes/:id`
* PUT `/api/notes/:id`
* PUT `/api/notes/archive/:id`
* DELETE `/api/notes/:id`
* GET `/api/notes/search`
* GET `/api/notes/category`
* GET `/api/notes/month`

## Analytics

* GET `/api/analytics`

---

# 🔒 Security

* JWT Authentication
* Protected APIs
* Password Encryption (bcrypt)
* Environment Variables
* Authorization Middleware

---

# 🧪 API Testing

All APIs are tested using **Bruno API Client**, making it easy to validate endpoints during development.

---

# 🐳 Run with Docker

The app can run in Docker with MongoDB using Docker Compose.

## Prerequisites

* Docker Desktop installed and running

## Files added

* `Dockerfile` - builds the Node.js app image
* `.dockerignore` - keeps `node_modules`, `.git` and `.env` out of the image
* `docker-compose.yml` - runs the app and MongoDB together
* `.env.example` - template for the `.env` file with your secrets

## Run the project

1. Create your `.env` file from the example and set a strong `JWT_SECRET`:

```bash
cp .env.example .env
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"   # paste the output as JWT_SECRET
```

2. Start the containers:

```bash
docker compose up -d --build
```

The API is available at `http://localhost:5000`.

## Useful commands

```bash
docker compose ps              # show running services
docker compose logs app        # show app logs
docker compose down            # stop and remove containers (data is kept)
docker compose down -v         # also delete the database volume
```

## Environment variables

Secrets are read from `.env` (not committed, see `.env.example`). `MONGO_URI` is overridden in `docker-compose.yml` to point at the `mongo` container.

| Variable | Purpose |
| --- | --- |
| `PORT` | App port (5000) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT tokens |
| `JWT_EXPIRE` | Token expiry (for example `7d`) |

> Never commit `.env` or put secrets directly in `docker-compose.yml`.

## Data persistence

MongoDB data is stored in the `mongo-data` Docker volume, so notes remain after the containers are removed and recreated.
# 🚀 Future Improvements

* File Uploads
* Rich Text Editor
* Note Sharing
* Favorites
* Dark/Light Mode
* Email Verification
* Password Reset

---
