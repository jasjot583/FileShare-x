# React Authentication Setup for FileShareX

## Overview

FileShareX has been enhanced with a **complete React-based frontend** featuring JWT authentication, login/register functionality, and protected routes.

---

## 🏗️ Architecture Changes

### Backend Changes (Spring Boot)

New components added:
1. **User Model** - Database entity for user accounts
2. **AuthService** - Handles registration and login logic
3. **AuthController** - REST endpoints for auth operations
4. **JwtUtil** - JWT token generation and validation
5. **SecurityConfig** - Password encoding and CORS configuration
6. **DTOs** - Data transfer objects for auth requests/responses

### Frontend (New React App)

New structure:
```
frontend/
├── package.json
├── vite.config.js
├── index.html
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── context/
│   │   └── AuthContext.jsx       (Authentication state management)
│   └── components/
│       ├── Login.jsx             (Login page)
│       ├── Register.jsx          (Register page)
│       ├── Upload.jsx            (File upload - React version)
│       ├── ProtectedRoute.jsx    (Route protection)
│       ├── Auth.css              (Auth styling)
│       └── Upload.css            (Upload styling)
└── .gitignore
```

---

## 🔧 Backend Setup

### 1. Dependencies Added to pom.xml

```xml
<!-- Spring Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- JWT (JJWT) -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
```

### 2. New Backend Files Created

**Model:**
- `src/main/java/com/filesharex/model/User.java`

**Repository:**
- `src/main/java/com/filesharex/repository/UserRepository.java`

**Service:**
- `src/main/java/com/filesharex/service/AuthService.java`

**Controller:**
- `src/main/java/com/filesharex/controller/AuthController.java`

**Utilities:**
- `src/main/java/com/filesharex/util/JwtUtil.java`

**DTOs:**
- `src/main/java/com/filesharex/dto/AuthRequest.java`
- `src/main/java/com/filesharex/dto/AuthResponse.java`
- `src/main/java/com/filesharex/dto/UserDto.java`

**Configuration:**
- `src/main/java/com/filesharex/config/SecurityConfig.java`

### 3. Configuration Updated

**application.yml** - Added JWT configuration:
```yaml
app:
  jwtSecret: FileShareXSecretKeyForAuthenticationToken123456789
  jwtExpiration: 86400000  # 24 hours in milliseconds
```

### 4. Backend API Endpoints

#### Authentication Endpoints

**Register User:**
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}

Response (200 OK):
{
  "success": true,
  "message": "Registration successful",
  "token": "eyJhbGc...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

**Login User:**
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "john_doe",
  "password": "password123"
}

