# FileShareX Testing & Deployment Guide

## 🧪 Testing the Complete Authentication System

### Prerequisites

- Java 17+ and Maven 3.6+
- Node.js 16+ and npm
- Git (optional)
- Postman or curl (for API testing)

### Backend Setup

#### 1. Build the Backend

```bash
cd "c:\Users\jasjo\OneDrive\Desktop\FILE"
mvn clean package
```

**Expected Output:**
```
[INFO] BUILD SUCCESS
[INFO] Total time: 45.234 s
[INFO] Finished at: 2026-08-30T23:45:00+05:30
```

#### 2. Run the Backend Server

```bash
mvn spring-boot:run
```

**Expected Output:**
```
2026-08-30T23:45:00.000+05:30  INFO com.filesharex.FileShareXApplication : Started FileShareXApplication in 2.633 seconds
2026-08-30T23:45:00.000+05:30  INFO o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080
```

Server is ready when you see:
- ✅ Tomcat started on port 8080
- ✅ H2 database initialized
- ✅ Hibernate DDL executed

**Test Backend:**
```bash
curl http://localhost:8080/api/auth/verify
# Should return 401 Unauthorized (expected, no token)
```

### Frontend Setup

#### 1. Install Dependencies

```bash
cd frontend
npm install
```

**Expected Output:**
```
added 450+ packages in 45s
```

#### 2. Start Development Server

```bash
npm run dev
```

**Expected Output:**
```
VITE v4.5.0  ready in 245 ms

➜  Local:   http://localhost:5173/
➜  press h to show help
```

Frontend is running when you see `Local: http://localhost:5173/`

---

## ✅ Testing Workflows

### Test 1: User Registration

**Step 1: Navigate to Register Page**
```
URL: http://localhost:5173/register
Expected: Registration form displayed
```

**Step 2: Fill Form**
```
Username: testuser
Email: test@example.com
First Name: Test
Last Name: User
Password: password123
Confirm Password: password123
```

**Step 3: Click Register**
```
Expected Response:
- Registration successful message
- Redirected to /upload page
- JWT token stored in localStorage
- User info displayed in header
```

**Verify in Browser Console:**
```javascript
localStorage.getItem('token')  // Should return JWT token
localStorage.getItem('user')   // Should return user data
```

---

### Test 2: User Login

**Step 1: Clear Session (or open new browser)**
```
localStorage.clear()
```

**Step 2: Navigate to Login**
```
URL: http://localhost:5173/login
Expected: Login form displayed
```

**Step 3: Fill Form**
```
Username: testuser
Password: password123
```

**Step 4: Click Login**
```
Expected Response:
- Login successful message
- Redirected to /upload page
- JWT token stored in localStorage
- User info displayed
```

**Test Wrong Password:**
```
Username: testuser
Password: wrongpassword
Expected: "Invalid username or password" error
```

---

### Test 3: Protected Routes

**Step 1: Without Authentication**
```
Try to access: http://localhost:5173/upload (while logged out)
Expected: Redirect to http://localhost:5173/login
```

**Step 2: With Authentication**
```
Login first, then access: http://localhost:5173/upload
Expected: Upload page displayed
```

---

### Test 4: File Upload

**Step 1: Navigate to Upload Page**
```
URL: http://localhost:5173/upload
Expected: Upload interface displayed with logged-in user info
```

**Step 2: Create Test Files**
```bash
# Create test file 1
echo "Test file 1 content" > test_upload_1.txt

# Create test file 2
echo "Test file 2 content" > test_upload_2.txt
```

**Step 3: Select Files**
```
- Drag & drop test_upload_1.txt and test_upload_2.txt
  OR
- Click upload zone and select files
Expected: Files appear in "Selected Files" list
```

**Step 4: Select Expiry**
```
Dropdown: 24 Hours (default)
```

**Step 5: Upload Files**
```
Click "Upload & Share"
Expected Response:
- Progress bar shows 0% → 100%
- Success message displayed
- Share URL displayed
- QR code displayed
- Expiry info shown
```

**Verify Upload:**
```javascript
// In browser console
fetch('http://localhost:8080/api/share/{{uuid}}')
  .then(r => r.text())
  .then(console.log)
```

---

### Test 5: Share Link Access

