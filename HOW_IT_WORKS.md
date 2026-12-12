# FileShareX with React Authentication - Complete Working Guide

## 📊 System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     BROWSER (React Frontend)                     │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  http://localhost:5173                                   │   │
│  │  ┌────────────┐ ┌──────────┐ ┌────────┐ ┌────────────┐  │   │
│  │  │   Login    │ │ Register │ │ Upload │ │   Share    │  │   │
│  │  │   Page     │ │   Page   │ │  Page  │ │    Page    │  │   │
│  │  └──────┬─────┘ └────┬─────┘ └───┬────┘ └──────┬─────┘  │   │
│  │         │            │           │             │         │   │
│  │         └────────────┴───────────┴─────────────┘         │   │
│  │                      │                                    │   │
│  │              React Router & AuthContext                  │   │
│  │                      │                                    │   │
│  │        JWT stored in localStorage (persistent)           │   │
│  └──────────────────────────────────────────────────────────┘   │
│                          │                                       │
└──────────────────────────┼───────────────────────────────────────┘
                           │ HTTP/REST
                    Authorization: Bearer {JWT}
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              Spring Boot Backend (Java 17)                       │
│                  http://localhost:8080                           │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  REST API Endpoints                                        │ │
│  │  ┌─────────────────┐  ┌────────────┐  ┌──────────────┐   │ │
│  │  │ POST /register  │  │ POST /login│  │ GET /verify  │   │ │
│  │  │ POST /logout    │  │POST /upload│  │ GET /download│   │ │
│  │  │ GET /share/{id} │  │            │  │              │   │ │
│  │  └────────┬────────┘  └─────┬──────┘  └──────┬───────┘   │ │
│  │           │                 │                │            │ │
│  │  ┌────────▼──────────────────▼────────────────▼────────┐  │ │
│  │  │        Security Filter Chain (JWT Auth)            │  │ │
│  │  │  - Extract token from Authorization header        │  │ │
│  │  │  - Validate JWT signature (HS512)                 │  │ │
│  │  │  - Check token expiration                         │  │ │
│  │  │  - Set Spring Security context                    │  │ │
│  │  └────────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Service Layer                                             │ │
│  │  ┌──────────────────┐  ┌──────────────┐                   │ │
│  │  │  AuthService     │  │ ShareService │                   │ │
│  │  │ - register()     │  │ - upload()   │                   │ │
│  │  │ - login()        │  │ - download() │                   │ │
│  │  │ - verifyToken()  │  │ - getShare() │                   │ │
│  │  │ - hashPassword() │  │              │                   │ │
│  │  └────────┬─────────┘  └──────┬───────┘                   │ │
│  │           │                   │                            │ │
│  │  ┌────────▼───────────────────▼────────────────────────┐  │ │
│  │  │  JwtUtil (Token Generation & Validation)           │  │ │
│  │  │ - generateToken(username, userId)                  │  │ │
│  │  │ - validateToken(token)                             │  │ │
│  │  │ - extractUsername(token)                           │  │ │
│  │  │ - extractUserId(token)                             │  │ │
│  │  │ - isTokenExpired(token)                            │  │ │
│  │  │                                                    │  │ │
│  │  │ Algorithm: HS512                                  │  │ │
│  │  │ Secret: FileShareXSecretKeyForAuthentication...   │  │ │
│  │  │ Expiration: 86400000ms (24 hours)                │  │ │
│  │  └────────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Database Layer (JPA Repository)                           │ │
│  │  ┌─────────────────────┐  ┌──────────────────────┐         │ │
│  │  │  USER TABLE         │  │  SHARE_BATCH TABLE   │         │ │
│  │  │ ─────────────────────│  │ ──────────────────────│         │ │
│  │  │ id                  │  │ uuid                 │         │ │
│  │  │ username (unique)   │  │ upload_timestamp     │         │ │
│  │  │ email               │  │ expiry_timestamp     │         │ │
│  │  │ password (BCrypt)   │  │                      │         │ │
│  │  │ first_name          │  │ SHARE_FILE TABLE     │         │ │
│  │  │ last_name           │  │ ──────────────────────│         │ │
│  │  │ created_at          │  │ id                   │         │ │
│  │  │ updated_at          │  │ original_filename    │         │ │
│  │  └─────────────────────┘  │ content_type         │         │ │
│  │                           │ size                 │         │ │
│  │                           │ stored_path (UUID)   │         │ │
│  │                           │ batch_uuid (FK)      │         │ │
│  │                           └──────────────────────┘         │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  File Storage (Disk)                                       │ │
│  │  C:\Users\jasjo\OneDrive\Desktop\FILE\file-uploads\        │ │
│  │  └── {batch-uuid}/                                        │ │
│  │      ├── {file-uuid-1} (binary content)                   │ │
│  │      ├── {file-uuid-2} (binary content)                   │ │
│  │      └── {file-uuid-n} (binary content)                   │ │
│  │                                                            │ │
│  │  Database tracks: original_filename → UUID mapping        │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  H2 Database (In-Memory)                                   │ │
│  │  Access: http://localhost:8080/h2-console                │ │
│  │  Username: sa                                             │ │
│  │  Password: password                                       │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔐 Authentication Flow

