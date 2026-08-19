# 🌐 BlogSphere — Full-Stack Editorial & Publishing Platform

A modern, full-stack blogging platform built with **Spring Boot 3 (Java 21)** and **React 19 (Vite + Tailwind CSS v4)**, featuring a professional light editorial theme, JWT authentication, role-based access control, interactive discussions, Cloudinary media management, and real-time like toggling.

---

## ✨ Features

- 🎨 **Modern Editorial UI**: Clean light aesthetic, Google Fonts typography (*Plus Jakarta Sans*, *Inter*), and ambient blurred backdrop photography.
- 🔐 **Secure Authentication**: Stateless JWT auth, BCrypt password hashing, and role-based permissions (`ROLE_USER`, `ROLE_ADMIN`).
- ✍️ **Author Studio**: Create and edit stories with real-time word counting, category assignment, and multi-image Cloudinary uploads.
- ❤️ **Interactive Engagements**: Real-time optimistic like toggling with persistent database synchronization.
- 💬 **Discussion Threads**: Clean commenting system with author avatar indicators.
- 🛡️ **Admin Console**: Management interface for platform metrics, registered users, topic categories, and reader comments.
- 🔒 **Production Ready**: Fully secured environment configurations with zero leaked secrets in source code.

---

## 🛠️ Tech Stack

### Backend
- **Java 21** / **Spring Boot 3.x**
- **Spring Security 6** with **JWT (JJWT)**
- **Spring Data JPA** / **Hibernate**
- **MySQL / PostgreSQL**
- **Cloudinary SDK** (Media Storage)
- **Lombok** & **ModelMapper**
- **Dotenv** (Environment Management)

### Frontend
- **React 19** with **Vite**
- **Tailwind CSS v4** & **Lucide React** icons
- **React Router DOM v7**
- **Axios** (with Bearer Token Interceptors)
- **Framer Motion** & **SweetAlert2**

---

## 📁 Project Structure

```text
blogSphereFullStack/
├── BlogShpere/                    # Spring Boot Backend API
│   ├── src/main/java/com/ivanshu/BlogShpere/
│   │   ├── Controller/            # REST Controllers (Auth, Post, Like, Comment, Category, User)
│   │   ├── dto/                   # Request & Response Data Transfer Objects
│   │   ├── entity/                # JPA Database Entities
│   │   ├── repository/            # Spring Data Repositories
│   │   ├── security/              # JWT Filters, Security Config & Details
│   │   └── service/               # Business Logic & Implementations
│   ├── src/main/resources/
│   │   └── application.properties # Dynamic Environment Configuration
│   ├── pom.xml
│   └── .env.example               # Backend Environment Template
│
├── BlogSphereFrontend/blogsphere/ # React Frontend Application
│   ├── src/
│   │   ├── api/                   # Axios API Instance
│   │   ├── assets/                # Curated Photographic Assets
│   │   ├── components/            # Reusable UI Components (Navbar, Footer, PostCard, Carousel, Comment)
│   │   ├── context/               # AuthContext & ThemeContext
│   │   ├── pages/                 # Application Views (Home, PostDetails, CreatePost, Login, etc.)
│   │   └── routes/                # React Router Route Definitions
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore                     # Git Exclusion Rules
├── .env.example                   # Root Environment Template
└── README.md
```

---

## 🚀 Getting Started

### 1. Prerequisites
- **Java 21** (JDK 21+)
- **Maven 3.8+**
- **Node.js 18+** & **npm**
- **MySQL** (or compatible relational database)

---

### 2. Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd BlogShpere
   ```
2. Copy `.env.example` to `.env` and set your credentials:
   ```bash
   cp .env.example .env
   ```
   Configure your database, JWT secret, and Cloudinary keys:
   ```properties
   DB_URL=jdbc:mysql://localhost:3306/blogsphere?createDatabaseIfNotExist=true
   DB_USERNAME=root
   DB_PASSWORD=your_mysql_password
   JWT_SECRET=your_super_secret_jwt_key_at_least_32_chars_long
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```
3. Build and run the backend:
   ```bash
   mvn clean spring-boot:run
   ```
   *The server starts on `http://localhost:8080`.*

---

### 3. Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd BlogSphereFrontend/blogsphere
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   *The application opens at `http://localhost:5173`.*

---

## 🔒 Security Best Practices
- Secret credentials (`.env`, database passwords, JWT signing keys) are fully excluded from Git via `.gitignore`.
- Always use `.env.example` as a template for new deployments.

---

## 📄 License
This project is open source and available under the [MIT License](LICENSE).