**Step 1: Get Share UUID**
```
From upload result, copy UUID:
64fa087e-c45d-4ea7-9d89-6555c7eb0c43
```

**Step 2: Share Link URL**
```
http://localhost:5173/share/64fa087e-c45d-4ea7-9d89-6555c7eb0c43
```

**Step 3: Open in New Tab/Browser**
```
Expected:
- Share page displayed
- "Shared Files Ready" status shown
- Files available for download
- No login required
```

**Step 4: Test Invalid Link**
```
URL: http://localhost:5173/share/invalid-uuid
Expected: "Link not found" message displayed
```

---

### Test 6: Logout

**Step 1: Navigate to Upload Page**
```
URL: http://localhost:5173/upload
```

**Step 2: Click Logout Button**
```
Expected:
- Redirected to http://localhost:5173/login
- JWT token cleared from localStorage
- User data cleared
```

**Step 3: Try to Access Upload**
```
Try: http://localhost:5173/upload
Expected: Redirect to login page
```

---

### Test 7: API Testing with Curl

**Test Register:**
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "curluser",
    "email": "curl@example.com",
    "password": "password123",
    "firstName": "Curl",
    "lastName": "User"
  }'

# Expected Response (200 OK):
# {
#   "success": true,
#   "message": "Registration successful",
#   "token": "eyJhbGc...",
#   "user": {...}
# }
```

**Test Login:**
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123"
  }'
```

**Test Verify Token:**
```bash
TOKEN="your_jwt_token_here"
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/auth/verify
```

**Test Protected Upload (without token):**
```bash
curl -X POST http://localhost:8080/api/upload \
  -F "files=@test_upload_1.txt" \
  -F "expiry=24h"

# Expected Response (401 Unauthorized):
# {
#   "success": false,
#   "message": "Unauthorized: Please login first"
# }
```

**Test Protected Upload (with token):**
```bash
TOKEN="your_jwt_token_here"
curl -X POST http://localhost:8080/api/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "files=@test_upload_1.txt" \
  -F "files=@test_upload_2.txt" \
  -F "expiry=24h"

# Expected Response (200 OK):
# {
#   "success": true,
#   "uuid": "...",
#   "shareUrl": "...",
#   "qrCode": "...",
#   "expiryTimestamp": "..."
# }
```

---

## 🐛 Troubleshooting

### Backend Issues

**Issue: Port 8080 already in use**
```bash
# Find process using port 8080
lsof -i :8080

# Kill process
kill -9 <PID>

# Or use different port
java -Dserver.port=8081 -jar target/filesharex-0.0.1-SNAPSHOT.jar
```

**Issue: Database tables not created**
```
Check log for: "Hibernate: create table"
If missing, verify application.yml has: spring.jpa.hibernate.ddl-auto: update
```

**Issue: CORS errors in browser console**
```
Error: Access to XMLHttpRequest at 'http://localhost:8080/api/auth/login' 
from origin 'http://localhost:5173' has been blocked by CORS policy

Solution: Verify SecurityConfig includes:
- configuration.setAllowedOrigins(Arrays.asList("http://localhost:5173"))
```

### Frontend Issues

**Issue: Token not sent with requests**
```
Check:
1. localStorage has token: localStorage.getItem('token')
2. Axios interceptor set: axios.defaults.headers.common['Authorization']
3. Network tab in DevTools shows Authorization header
```

**Issue: Redirect loop on login**
```
Check:
1. AuthContext properly initialized
2. useAuth() hook called correctly
3. ProtectedRoute logic correct
```

**Issue: Files not uploading**
```
Check:
1. JWT token valid and not expired
2. Authorization header present
3. Backend API endpoint accessible
4. File size < 50MB
```

---

## 📊 Database Inspection

### Access H2 Console

```
URL: http://localhost:8080/h2-console
JDBC URL: jdbc:h2:mem:filesharexdb
Username: sa
Password: password
```

### Query User Table

```sql
-- View all users
SELECT * FROM users;

-- View specific user
SELECT * FROM users WHERE username = 'testuser';

-- Count users
SELECT COUNT(*) FROM users;

-- View user with password hash (for verification)
SELECT id, username, email, is_active FROM users;
```

### Query Share Tables