### 1️⃣ REGISTRATION FLOW

```
User Registration Form
        ↓
┌─────────────────────────────────────┐
│ Frontend: Register.jsx              │
│ ├─ Input validation                │
│ │  ├─ All fields required         │
│ │  ├─ Email format check          │
│ │  ├─ Password length ≥ 6 chars  │
│ │  ├─ Passwords match             │
│ └─ Send to backend                 │
└────────┬────────────────────────────┘
         │ POST /api/auth/register
         │ {username, email, password, firstName, lastName}
         ▼
┌─────────────────────────────────────────┐
│ Backend: AuthController                 │
│ └─ register(@RequestBody AuthRequest)   │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ Backend: AuthService.register()         │
│                                         │
│ 1. Check if username already exists     │
│    └─ If yes → Return error             │
│                                         │
│ 2. Hash password with BCrypt (10 rounds)│
│    └─ Input: "password123"              │
│    └─ Output: $2a$10$...encrypted...   │
│                                         │
│ 3. Create User entity                   │
│    └─ Set all fields                    │
│    └─ password = HASHED                 │
│                                         │
│ 4. Save to database                     │
│    └─ INSERT INTO users (...)           │
│    └─ Get userId from DB                │
│                                         │
│ 5. Generate JWT token                   │
│    └─ username, userId, issued_at       │
│    └─ expiration = now + 86400000ms     │
│    └─ Algorithm: HS512                  │
│    └─ Signed with secret key            │
│    └─ Token: eyJhbGci.eyJzdWI.Scp3...  │
│                                         │
│ 6. Return AuthResponse                  │
│    └─ success: true                     │
│    └─ token: "eyJhbGci..."              │
│    └─ user: {id, username, email, ...} │
└────────┬────────────────────────────────┘
         │
         ▼ HTTP 200 OK
┌─────────────────────────────────────┐
│ Frontend: Register.jsx              │
│ ├─ Receive token + user info        │
│ ├─ Store token in localStorage      │
│ ├─ Set AuthContext.user = user      │
│ ├─ Set AuthContext.token = token    │
│ ├─ Set axios default header:        │
│ │  Authorization: Bearer {token}    │
│ └─ Navigate to /upload              │
└────────┬────────────────────────────┘
         │
         ▼
  ✅ User Authenticated
  ✅ Session starts
  ✅ Redirect to Upload Page
```

### 2️⃣ LOGIN FLOW