Response (200 OK):
{
  "success": true,
  "message": "Login successful",
  "token": "eyJhbGc...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

**Verify Token:**
```
GET /api/auth/verify
Authorization: Bearer eyJhbGc...

Response (200 OK):
{
  "success": true,
  "message": "Token is valid",
  "token": "eyJhbGc...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

**Logout:**
```
POST /api/auth/logout

Response (200 OK):
{
  "success": true,
  "message": "Logout successful"
}
```

#### File Upload (Now Protected)

**Upload Files:**
```
POST /api/upload
Authorization: Bearer eyJhbGc...
Content-Type: multipart/form-data

files: [file1.pdf, file2.docx]
expiry: 24h

Response (200 OK):
{
  "success": true,
  "uuid": "...",
  "shareUrl": "http://localhost:8080/share/...",
  "qrCode": "data:image/png;base64,...",
  "expiryTimestamp": "..."
}

Response (401 Unauthorized):
{
  "success": false,
  "message": "Unauthorized: Please login first"
}
```

---

## 🚀 Frontend Setup

### 1. Install Dependencies

```bash
cd frontend
npm install
```

### 2. Start Development Server

```bash
npm run dev
```

The React app will run on `http://localhost:5173`

### 3. Build for Production

```bash
npm run build
```

---

## 📚 Frontend Features

### Authentication Context

**Location:** `src/context/AuthContext.jsx`

Provides:
- `user` - Current logged-in user
- `token` - JWT token
- `loading` - Loading state
- `error` - Error message
- `register(username, email, password, firstName, lastName)` - Register new user
- `login(username, password)` - Login user
- `logout()` - Logout user
- `isAuthenticated()` - Check if user is logged in

Usage:
```jsx
import { useAuth } from '../context/AuthContext';

function MyComponent() {
  const { user, login, logout, isAuthenticated } = useAuth();
  
  return (
    <>
      {isAuthenticated() && <span>Welcome, {user.username}!</span>}
      <button onClick={logout}>Logout</button>
    </>
  );
}
```

### Protected Routes

**Location:** `src/components/ProtectedRoute.jsx`

Wraps components that require authentication. Redirects to login if not authenticated.

Usage:
```jsx
<ProtectedRoute>
  <Upload />
</ProtectedRoute>
```

### Login Page

**Location:** `src/components/Login.jsx`

Features:
- Username and password form
- Error handling
- Link to registration page
- Redirects to upload page on successful login

### Register Page

**Location:** `src/components/Register.jsx`

Features:
- Username, email, password form
- Optional first/last name
- Password confirmation
- Validation
- Error handling
- Link to login page

### Upload Component

**Location:** `src/components/Upload.jsx`

Features:
- Drag-and-drop file upload
- File selection and removal
- Expiry duration selection
- Upload progress tracking
- Share link display
- QR code display
- User info and logout button
- Requires authentication

---

## 🔐 Security Features

### JWT Authentication

- **Token Generation:** Created on successful login/registration
- **Token Storage:** Stored in localStorage
- **Token Validation:** Verified on every API request
- **Token Expiration:** 24-hour expiration (configurable)
- **Secure Storage:** Token in Authorization header

### Password Security

- **Hashing:** BCrypt password encoder
- **Strength:** Minimum 6 characters required
- **No Plaintext:** Passwords never sent in response

### CORS Configuration

- **Allowed Origins:** `http://localhost:3000`, `http://localhost:5173`
- **Allowed Methods:** GET, POST, PUT, DELETE, OPTIONS
- **Credentials:** Enabled

---

## 🔄 Authentication Flow

### Registration Flow
```
1. User fills registration form
2. Frontend validates input
3. POST /api/auth/register with user data
4. Backend validates and creates user
5. JWT token generated
6. Token stored in localStorage
7. User redirected to upload page
```

### Login Flow
```
1. User enters credentials
2. Frontend validates input
3. POST /api/auth/login
4. Backend validates credentials
5. JWT token generated
6. Token stored in localStorage
7. User redirected to upload page
```

### Protected Route Flow
```
1. User accesses /upload (protected route)
2. ProtectedRoute checks isAuthenticated()
3. If not authenticated, redirect to /login
4. If authenticated, show Upload component
5. Upload component makes request with Authorization header
6. Backend validates token
7. Request proceeds or returns 401
```

### Logout Flow
```
1. User clicks logout button
2. logout() called
3. Token cleared from localStorage
4. User object cleared from state
5. User redirected to login page
```

---

## 🗄️ Database Schema

### USERS Table
```sql
CREATE TABLE users (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at BIGINT NOT NULL
);
```

---

## 📝 Example Usage

### Complete Authentication Flow

1. **Start Backend:**
```bash
mvn spring-boot:run
```

2. **Start Frontend:**
```bash
cd frontend
npm install
npm run dev
```

3. **Register:**
   - Visit http://localhost:5173/register
   - Fill in registration form
   - Click "Register"
   - Automatically logged in

4. **Upload Files:**
   - You're on the upload page
   - Select files
   - Choose expiry time
   - Click "Upload & Share"
   - Get share link and QR code

5. **Logout:**
   - Click "Logout" button
   - Redirected to login page

---

## 🚀 Production Deployment

### Backend Build
```bash
mvn clean package
java -jar target/filesharex-0.0.1-SNAPSHOT.jar
```

### Frontend Build
```bash
cd frontend
npm run build
# Outputs to dist/
```

### Environment Configuration

**Backend (.env or application.yml):**
```yaml
app:
  jwtSecret: your-long-secret-key-here
  jwtExpiration: 604800000  # 7 days in milliseconds
```

**Frontend (.env):**
```
VITE_API_URL=https://api.filesharex.com
```

---

## 🐛 Troubleshooting

### Token Expiration Issues
- JWT tokens expire after 24 hours by default
- Configure `app.jwtExpiration` in application.yml
- Frontend should prompt re-login on token expiration

### CORS Errors
- Ensure `http://localhost:5173` is in allowed origins
- Check SecurityConfig for CORS configuration

### Password Issues
- Minimum 6 characters required
- Passwords are hashed with BCrypt

### Token Not Sent to Backend
- Check Authorization header is set
- Verify token is stored in localStorage
- Check browser DevTools Network tab

---

## 📊 File Locations

### Backend Files
```
FILE/
├── pom.xml (updated)
├── src/main/java/com/filesharex/
│   ├── model/User.java
│   ├── repository/UserRepository.java
│   ├── service/AuthService.java
│   ├── controller/AuthController.java
│   ├── util/JwtUtil.java
│   ├── config/SecurityConfig.java
│   ├── dto/
│   │   ├── AuthRequest.java
│   │   ├── AuthResponse.java
│   │   └── UserDto.java
│   └── controller/FileShareApiController.java (updated)
└── src/main/resources/application.yml (updated)
```

### Frontend Files
```
frontend/
├── package.json
├── vite.config.js
├── index.html
├── .gitignore
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── context/AuthContext.jsx
    └── components/
        ├── Login.jsx
        ├── Register.jsx
        ├── Upload.jsx
        ├── ProtectedRoute.jsx
        ├── Auth.css
        └── Upload.css
```

---

## ✨ Summary

FileShareX now has:
- ✅ User registration and login
- ✅ JWT-based authentication
- ✅ Password hashing with BCrypt
- ✅ Protected routes and API endpoints
- ✅ React frontend with authentication
- ✅ Responsive UI with modern design
- ✅ User session management
- ✅ Token-based API security
- ✅ Logout functionality
- ✅ Error handling and validation

**Next Steps:**
1. Build backend: `mvn clean package`
2. Install frontend: `cd frontend && npm install`
3. Run backend: `mvn spring-boot:run`
4. Run frontend: `cd frontend && npm run dev`
5. Visit http://localhost:5173