```sql
-- View all share batches
SELECT * FROM share_batch;

-- View all files
SELECT * FROM share_file;

-- Join query - see which files are in which batch
SELECT 
  sb.uuid,
  sb.upload_timestamp,
  sb.expiry_timestamp,
  sf.id,
  sf.original_filename,
  sf.size
FROM share_batch sb
LEFT JOIN share_file sf ON sb.uuid = sf.share_batch_uuid;
```

---

## 🚀 Production Deployment

### Backend Deployment

#### Build for Production
```bash
mvn clean package -DskipTests
# Creates: target/filesharex-0.0.1-SNAPSHOT.jar
```

#### Environment Configuration
```bash
# Create .env file or use system properties
export APP_JWT_SECRET="your-long-secret-key-here"
export APP_JWT_EXPIRATION="604800000"  # 7 days
```

#### Run with Java
```bash
java -jar target/filesharex-0.0.1-SNAPSHOT.jar \
  --server.port=8080 \
  --app.jwtSecret="${APP_JWT_SECRET}"
```

#### Using Docker (Optional)
```dockerfile
FROM eclipse-temurin:17-jre
COPY target/filesharex-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

### Frontend Deployment

#### Build for Production
```bash
cd frontend
npm run build
# Creates: dist/ directory
```

#### Serve Static Files
```bash
# Using Node.js
npx serve dist

# Or copy dist/* to web server (nginx, Apache, etc.)
```

#### Environment Configuration
```
Create frontend/.env.production:
VITE_API_URL=https://api.filesharex.com
```

#### Nginx Configuration Example
```nginx
server {
    listen 80;
    server_name filesharex.com;

    location / {
        root /var/www/filesharex/dist;
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://localhost:8080;
        proxy_set_header Authorization $http_authorization;
    }
}
```

---

## ✨ Post-Deployment Testing

### Test Production URLs

```bash
# Test backend
curl https://api.filesharex.com/api/auth/verify

# Test frontend
curl https://filesharex.com/

# Test HTTPS
curl -I https://filesharex.com/
```

### Monitor Logs

```bash
# Backend logs
tail -f /var/log/filesharex/app.log

# Frontend errors (check browser console at filesharex.com)
```

---

## 📋 Test Checklist

- [ ] Backend builds successfully
- [ ] Backend starts without errors
- [ ] Frontend installs dependencies
- [ ] Frontend starts dev server
- [ ] Register new user
- [ ] Login with credentials
- [ ] Access protected route (redirects to login when logged out)
- [ ] Upload files with authentication
- [ ] Get share link and QR code
- [ ] Access share link without login
- [ ] Download files from share link
- [ ] Logout functionality works
- [ ] Token expired handling
- [ ] Wrong password error handling
- [ ] Empty file upload error
- [ ] File size limit error (>50MB)
- [ ] CORS working correctly
- [ ] H2 database shows records
- [ ] Multiple users can register/login
- [ ] API returns proper status codes

---

## 📞 Support & Resources

### Documentation Files
- `SYSTEM_ANALYSIS.md` - Original architecture
- `QUICK_REFERENCE.md` - API reference
- `REACT_AUTH_SETUP.md` - React authentication guide
- `TESTING_AND_DEPLOYMENT.md` - This file

### Key Files Location
```
Backend:  FILE/src/main/java/com/filesharex/
Frontend: FILE/frontend/src/
Config:   FILE/src/main/resources/application.yml
```

### Technologies
- Spring Boot 3.3.3
- React 18.2.0
- JWT (JJWT) 0.12.3
- BCrypt Password Encoder
- H2 Database
- Vite 4.5.0

---

## 🎯 Summary

The FileShareX authentication system is complete with:

✅ **Backend**
- User registration with validation
- JWT-based login
- Password hashing with BCrypt
- Protected API endpoints
- Token verification
- CORS support

✅ **Frontend**
- React with Vite
- Login/Register pages
- Authentication context
- Protected routes
- Responsive UI
- Token management

✅ **Testing**
- Manual testing workflows
- API testing with curl
- Database inspection
- Error scenarios
- Logout verification

✅ **Deployment**
- Production build process
- Environment configuration
- Docker support
- Nginx configuration
- Monitoring setup

**Next Steps:**
1. Run through the testing checklist
2. Deploy to your server
3. Configure domain and SSL
4. Monitor logs and metrics