```
User Login Form
        ↓
┌─────────────────────────────────────┐
│ Frontend: Login.jsx                 │
│ ├─ Input validation                │
│ │  ├─ Username required            │
│ │  ├─ Password required            │
│ └─ Send to backend                 │
└────────┬────────────────────────────┘
         │ POST /api/auth/login
         │ {username, password}
         ▼
┌─────────────────────────────────────────┐
│ Backend: AuthController.login()         │
│ └─ login(@RequestBody AuthRequest)      │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ Backend: AuthService.login()            │
│                                         │
│ 1. Find user by username                │
│    └─ Query: SELECT * FROM users        │
│       WHERE username = ?                │
│    └─ If not found → Return "Invalid"   │
│                                         │
│ 2. Verify password with BCrypt          │
│    └─ Input: "password123"              │
│    └─ Stored: $2a$10$...encrypted...   │
│    └─ BCrypt.checkPassword(input,       │
│       stored)                           │
│    └─ If false → Return "Invalid"       │
│                                         │
│ 3. Generate JWT token                   │
│    └─ Same as registration              │
│    └─ Token: eyJhbGci.eyJzdWI.Scp3...  │
│                                         │
│ 4. Return AuthResponse                  │
│    └─ success: true                     │
│    └─ token: "eyJhbGci..."              │
│    └─ user: {id, username, email, ...} │
└────────┬────────────────────────────────┘
         │
         ▼ HTTP 200 OK
┌─────────────────────────────────────┐
│ Frontend: Login.jsx                 │
│ ├─ Receive token + user info        │
│ ├─ Store token in localStorage      │
│ ├─ Set AuthContext.user = user      │
│ ├─ Set AuthContext.token = token    │
│ ├─ Set axios default header:        │
│ │  Authorization: Bearer {token}    │
│ └─ Navigate to /upload              │
└────────┬────────────────────────────┘
         │
         ▼
  ✅ User Authenticated
  ✅ Session starts
  ✅ Redirect to Upload Page
```

### 3️⃣ PROTECTED REQUEST FLOW (e.g., Upload File)

```
User clicks "Upload & Share"
        ↓
┌─────────────────────────────────────┐
│ Frontend: Upload.jsx                │
│ ├─ Prepare FormData (files, expiry) │
│ ├─ Get token from AuthContext       │
│ ├─ axios.post('/api/upload', ...)   │
│ │  Header: Authorization: Bearer    │
│ │           {token from localStorage}
│ └─ Send to backend                  │
└────────┬────────────────────────────┘
         │ POST /api/upload
         │ Authorization: Bearer eyJhbGci...
         │ Content-Type: multipart/form-data
         ▼
┌─────────────────────────────────────────┐
│ Backend: Security Filter                │
│                                         │
│ 1. Extract token from Authorization     │
│    └─ Get "Bearer eyJhbGci..." header  │
│    └─ Extract: "eyJhbGci..."            │
│                                         │
│ 2. Validate JWT Signature               │
│    └─ Check: HMAC-SHA512(payload,       │
│       secret_key) == signature          │
│    └─ If invalid → Return 401           │
│    └─ If valid → Continue               │
│                                         │
│ 3. Check expiration                     │
│    └─ Token exp_time < now?             │
│    └─ If expired → Return 401           │
│    └─ If valid → Continue               │
│                                         │
│ 4. Extract claims                       │
│    └─ subject (username)                │
│    └─ userId                            │
│    └─ issued_at, expiration             │
│                                         │
│ 5. Set Spring Security context          │
│    └─ SecurityContextHolder.set         │
│       Authentication(authenticated)     │
│                                         │
│ 6. Continue to controller               │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ Backend: FileShareApiController.upload()│
│                                         │
│ 1. Get current authenticated user       │
│    └─ @AuthenticationPrincipal          │
│    └─ Spring provides user from context │
│                                         │
│ 2. Receive files and expiry             │
│    └─ @RequestParam("files")            │
│    └─ @RequestParam("expiry")           │
│                                         │
│ 3. Validate & store                     │
│    └─ Call ShareService.upload(...)     │
│    └─ Generate UUIDs                    │
│    └─ Save to disk                      │
│    └─ Save to DB                        │
│                                         │
│ 4. Return response                      │
│    └─ success: true                     │
│    └─ uuid, shareUrl, qrCode            │
│    └─ expiryTimestamp                   │
└────────┬────────────────────────────────┘
         │
         ▼ HTTP 200 OK
┌─────────────────────────────────────┐
│ Frontend: Upload.jsx                │
│ ├─ Receive response                 │
│ ├─ Display share link               │
│ ├─ Display QR code                  │
│ ├─ Show success message             │
│ └─ Allow copy to clipboard          │
└────────┬────────────────────────────┘
         │
         ▼
  ✅ File uploaded
  ✅ Share link created
  ✅ Ready to share
```

