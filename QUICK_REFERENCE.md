# FileShareX - Quick Reference Guide

## 🎯 System at a Glance

### What It Does
FileShareX allows users to upload multiple files, set expiration times, and share download links with QR codes.

### Tech Stack
```
Java 17 + Spring Boot 3.3.3 + H2 Database + Thymeleaf + JavaScript
```

---

## 📍 Request/Response Examples

### 1. File Upload Request
```
POST /api/upload
Content-Type: multipart/form-data

files: [file1.pdf, file2.docx, file3.jpg]
expiry: "24h"
```

**Response (Success - 200 OK):**
```json
{
  "success": true,
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "shareUrl": "http://localhost:8080/share/550e8400-e29b-41d4-a716-446655440000",
  "qrCode": "data:image/png;base64,iVBORw0KGgo...",
  "expiryTimestamp": "2026-08-31T12:30:45"
}
```

**Response (Error - 400 Bad Request):**
```json
{
  "success": false,
  "message": "Cannot upload empty files."
}
```

### 2. Download Request
```
GET /api/download/123
```

**Response (Success - 200 OK):**
- Binary file content with headers:
  - `Content-Disposition: attachment; filename="document.pdf"`
  - `Content-Type: application/pdf`
  - `Content-Length: 2048576`

**Response (Expired - 410 Gone):**
```
This download link has expired.
```

### 3. Share Page View
```
GET /share/550e8400-e29b-41d4-a716-446655440000
```

**Response (Active - 200 OK):**
- Renders share.html with:
  - List of downloadable files
  - File sizes
  - Download buttons
  - Expiry information

**Response (Expired):**
- Shows "This link has expired" message

**Response (Not Found):**
- Shows "Link not found" message

---

## 🗂️ Directory Structure

```
FILE/
├── pom.xml                           (Maven dependencies)
├── README.md                         (Project overview)
├── SYSTEM_ANALYSIS.md               (Detailed analysis - NEW)
├── QUICK_REFERENCE.md               (This file - NEW)
│
├── src/main/
│   ├── java/com/filesharex/
│   │   ├── FileShareXApplication.java       (Spring Boot entry point)
│   │   ├── controller/
│   │   │   ├── FileShareApiController.java  (REST endpoints)
│   │   │   └── WebController.java           (MVC pages)
│   │   ├── model/
│   │   │   ├── ShareBatch.java             (Upload batch entity)
│   │   │   └── ShareFile.java              (File record entity)
│   │   ├── repository/
│   │   │   ├── ShareBatchRepository.java   (DB access for batches)
│   │   │   └── ShareFileRepository.java    (DB access for files)
│   │   └── service/
│   │       ├── ShareService.java           (Business logic)
│   │       ├── StorageService.java         (File I/O)
│   │       └── QrCodeService.java          (QR generation)
│   │
│   └── resources/
│       ├── application.yml                 (App configuration)
│       ├── static/
│       │   ├── css/style.css               (Glassmorphism UI)
│       │   └── js/upload.js                (Frontend logic)
│       └── templates/
│           ├── upload.html                 (Home page)
│           └── share.html                  (Download page)
│
├── src/test/
│   └── java/.../FileShareXApplicationTests.java
│
├── file-uploads/                           (Created at runtime)
│   ├── {batchUuid1}/
│   │   ├── {fileUuid1}
│   │   └── {fileUuid2}
│   └── {batchUuid2}/
│       └── {fileUuid3}
│
└── target/                                 (Maven build output)
```

---

## 🔄 API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/` | Show upload page |
| POST | `/api/upload` | Upload files and get share link |
| GET | `/api/download/{fileId}` | Download a file |
| GET | `/share/{uuid}` | View shared files (download page) |
| GET | `/h2-console` | H2 database admin panel |

---

## 📊 Database Schema

### SHARE_BATCH Table
```
uuid (PK)              VARCHAR(36)  - Unique identifier
upload_timestamp       TIMESTAMP    - When uploaded
expiry_timestamp       TIMESTAMP    - When it expires (NULL = never)
```

### SHARE_FILE Table
```
id (PK)                BIGINT       - Auto-increment
original_filename      VARCHAR      - User's filename
content_type           VARCHAR      - MIME type (e.g., "image/png")
size                   BIGINT       - File size in bytes
stored_path            VARCHAR      - Relative disk path
share_batch_uuid (FK)  VARCHAR(36)  - Link to batch
```

**Relationship:** 1 ShareBatch ← → Many ShareFiles

---

## 🔐 Security Features

| Feature | Implementation |
|---------|-----------------|
| **Path Traversal Prevention** | `Paths.normalize()` + validation |
| **Directory Escape Prevention** | Check if path is within batch directory |
| **Filename Collision** | Random UUID for each file |
| **Expiry Enforcement** | Compare LocalDateTime.now() with expiry_timestamp |
| **Size Limits** | 50MB per file, 50MB per request |
| **Access Control** | UUID-based links (hard to guess) |
| **File Type Validation** | Preserve and serve original MIME types |

