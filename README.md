# Smart Hostel Room Allocation Portal

A web-based hostel management platform designed to simplify student accommodation and hostel administration through a centralized application. The project uses a React frontend, a Node.js and Express backend, and MongoDB for data storage.

> **Note:** Add your deployed frontend and backend URLs in the Live Demo and Deployment sections below.

---

## 🚀 Live Demo

- **Frontend:** `ADD_YOUR_RENDER_FRONTEND_URL_HERE`
- **Backend API:** `ADD_YOUR_RENDER_BACKEND_URL_HERE`

Replace the two values above with your actual Render URLs after deployment.

---

## 🚀 Project Overview

Managing hostel accommodation involves maintaining student information, room details, and booking records. Handling these activities manually can become time-consuming and difficult to coordinate.

The Smart Hostel Room Allocation Portal aims to provide a centralized web application for organizing hostel-related information and supporting room allocation workflows. It separates the user interface from backend services and stores application data in MongoDB.

## 📌 Problem Statement

Manual hostel administration can involve scattered records, repeated data entry, and difficulty tracking room and booking information. A centralized digital platform can make these processes easier to access and manage.

This project addresses the need for a web-based system that organizes hostel information and provides structured workflows for students and administrators.

## 🎯 Objectives

- Develop a centralized hostel room allocation portal.
- Provide a clear interface for student and administrator workflows.
- Organize room and booking information.
- Provide backend APIs for application operations.
- Store application data using MongoDB.
- Implement authentication support using JWT.
- Protect stored passwords using password hashing.
- Build a maintainable frontend and backend architecture.
- Deploy the application using a cloud hosting platform.

---

## ✨ Key Features

### 🏠 Hostel Management

- Centralized hostel application interface.
- Structured access to hostel-related information.
- Room management through backend APIs.

### 🛏️ Room Management

- Room-related API module.
- Organized room information.
- Backend support for room operations.

### 👨‍🎓 Student Management

- Student-related API module.
- Structured student information management.
- Student-facing application workflows.

### 📋 Booking Management

- Booking-related API module.
- Backend support for booking operations.
- Centralized booking data handling.

### 🔐 Authentication and Security

- JWT-based authentication support.
- Password hashing using bcryptjs.
- Environment-based configuration.
- Backend API structure for protected operations.

### 📊 User Interface

- React-based frontend.
- Component-based application structure.
- Vite development and build tooling.
- Responsive interface design.

> Feature availability and permissions depend on the current implementation. Refer to the source code and API documentation for exact behavior.

---

## 🏗️ System Architecture

```text
                   STUDENT / ADMIN
                          |
                          v
                 React + Vite Frontend
                          |
                     API Requests
                          |
                          v
                  Node.js + Express
                          |
             +------------+------------+
             |            |            |
             v            v            v
        Auth Routes   Room Routes  Student Routes
             |            |            |
             +------------+------------+
                          |
                          v
                    Booking Routes
                          |
                          v
                       Mongoose
                          |
                          v
                      MongoDB
```

### Architecture Benefits

- Separation of frontend and backend.
- Modular API organization.
- Centralized database access.
- Easier maintenance and debugging.
- Scope for future feature expansion.

---

## 🛠️ Technology Stack

### Frontend

- React
- Vite
- JavaScript
- React Router
- Axios
- Lucide React

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcryptjs
- dotenv
- CORS

### Tools and Platforms

- Visual Studio Code
- npm
- Git
- GitHub
- Render
- MongoDB Atlas

---

## 📂 Project Structure

```text
Smart-Hostel-Portal/
│
├── client/                     # React + Vite frontend
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/                     # Node.js + Express backend
│   ├── config/                 # Database configuration
│   ├── controllers/            # Request handlers
│   ├── middleware/             # Middleware
│   ├── models/                 # Mongoose models
│   ├── routes/                 # API route definitions
│   ├── server.js               # Backend entry point
│   ├── seedAdmin.js            # Admin seeding utility
│   └── package.json
│
├── docs/
│   ├── API_DOCUMENTATION.md
│   ├── DATABASE_SCHEMA.md
│   └── TESTING.md
│
├── .gitignore
├── package.json
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Node.js (LTS version recommended)
- npm
- MongoDB or MongoDB Atlas account
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/GOKUL-S2648/hostelroom.git
cd hostelroom
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Configure Frontend Environment

Create a `.env` file inside the `client` directory if the frontend uses an environment variable for the backend API URL.

Example:

```env
VITE_API_URL=http://localhost:5000
```

Use the exact environment variable name referenced by the frontend source code. Vite variables prefixed with `VITE_` are exposed to browser code. Never place database credentials or JWT secrets in frontend environment variables.

### 4. Run the Frontend

From the `client` directory:

```bash
npm run dev
```

Open the local URL displayed in the terminal. Vite commonly uses:

```text
http://localhost:5173
```

### 5. Install Backend Dependencies

Open another terminal from the project root:

```bash
cd server
npm install
```

### 6. Configure Backend Environment

Create a `.env` file inside the `server` directory.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
NODE_ENV=development
```