### 4️⃣ JWT TOKEN STRUCTURE

```
JWT Token Format: header.payload.signature

┌─────────────────────────────────────────┐
│ HEADER (Base64 URL encoded)             │
│ {                                       │
│   "alg": "HS512",  ← Algorithm          │
│   "typ": "JWT"                          │
│ }                                       │
└─────────────────────────────────────────┘
eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9

┌─────────────────────────────────────────┐
│ PAYLOAD (Base64 URL encoded)            │
│ {                                       │
│   "sub": "testuser",                    │
│   "userId": 1,                          │
│   "username": "testuser",               │
│   "iat": 1693398624,    ← Issued At     │
│   "exp": 1693485024     ← Expires       │
│ }                       (24h later)     │
└─────────────────────────────────────────┘
eyJzdWIiOiJ0ZXN0dXNlciIsInVzZXJJZCI6MSwi...

┌─────────────────────────────────────────┐
│ SIGNATURE                               │
│                                         │
│ HMACSHA512(                             │
│   base64UrlEncode(header) + "." +       │
│   base64UrlEncode(payload),             │
│   "FileShareXSecretKeyFor...12345678901"
│ )                                       │
│                                         │
│ Result:                                 │
│ Scp3pQZGWDdx5T4k_LqX5p2YVnR0-MxN...   │
└─────────────────────────────────────────┘

Complete Token:
eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiJ0ZXN0dXNlciIsInVzZXJJZCI6MSwi.
Scp3pQZGWDdx5T4k_LqX5p2YVnR0-MxN...
```

### 5️⃣ VERIFICATION FLOW

```
Frontend page reload or AuthContext init
        ↓
┌─────────────────────────────────────┐
│ Frontend: AuthContext.jsx           │
│ ├─ useEffect (component mount)      │
│ ├─ Get token from localStorage      │
│ ├─ If token exists → verifyToken()  │
│ └─ Send to backend                  │
└────────┬────────────────────────────┘
         │ GET /api/auth/verify
         │ Authorization: Bearer {token}
         ▼
┌─────────────────────────────────────────┐
│ Backend: Security Filter + Controller   │
│                                         │
│ 1. Extract & validate token (same as   │
│    protected request above)             │
│                                         │
│ 2. If valid → Get user from DB          │
│    └─ Query by userId from token       │
│    └─ SELECT * FROM users WHERE id = ? │
│                                         │
│ 3. Return user info                     │
│    └─ success: true                     │
│    └─ user: {id, username, email, ...} │
│    └─ token: (echo back same token)     │
│                                         │
│ If token invalid/expired:               │
│ └─ Return HTTP 401 Unauthorized         │
│    └─ success: false                    │
│    └─ message: "Token invalid/expired"  │
└────────┬────────────────────────────────┘
         │
         ▼ HTTP 200 or 401
┌─────────────────────────────────────┐
│ Frontend: AuthContext.jsx           │
│ ├─ If success:                      │
│ │  ├─ setUser(response.data.user)  │
│ │  ├─ Keep token in state           │
│ │  └─ Set axios auth header         │
│ ├─ If 401:                          │
│ │  ├─ logout()                      │
│ │  ├─ clearStorage()                │
│ │  └─ Redirect to /login            │
│ └─ setLoading(false)                │
└────────┬────────────────────────────┘
         │
         ▼
  ✅ User stays logged in or
  ❌ Forced to login again
```

---

## 📄 Key Files & Responsibilities

### Backend

#### 1. **User.java** (Data Model)
```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String username;
    
    private String password;  // BCrypt hashed
    private String email;
    private String firstName;
    private String lastName;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

#### 2. **AuthService.java** (Business Logic)
```
Methods:
├─ register(AuthRequest) → AuthResponse
│  └─ Validates, hashes password, creates user, generates token
│
├─ login(AuthRequest) → AuthResponse
│  └─ Finds user, verifies password, generates token
│
├─ verifyToken(String token) → boolean
│  └─ Validates JWT signature and expiration
│
└─ getUserByToken(String token) → UserDto
   └─ Extracts userId from token, fetches user