---

## 🎨 Frontend Key Functions

### upload.js Functions

```javascript
// File handling
handleFilesSelection(files)        // Process selected files
updateFilesListUI()                // Render file list
formatBytes(bytes)                 // Convert to MB/KB/Bytes

// Upload
uploadFiles()                      // Send files to server
handleProgress(event)              // Update progress bar

// Display
showAlert(message, type)           // Show notification
displayResults(response)           // Show share link + QR

// Utilities
copyToClipboard()                  // Copy link to clipboard
```

---

## ⚙️ Configuration (application.yml)

```yaml
# Database
spring.datasource.url: jdbc:h2:mem:filesharexdb
spring.datasource.username: sa
spring.datasource.password: password

# Auto-create tables
spring.jpa.hibernate.ddl-auto: update

# Upload limits
spring.servlet.multipart.max-file-size: 50MB
spring.servlet.multipart.max-request-size: 50MB

# File storage
filesharex.upload-dir: file-uploads
```

---

## 🚀 Startup Process

```
1. Application Starts
   ↓
2. Spring Boot initializes
   ↓
3. H2 Database created in-memory
   ↓
4. Hibernate creates tables (SHARE_BATCH, SHARE_FILE)
   ↓
5. StorageService.init() creates file-uploads directory
   ↓
6. Controllers registered
   ↓
7. Server ready at http://localhost:8080
```

---

## 📋 Expiry Calculation

| Selection | Duration | Formula |
|-----------|----------|---------|
| 1h | 1 hour | uploadTime + 1 hour |
| 24h | 24 hours | uploadTime + 1 day |
| 7d | 7 days | uploadTime + 7 days |
| never | ∞ | null (no expiration) |

**Check:** `isExpired()` compares `LocalDateTime.now()` > `expiryTimestamp`

---

## 📝 File Storage Layout

When user uploads files with batchUuid `550e8400`:

```
file-uploads/
└── 550e8400-e29b-41d4-a716-446655440000/
    ├── 38f7bc02-5a0d-42d9-81c3-8c7e2b9d3e1a    (originally: document.pdf)
    ├── 72a1d3c8-9e6f-4b2a-9c5f-1b8d4e6f7a9c    (originally: image.jpg)
    └── a5e2f1c9-3b4d-7a9e-2c1f-5d8e7b4a9f2c    (originally: report.xlsx)
```

**Stored in Database:**
```
SHARE_FILE records:
- stored_path: "550e8400-e29b-41d4-a716-446655440000/38f7bc02-5a0d-42d9-81c3-8c7e2b9d3e1a"
  original_filename: "document.pdf"
  
- stored_path: "550e8400-e29b-41d4-a716-446655440000/72a1d3c8-9e6f-4b2a-9c5f-1b8d4e6f7a9c"
  original_filename: "image.jpg"
```

---

## 🎯 Transaction Flow

### Upload Transaction
```java
@Transactional
public ShareBatch createShareBatch(MultipartFile[], String) {
    // Validates input
    // Generates UUID
    // Calculates expiry
    // For each file:
    //   - StorageService.store() → saves to disk
    //   - Creates ShareFile entity
    //   - Adds to batch
    // Saves entire batch → database
    // Returns batch object
}
```

**Atomicity:** If any step fails, entire transaction rolls back (including partially stored files).

---

## 🔍 Error Handling Map

| Error | Status Code | Cause | Response |
|-------|-------------|-------|----------|
| Empty upload | 400 | No files selected | "No files selected for upload" |
| Size exceeded | 400 | >50MB upload | "Total size exceeds 50MB limit" |
| File not found | 404 | Invalid fileId | "File not found" |
| Link expired | 410 | Past expiry time | "This download link has expired" |
| Share not found | 200* | Invalid UUID | Share page shows "Link not found" |
| Server error | 500 | Exception thrown | "Failed to upload files: {error}" |

*Returns 200 but with error status in HTML

---

## 📱 QR Code Generation

```
Input:  "http://localhost:8080/share/550e8400-e29b-41d4-a716-446655440000"
        ↓
ZXing QRCodeWriter encodes text
        ↓
Output: PNG image (250×250 px) with scannable QR code
        ↓
Base64 encoded: "data:image/png;base64,iVBORw0KGgo..."
        ↓
Embedded in HTML: <img src="data:image/png;base64,..." />
```

User scans with phone → Opens share URL → Downloads files

---

## 💾 Data Persistence

- **Database:** H2 in-memory (recreated on restart)
- **Files:** Stored on disk in `file-uploads/` (survives restart)
- **Duration:** Until manually deleted or application restarts (for DB only)

---

## 🎓 Architecture Principles

1. **Separation of Concerns**
   - Controllers: HTTP routing
   - Services: Business logic
   - Repositories: Data access
   - Models: Data representation

