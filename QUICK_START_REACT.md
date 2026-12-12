# FileShareX React Authentication - Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Prerequisites
- Java 17+ and Maven
- Node.js 16+ and npm

---

## Step 1: Start Backend (Terminal 1)

```bash
cd "c:\Users\jasjo\OneDrive\Desktop\FILE"
mvn spring-boot:run
```

**Wait for:**
```
Tomcat started on port 8080
```

---

## Step 2: Start Frontend (Terminal 2)

```bash
cd "c:\Users\jasjo\OneDrive\Desktop\FILE\frontend"
npm install  # First time only
npm run dev
```

**Wait for:**
```
Local: http://localhost:5173/
```

---

## Step 3: Open in Browser

Visit: **http://localhost:5173**

---

## 🔐 Test Authentication

### Register (First Time)
```
1. Click "Register here" link
2. Fill in:
   - Username: testuser
   - Email: test@example.com
   - Password: password123
   - Confirm: password123
3. Click "Register"
4. Automatically logged in → Upload page
```

### Or Login (After Register)
```
1. URL: http://localhost:5173/login
2. Enter credentials:
   - Username: testuser
   - Password: password123
3. Click "Login"
4. Redirected to upload page
```

---

## 📤 Upload Files

```
1. Click "Upload & Share" or
   Drag & drop files to upload zone
2. Select files from your computer
3. Choose expiry:
   - 1 Hour
   - 24 Hours ← Default
   - 7 Days
   - Never
4. Click "Upload & Share"
5. Get:
   - Share URL (copy & paste)
   - QR code (scan with phone)
   - Expiry time
```

---

## 🔗 Share Link

**After upload:**
```
Copy the share URL or scan QR code
Send to anyone
They can download files without login
Link expires after selected time
```

---

## 🚪 Logout

```
Click "Logout" button (top right)
Redirected to login page
Session cleared
```

---

## 📂 Project Structure

```
FILE/
├── Backend (Java/Spring Boot)
│   ├── src/main/java/com/filesharex/
│   │   ├── model/User.java
│   │   ├── controller/AuthController.java
│   │   ├── service/AuthService.java
│   │   └── ...
│   └── src/main/resources/application.yml
│
└── frontend/ (React)
    ├── src/
    │   ├── components/
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   ├── Upload.jsx
    │   │   └── Share.jsx
    │   ├── context/AuthContext.jsx
    │   └── App.jsx
    └── package.json
```

---

## 🔌 API Endpoints

### Register
```
POST /api/auth/register
{
  "username": "user",
  "email": "user@example.com",
  "password": "pass123",
  "firstName": "John",
  "lastName": "Doe"
}
```

### Login
```
POST /api/auth/login
{
  "username": "user",
  "password": "pass123"
}
```

### Verify Token
```
GET /api/auth/verify
Header: Authorization: Bearer {token}
```

### Upload (Protected)
```
POST /api/upload
Header: Authorization: Bearer {token}
FormData: files[], expiry
```

---

## 🔑 Key Features

- ✅ User registration & login
- ✅ JWT token authentication
- ✅ Password hashing (BCrypt)
- ✅ Protected routes
- ✅ Protected API endpoints
- ✅ Session management
- ✅ Logout
- ✅ File sharing with expiry
- ✅ QR code generation
- ✅ Responsive design

---

## 🛠️ Common Commands

```bash
# Backend
mvn clean package      # Build
mvn spring-boot:run    # Run dev
java -jar target/...   # Run prod

# Frontend
npm install            # Install deps
npm run dev            # Dev server
npm run build          # Production build
npm run preview        # Preview prod build
```

---

## 🗂️ Important Files

| File | Purpose |
|------|---------|
| `src/main/java/com/filesharex/controller/AuthController.java` | Auth endpoints |
| `src/main/java/com/filesharex/service/AuthService.java` | Auth logic |
| `src/main/java/com/filesharex/util/JwtUtil.java` | JWT handling |
| `frontend/src/context/AuthContext.jsx` | Auth state |
| `frontend/src/components/Login.jsx` | Login form |
| `frontend/src/components/Register.jsx` | Register form |
| `src/main/resources/application.yml` | Configuration |

---

## 🐛 Troubleshooting

### Backend won't start
```
Error: Port 8080 already in use
Fix: Kill process or use different port:
mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8081"
```

### Frontend won't connect to backend
```
Error: CORS error
Fix: Verify http://localhost:5173 is in SecurityConfig allowed origins
```

### Can't login
```
Check:
1. User exists in database
2. Password is correct
3. Backend is running on 8080
4. Frontend can reach http://localhost:8080
```

---

## 📊 Database

Access H2 Console:
```
URL: http://localhost:8080/h2-console
Credentials: sa / password
```

Check users:
```sql
SELECT * FROM users;
```

---

## 📚 More Documentation

- `REACT_AUTH_SETUP.md` - Detailed setup
- `TESTING_AND_DEPLOYMENT.md` - Full testing guide
- `SYSTEM_ANALYSIS.md` - Architecture overview
- `QUICK_REFERENCE.md` - API reference

---

## ✨ Summary

**To use FileShareX:**

1. **Terminal 1:** `mvn spring-boot:run`
2. **Terminal 2:** `cd frontend && npm install && npm run dev`
3. **Browser:** http://localhost:5173
4. **Register** or **Login**
5. **Upload files**
6. **Share link**
7. **Done!**

---

## 🎯 Next Steps

- [ ] Run local test
- [ ] Try uploading files
- [ ] Share link with others
- [ ] Test on mobile via QR code
- [ ] Read TESTING_AND_DEPLOYMENT.md
- [ ] Deploy to production