```

#### 3. **JwtUtil.java** (Token Handling)
```
Methods:
├─ generateToken(username, userId) → String
│  └─ Creates HS512-signed JWT token (24h expiry)
│
├─ validateToken(token) → boolean
│  └─ Verifies signature and structure
│
├─ extractUsername(token) → String
│  └─ Decodes payload and gets subject
│
└─ isTokenExpired(token) → boolean
   └─ Checks exp claim vs current time
```

#### 4. **AuthController.java** (API Endpoints)
```
Routes:
├─ POST /api/auth/register
│  └─ Public: Create new account
│
├─ POST /api/auth/login
│  └─ Public: Authenticate user
│
├─ GET /api/auth/verify
│  └─ Protected: Validate current session
│
└─ POST /api/auth/logout
   └─ Public: Clear session (frontend just deletes token)
```

#### 5. **SecurityConfig.java** (CORS & JWT Filter)
```
Configuration:
├─ CORS: Allow requests from http://localhost:5173
├─ JWT Filter: Intercept all requests
├─ Auth endpoints: Public (/api/auth/*)
├─ Upload endpoint: Protected (/api/upload)
└─ Share endpoint: Public (/share/*)
```

### Frontend

#### 1. **AuthContext.jsx** (State Management)
```javascript
Context provides:
├─ user: {id, username, email, firstName, lastName}
├─ token: JWT token string
├─ loading: boolean (during API call)
├─ error: error message string
│
├─ Functions:
├─ register(username, email, password, firstName, lastName)
├─ login(username, password)
├─ logout()
├─ isAuthenticated() → boolean
└─ verifyToken() → checks token on page reload
```

#### 2. **Login.jsx** (Login Component)
```
Flow:
├─ User enters username/password
├─ Submit → Call auth.login()
├─ If success → Navigate to /upload
├─ If error → Display error message
└─ Link to register page
```

#### 3. **Register.jsx** (Registration Component)
```
Flow:
├─ User enters all fields
├─ Frontend validation:
│  ├─ All fields required
│  ├─ Password ≥ 6 characters
│  ├─ Passwords match
│  └─ Valid email format
├─ Submit → Call auth.register()
├─ If success → Navigate to /upload
├─ If error → Display error message
└─ Link to login page
```

#### 4. **ProtectedRoute.jsx** (Route Protection)
```javascript
Component:
├─ Wraps routes that need authentication
├─ Check if isAuthenticated()
├─ If yes → Render children
├─ If no → Redirect to /login
└─ Show loading state during verification
```

#### 5. **Upload.jsx** (Protected File Upload)
```
Features:
├─ Drag & drop file upload
├─ File selection & removal
├─ Expiry time selector
├─ Progress bar during upload
├─ Shows share link & QR code on success
├─ Logout button (top right)
├─ User greeting with name
└─ Axios sends Authorization header automatically
```

#### 6. **App.jsx** (Router Configuration)
```javascript
Routes:
├─ /login → <Login />
├─ /register → <Register />
├─ /upload → <ProtectedRoute><Upload /></ProtectedRoute>
├─ /share/:uuid → <Share /> (public)
└─ / → Redirect to /upload
```

---

## 🔄 Data Flow Examples

### Example 1: User Registration & Login

```
1. Browser → http://localhost:5173
   └─ App.jsx routes to /login (no auth)

2. User clicks "Register"
   └─ Navigates to /register

3. User fills form:
   └─ Username: alice
   └─ Email: alice@example.com
   └─ Password: secure123
   └─ First: Alice
   └─ Last: Smith

4. Frontend (Register.jsx):
   └─ Validates locally
   └─ POST /api/auth/register
   └─ Body: {username, email, password, firstName, lastName}

5. Backend (AuthController):
   └─ Calls AuthService.register(request)

6. Backend (AuthService):
   └─ Check if username exists → NO ✓
   └─ Hash password "secure123"
   └─ Create User entity
   └─ Save to DB
   └─ Get userId from DB → 1
   └─ Call JwtUtil.generateToken("alice", 1)
   └─ Generate token:
      - Header: {alg: HS512, typ: JWT}
      - Payload: {sub: alice, userId: 1, ...}
      - Signature: HMACSHA512(header.payload, secret)
   └─ Return AuthResponse:
      {
        success: true,
        token: "eyJhbGci...",
        user: {id: 1, username: "alice", email: "alice@example.com", ...}
      }

7. Frontend (Register.jsx):
   └─ Receive response
   └─ Call setToken("eyJhbGci...")
   └─ Call setUser({id: 1, username: "alice", ...})
   └─ Store in localStorage
   └─ Set axios header: Authorization: Bearer eyJhbGci...
   └─ Navigate to /upload

8. Frontend (ProtectedRoute):
   └─ Check isAuthenticated()
   └─ Return true (token + user present)
   └─ Render <Upload />

9. Frontend (Upload component):
   └─ Display "Welcome, Alice!" with greeting
   └─ Show upload interface
   └─ Logout button ready

✅ User is now registered and logged in!
```

### Example 2: File Upload

```
1. User on /upload page
   └─ Selects 2 files: photo.jpg, document.pdf

2. User clicks "Upload & Share"
   └─ Frontend (Upload.jsx):
   └─ Create FormData:
      {
        files: [photo.jpg, document.pdf],
        expiry: "24h"
      }

3. Axios POST to /api/upload
   └─ Header: Authorization: Bearer eyJhbGci...
   └─ Content-Type: multipart/form-data

4. Backend (Security Filter):
   └─ Extract token: "eyJhbGci..."
   └─ Call JwtUtil.validateToken(token)
   └─ Check signature: HMACSHA512(...) == signature ✓
   └─ Check expiration: iat + 86400000 > now ✓
   └─ Extract claims: username=alice, userId=1
   └─ Set Spring Security context

5. Backend (FileShareApiController):
   └─ @PostMapping("/api/upload")
   └─ Receive files and expiry parameter
   └─ Call ShareService.upload(files, "alice", "24h")

6. Backend (ShareService):
   └─ Generate batch UUID: 64fa087e-c45d-...
   └─ Calculate expiry: now + 24h
   └─ Create ShareBatch entity
   └─ For each file:
   └─ │  - Generate file UUID: 5ee21928-ccd9-...
   └─ │  - Save binary to disk: file-uploads/64fa087e.../5ee21928...
   └─ │  - Create ShareFile entity
   └─ │  - Save to DB
   └─ Generate QR code:
   └─ │  - URL: http://localhost:8080/share/64fa087e-c45d-...
   └─ │  - Encode as PNG Base64
   └─ Persist batch to DB
   └─ Return response:
      {
        success: true,
        uuid: "64fa087e-c45d-...",
        shareUrl: "http://localhost:8080/share/64fa087e-c45d-...",
        qrCode: "data:image/png;base64,iVBORw0KGgoA...",
        expiryTimestamp: "2026-08-31T23:30:24.783506"
      }

7. Frontend (Upload.jsx):
   └─ Receive response
   └─ Display share link in input box
   └─ Display QR code image
   └─ Show success message
   └─ Show expiry info: "Link expires on: 2026-08-31 23:30"
   └─ User can click "Copy Link" to clipboard

✅ Files uploaded and shared!
```

---

## 🔒 Security Features

### 1. **Password Security**
- BCrypt hashing with 10 rounds
- Random salt per password
- One-way hash (cannot decrypt)
- Password stored as: `$2a$10$n9SrsMo8qWLdYePm98p...`

### 2. **JWT Token Security**
- HS512 algorithm (HMAC-SHA512)
- Secret key: `FileShareXSecretKeyForAuthenticationToken123456789`
- Tokens signed with secret
- Cannot be forged without secret
- Expiration: 24 hours
- Tokens verified on every protected request

### 3. **CORS Protection**
- Only requests from `http://localhost:5173` allowed
- Other origins blocked at backend
- Browser enforces additional CORS checks

### 4. **Session Management**
- Stateless: No server-side sessions
- Token stored in browser localStorage
- Token sent with every request
- Logout clears localStorage only

### 5. **Authorization**
- Upload endpoint requires authentication
- Share endpoint is public
- Only authenticated users can upload
- All users can access shared links

---

## ⚙️ Configuration Files

### `application.yml` (Backend)
```yaml
app:
  jwtSecret: FileShareXSecretKeyForAuthenticationToken123456789
  jwtExpiration: 86400000  # 24 hours in milliseconds
```

### `SecurityConfig.java` (Backend)
```java
CORS allowed origins:
  - http://localhost:3000 (old CRA dev server)
  - http://localhost:5173 (Vite dev server)

JWT Filter applies to:
  - All requests starting with /api/

Public endpoints:
  - /api/auth/register
  - /api/auth/login
  - /api/auth/logout
  - /api/auth/verify
  - /share/* (public share pages)
  - /api/download/* (public downloads)

Protected endpoints:
  - /api/upload (requires Bearer token)
```

### `vite.config.js` (Frontend)
```javascript
Proxy configuration:
  /api → http://localhost:8080
  /share → http://localhost:8080
  /upload → http://localhost:8080

This allows:
  - Frontend: axios.post('/api/upload')
  - Proxied to: http://localhost:8080/api/upload
```

---

## 📊 Request/Response Examples

### Register Request
```http
POST http://localhost:8080/api/auth/register
Content-Type: application/json

{
  "username": "alice",
  "email": "alice@example.com",
  "password": "secure123",
  "firstName": "Alice",
  "lastName": "Smith"
}

Response (200 OK):
{
  "success": true,
  "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com",
    "firstName": "Alice",
    "lastName": "Smith"
  }
}
```

### Login Request
```http
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{
  "username": "alice",
  "password": "secure123"
}

Response (200 OK):
{
  "success": true,
  "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com",
    "firstName": "Alice",
    "lastName": "Smith"
  }
}
```

### Upload Request (Protected)
```http
POST http://localhost:8080/api/upload
Authorization: Bearer eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...
Content-Type: multipart/form-data

[Binary file content 1]
[Binary file content 2]
expiry: 24h

Response (200 OK):
{
  "success": true,
  "uuid": "64fa087e-c45d-4ea7-9d89-6555c7eb0c43",
  "shareUrl": "http://localhost:8080/share/64fa087e-c45d-4ea7-9d89-6555c7eb0c43",
  "qrCode": "data:image/png;base64,iVBORw0KGgoAAAA...",
  "expiryTimestamp": "2026-08-31T23:30:24.783506"
}
```

---

## 🚀 Running the System

### Terminal 1: Start Backend
```bash
cd "c:\Users\jasjo\OneDrive\Desktop\FILE"
mvn spring-boot:run
```
Wait for: `Tomcat started on port 8080 with context path ''`

### Terminal 2: Start Frontend
```bash
cd "c:\Users\jasjo\OneDrive\Desktop\FILE\frontend"
npm install  # First time only
npm run dev
```
Wait for: `Local: http://localhost:5173/`

### Browser: Open Application
```
URL: http://localhost:5173
Default redirect: /login page
```

---

## ✅ Testing the Flow

1. **Register new user**
   - Click "Register here"
   - Fill form: testuser / test@example.com / password123 / password123
   - Click "Register"
   - Should redirect to /upload

2. **Upload files**
   - On /upload page
   - Select files via drag-drop or click
   - Choose expiry: "24 Hours"
   - Click "Upload & Share"
   - Get share link + QR code

3. **Share link**
   - Copy share link to clipboard
   - Open in new tab (no login needed)
   - See files available for download

4. **Logout**
   - Click "Logout" button
   - Redirected to /login
   - Session cleared

5. **Login again**
   - Enter username: testuser
   - Enter password: password123
   - Click "Login"
   - Redirected to /upload

---

## 🎯 Summary

**FileShareX React Authentication System is complete!**

- ✅ User registration with validation
- ✅ Secure login with password hashing
- ✅ JWT token authentication (24h expiry)
- ✅ Protected upload endpoint
- ✅ Public share links
- ✅ Protected routes in React
- ✅ Session persistence
- ✅ Logout functionality
- ✅ CORS configuration
- ✅ Full integration backend ↔ frontend

**Key endpoints:**
```
POST  /api/auth/register  → Create account
POST  /api/auth/login     → Sign in
GET   /api/auth/verify    → Check session
POST  /api/upload         → Upload files (protected)
GET   /share/{uuid}       → View files (public)
POST  /api/auth/logout    → Sign out
```