2. **Single Responsibility**
   - ShareService: Upload coordination and expiry logic
   - StorageService: File I/O operations
   - QrCodeService: QR code generation

3. **Security First**
   - Input validation at service layer
   - Path normalization and verification
   - UUID-based access (not predictable IDs)

4. **User Experience**
   - Real-time upload progress
   - Instant QR code generation
   - One-click copy link
   - Clear error messages

---

## 🔗 URL Examples

### Valid URLs
```
http://localhost:8080/                                           (Home - upload)
http://localhost:8080/share/550e8400-e29b-41d4-a716-446655440000 (Share page)
http://localhost:8080/api/download/5                             (Download file)
http://localhost:8080/h2-console                                 (DB admin)
```

### Invalid URLs
```
http://localhost:8080/share/invalid-uuid                         → "Link not found"
http://localhost:8080/api/download/9999                          → "File not found"
```

---

## 📈 Scalability Notes

**Current MVP Limitations:**
- Single instance (no clustering)
- In-memory H2 database (data lost on restart)
- Local disk storage (no cloud)
- No user authentication
- No rate limiting
- No file encryption

**Future Improvements:**
- PostgreSQL/MySQL for persistence
- S3/Cloud Storage for files
- Multiple instances with shared storage
- User authentication & quotas
- File encryption at rest
- API rate limiting
- Scheduled cleanup of expired files

---

## 🧪 Testing the System

### Manual Test: Upload & Download
```bash
1. Open http://localhost:8080
2. Drag & drop 3 test files
3. Select "1 Hour" expiry
4. Click "Upload & Share"
5. Copy the share link
6. Open link in new tab/browser
7. Verify files appear
8. Click download button
9. Verify file downloads with correct name
```

### Manual Test: QR Code
```bash
1. After upload, scan QR code with phone
2. Mobile browser opens share page
3. Click file download
4. File downloads on mobile
```

### Manual Test: Expiry
```bash
1. Upload files with "1 Hour" expiry
2. Wait 1+ hour (or change system time)
3. Try to download file
4. Verify message: "This download link has expired"
5. Share page shows: "This link has expired"
```

---

## 🎬 Example User Journey

```
1. Alice: "I need to share 5 files with Bob"
   → Opens http://localhost:8080

2. Alice: Drags files to upload zone
   → Files appear in list

3. Alice: Selects "24 Hours" expiry
   → Dropdown updated

4. Alice: Clicks "Upload & Share"
   → Progress bar shows 0% → 100%

5. Alice: Sees share link + QR code
   → Copies link to clipboard

6. Alice: Sends link to Bob via email
   → "Check out: http://localhost:8080/share/550e8400-..."

7. Bob: Clicks link or scans QR code
   → Sees "Shared Files Ready" page

8. Bob: Sees list:
   - file1.pdf (2.5 MB)
   - file2.docx (1.2 MB)
   - file3.jpg (3.8 MB)

9. Bob: Clicks "📥" on file1.pdf
   → Browser downloads "file1.pdf"

10. Bob: Downloads remaining files
    → All successful within 24 hours

11. After 24 hours: Link shows "This link has expired"
    → Bob cannot access files anymore
```

---

## 📚 Code Entry Points for Developers

### To Understand Upload Flow
1. Read: `FileShareApiController.uploadFiles()`
2. Read: `ShareService.createShareBatch()`
3. Read: `StorageService.store()`
4. Check: `upload.js` for frontend

### To Understand Download Flow
1. Read: `WebController.showSharePage()`
2. Read: `FileShareApiController.downloadFile()`
3. Read: `StorageService.loadAsResource()`
4. Check: `share.html` for UI

### To Modify Expiry Logic
1. Edit: `ShareService.calculateExpiry()`
2. Update: `upload.html` select options
3. Modify: `upload.js` expiry labels if needed

### To Add New Features
1. Controllers: Add new `@GetMapping` or `@PostMapping`
2. Services: Add business logic
3. Repositories: Add custom queries if needed
4. Templates: Add new HTML page
5. JavaScript: Update frontend

---

## 🆘 Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Files not saving | Permission error | Check `file-uploads/` directory permissions |
| Database empty after restart | H2 in-memory | Expected behavior, add PostgreSQL for persistence |
| QR code not showing | JS error | Check browser console for errors |
| Large files fail | 50MB limit | Increase `max-file-size` in application.yml |
| Share link doesn't work | Wrong UUID | Verify UUID in browser URL bar |

---

## 📞 Support & Documentation

- **README.md** - Project overview and how to run
- **SYSTEM_ANALYSIS.md** - Deep dive into architecture and implementation
- **QUICK_REFERENCE.md** - This file, quick lookup
- **Code Comments** - Inline documentation in source files
- **H2 Console** - http://localhost:8080/h2-console for database inspection

---

**Last Updated:** August 30, 2026  
**Version:** FileShareX MVP 0.0.1