Replace the example values with your own configuration. Do not commit the real `.env` file to GitHub.

### 7. Run the Backend

From the `server` directory:

```bash
npm run dev
```

The backend uses the configured port, or port `5000` if no port is provided.

Local API base URL:

```text
http://localhost:5000
```

---

## 🔌 Backend API Route Groups

The backend mounts the following route groups:

| Base Route | Description |
|---|---|
| `/api/auth` | Authentication operations |
| `/api/rooms` | Room-related operations |
| `/api/bookings` | Booking-related operations |
| `/api/students` | Student-related operations |

For endpoint methods, request formats, parameters, and response examples, refer to [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md).

---

## 🌐 Deployment

The application can be hosted on Render using separate frontend and backend services.

### Frontend Deployment – Render Static Site

| Setting | Value |
|---|---|
| Service Type | Static Site |
| Repository | `GOKUL-S2648/hostelroom` |
| Branch | `main` |
| Root Directory | `client` |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

Configure the frontend API URL in Render using the environment variable expected by the source code, for example:

```env
VITE_API_URL=YOUR_DEPLOYED_BACKEND_URL
```

### Backend Deployment – Render Web Service

| Setting | Value |
|---|---|
| Service Type | Web Service |
| Repository | `GOKUL-S2648/hostelroom` |
| Branch | `main` |
| Root Directory | `server` |
| Build Command | `npm install` |
| Start Command | `npm start` |

Configure these backend environment variables in Render:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
NODE_ENV=production
```

The backend should listen on the port supplied by Render through `process.env.PORT`.

### After Deployment

1. Copy the deployed backend URL.
2. Set it as the frontend API environment variable in Render.
3. Redeploy the frontend if the environment variable changes.
4. Confirm that the backend can connect to MongoDB.
5. Test student and administrator workflows through the deployed frontend.

### Deployment Links

Update these links with your actual Render URLs:

- **Frontend:** `ADD_YOUR_RENDER_FRONTEND_URL_HERE`
- **Backend:** `ADD_YOUR_RENDER_BACKEND_URL_HERE`

---

## 🔐 Security Considerations

- Keep `.env` files out of Git version control.
- Never publish MongoDB credentials or JWT secrets.
- Use strong, unique secrets in production.
- Store private credentials in Render environment settings.
- Validate incoming API requests on the backend.
- Apply authorization checks to protected operations.
- Restrict database network access where practical.
- Do not commit `node_modules` or generated build files.
- Review administrator account creation and credential handling before production use.

---

## 🧪 Testing

Test the application before release:

- Frontend loading and navigation.
- Authentication and invalid login attempts.
- Protected API access and authorization.
- Room-related operations.
- Booking-related operations.
- Student-related operations.
- Database connection and failure handling.
- Invalid and missing request data.
- Frontend-to-backend API connectivity.
- Responsive behavior on different screen sizes.

Record test results based on actual execution. Do not claim tests have passed unless they have been performed.

---

## 🔮 Future Enhancements

- Additional hostel administration workflows.
- Improved student support and query handling.
- More detailed room availability and allocation views.
- Notifications for booking and allocation updates.
- Enhanced reporting and administrative dashboards.
- Automated API and frontend tests.
- Improved audit logging and security controls.
- Additional accessibility and usability improvements.

---

## 👨‍💻 Repository

**GitHub:** https://github.com/GOKUL-S2648/hostelroom

---

## 📄 Disclaimer

This project is developed for academic and learning purposes. Before production use, it should undergo appropriate security reviews, data protection checks, testing, and operational monitoring.
