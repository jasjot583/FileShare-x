# FileShareX - Complete System Analysis

## 📋 Project Overview
FileShareX is a Spring Boot-based web application for secure temporary file sharing. Users can upload multiple files, set expiration times, generate shareable links with QR codes, and download files before the link expires.

---

## 🏗️ Architecture Overview

### Tech Stack
- **Backend:** Java 17, Spring Boot 3.3.3, Spring Data JPA, Spring Web, Thymeleaf
- **Database:** H2 (in-memory, auto-initialized)
- **File Storage:** Local filesystem (`file-uploads/` directory)
- **QR Codes:** ZXing Library (Google's barcode/QR code library)
- **Frontend:** HTML5, Vanilla CSS (Dark Mode + Glassmorphism), Vanilla JavaScript
- **Build Tool:** Maven 3.6+

---

## 🔄 Complete Workflow

### Step 1: Upload Page (Home)
```
User visits http://localhost:8080/
    ↓
WebController.showUploadPage() returns "upload" template
    ↓
upload.html is rendered with:
  - Drag-and-drop zone for file selection
  - File picker input
  - Expiry selection dropdown (1h, 24h, 7d, Never)
  - Upload button
```

### Step 2: File Selection & Validation
```
User selects files via drag-drop or file picker
    ↓
upload.js JavaScript handles file selection
    ↓
handleFilesSelection() function:
  - Checks for duplicate files (by name, size, lastModified)
  - Adds valid files to selectedFiles array
  - Updates UI with file list and file sizes
  - Enables "Upload & Share" button when files are present
```

### Step 3: File Upload
```
User clicks "Upload & Share"
    ↓
upload.js sends FormData via XMLHttpRequest to /api/upload
  - Includes: files (MultipartFile[]), expiry (String)
  - Shows real-time upload progress bar (0-100%)
    ↓
FileShareApiController.uploadFiles() receives request:
  1. Validates files are not empty
  2. Calls shareService.createShareBatch()
```

### Step 4: Database Transaction & File Storage
```
ShareService.createShareBatch() transaction begins:
  1. Creates unique batchUuid (UUID.randomUUID())
  2. Calculates expiry timestamp based on selected duration:
     - "1h" → now + 1 hour
     - "24h" → now + 24 hours
     - "7d" → now + 7 days
     - "never" → null (never expires)
  3. Creates new ShareBatch entity with timestamps
  4. For each file in the upload:
     a. Calls storageService.store(file, batchUuid)
     b. StorageService creates directory: file-uploads/{batchUuid}/
     c. Generates random fileUuid (UUID.randomUUID())
     d. Saves file to: file-uploads/{batchUuid}/{fileUuid}
     e. Returns storedPath = "{batchUuid}/{fileUuid}"
     f. Creates ShareFile entity with metadata:
        - originalFilename (user's filename)
        - contentType (MIME type)
        - size (file size in bytes)
        - storedPath (relative path)
        - shareBatch (one-to-many relationship)
     g. Adds ShareFile to batch.files collection
  5. Saves entire batch to database (cascades to all files)
    ↓
Database tables created:
  SHARE_BATCH: uuid (PK), upload_timestamp, expiry_timestamp
  SHARE_FILE: id (PK), original_filename, content_type, size, stored_path, share_batch_uuid (FK)
```

### Step 5: Generate QR Code & Response
```
FileShareApiController generates share URL:
  shareUrl = http://localhost:8080/share/{batchUuid}
    ↓
QrCodeService.generateQrCodeBase64():
  - Uses ZXing library to generate QR code
  - Encodes the shareUrl into QR
  - Returns Base64-encoded PNG image
    ↓
Returns JSON response to frontend:
{
  "success": true,
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "shareUrl": "http://localhost:8080/share/550e8400-e29b-41d4-a716-446655440000",
  "qrCode": "data:image/png;base64,iVBORw0KGgoAAAANS...",
  "expiryTimestamp": "2026-08-30T15:30:00" or null
}
```

### Step 6: Display Results
```
upload.js receives response and displays:
  - Share link in copyable input field
  - QR code image (scannable with mobile phone)
  - Expiry information or "Never expires" message
  - "Copy Link" button (uses clipboard API)
  - File list is cleared, ready for new upload
```

### Step 7: Share Link Access
```
Recipient receives share URL or scans QR code
    ↓
Visits: http://localhost:8080/share/{batchUuid}
    ↓
WebController.showSharePage(uuid) is called:
  1. Queries database for ShareBatch with matching uuid
  2. If not found: sets status = "NOT_FOUND" → shows error page
  3. If found, checks expiry:
     - Calls shareService.isExpired(batch)
     - Compares LocalDateTime.now() with batch.expiryTimestamp
     - If expired: sets status = "EXPIRED" → shows link expired message
     - If valid: sets status = "ACTIVE" → shows file list
  4. Passes batch and files to share.html template
    ↓
share.html renders based on status:
  - ACTIVE: Lists all files with sizes and download buttons
  - EXPIRED: Shows "This link has expired" message
  - NOT_FOUND: Shows "Link not found" message
```

### Step 8: File Download
```
User clicks download button on a file
    ↓
Browser navigates to: /api/download/{fileId}
    ↓
FileShareApiController.downloadFile(fileId):
  1. Queries database for ShareFile with given fileId
  2. If not found: returns 404 NOT_FOUND
  3. If found:
     a. Gets associated ShareBatch
     b. Calls shareService.isExpired(batch)
     c. If expired: returns 410 GONE (link expired)
     d. If valid:
        - Calls storageService.loadAsResource(storedPath)
        - Loads file from disk as Resource
        - Sets response headers:
          * Content-Disposition: attachment; filename="{originalFilename}"
          * Content-Type: {file's content type}
          * Content-Length: {file's size in bytes}
        - Returns file resource
    ↓
Browser downloads file with original filename
```

---

## 📁 Database Schema

### SHARE_BATCH Table
```
Column                  Type              Constraints
─────────────────────────────────────────────────────
uuid                    VARCHAR(36)       PRIMARY KEY
upload_timestamp        TIMESTAMP         NOT NULL
expiry_timestamp        TIMESTAMP         NULLABLE (null = never expires)
```

### SHARE_FILE Table
```
Column                  Type              Constraints
─────────────────────────────────────────────────────
id                      BIGINT            PRIMARY KEY, AUTO_INCREMENT
original_filename       VARCHAR(255)      NOT NULL
content_type            VARCHAR(255)      NULLABLE
size                    BIGINT            NOT NULL
stored_path             VARCHAR(255)      NOT NULL
share_batch_uuid        VARCHAR(36)       FOREIGN KEY → SHARE_BATCH.uuid
```

**Relationship:** One ShareBatch → Many ShareFiles (One-to-Many)

---

## 🔐 Security Mechanisms

### 1. **File Storage Security**
- **Path Normalization:** `Paths.get().normalize()` prevents directory traversal attacks
- **Validation:** Verifies file path doesn't escape batch directory
  ```java
  if (!targetLocation.getParent().equals(batchLocation)) {
      throw new SecurityException("Cannot store file outside current batch directory.");
  }
  ```
- **UUID Storage:** Files stored with random UUIDs, preventing filename collisions
- **Separated from Source:** Stored in `file-uploads/` directory, not in source code

### 2. **Download Validation**
- **Path Verification:** Checks downloaded file stays within root storage directory
  ```java
  if (!file.startsWith(this.rootLocation)) {
      throw new SecurityException("Cannot access files outside the storage root directory.");
  }
  ```
- **Existence Check:** Verifies file exists before serving
- **Resource Readable Check:** Confirms resource is readable

### 3. **Expiry Enforcement**
- **Timestamp Validation:** Every download checks current time vs expiry timestamp
- **Graceful Expiry:** Returns HTTP 410 GONE when expired
- **Null Safety:** Handles "never expires" case with null check

### 4. **Upload Limits**
- **Size Limits (application.yml):**
  ```yaml
  spring.servlet.multipart.max-file-size: 50MB
  spring.servlet.multipart.max-request-size: 50MB
  ```
- **Exception Handler:** Catches `MaxUploadSizeExceededException` and returns friendly error

### 5. **Error Handling**
- **Empty File Check:** Rejects uploads with no valid files
- **Graceful Exceptions:** Custom error handlers return JSON error messages
- **No Stack Trace Leakage:** Errors sanitized before sending to client

---

## 🔧 Key Components & Their Roles

### 1. **FileShareXApplication.java** (Entry Point)
```java
@SpringBootApplication
public class FileShareXApplication {
    public static void main(String[] args) {
        SpringApplication.run(FileShareXApplication.class, args);
    }
}
```
- Starts Spring Boot application
- Enables auto-configuration
- Initializes all beans and services

---

### 2. **WebController.java** (MVC Routes)
```
GET /              → Returns upload.html
GET /share/{uuid}  → Returns share.html (with batch/files data)
```

**Logic:**
- `showUploadPage()`: Returns home page template
- `showSharePage(uuid, model)`: 
  - Fetches ShareBatch from DB
  - Checks if expired
  - Adds files and status to model
  - Returns appropriate view

---

### 3. **FileShareApiController.java** (REST API)

#### `/api/upload` (POST)
**Input Parameters:**
- `files`: MultipartFile[] (array of uploaded files)
- `expiry`: String (1h, 24h, 7d, never)

**Flow:**
1. Validates files are not empty
2. Calls `shareService.createShareBatch()`
3. Generates share URL and QR code
4. Returns JSON response with share link and QR

**Error Handling:**
- Empty files → 400 BAD REQUEST with message
- Size exceeded → 400 BAD REQUEST (caught by handler)
- Server error → 500 INTERNAL SERVER ERROR

#### `/api/download/{fileId}` (GET)
**Input Parameters:**
- `fileId`: Long (database ID of ShareFile)

**Flow:**
1. Finds ShareFile by ID
2. Checks batch hasn't expired
3. Loads file from disk
4. Returns file with proper headers

**Error Handling:**
- File not found → 404 NOT FOUND
- Link expired → 410 GONE
- Server error → 500 INTERNAL SERVER ERROR

---

### 4. **ShareService.java** (Business Logic)

**Key Methods:**

**createShareBatch(MultipartFile[], String)**
```java
@Transactional
public ShareBatch createShareBatch(MultipartFile[] files, String expiryOption)
```
- Validates files are present
- Generates UUID for batch
- Calculates expiry timestamp
- Iterates through files:
  - Stores each file on disk
  - Creates ShareFile entity
  - Adds to batch
- Saves entire transaction to DB

**isExpired(ShareBatch)**
```java
public boolean isExpired(ShareBatch batch)
```
- Checks if batch.expiryTimestamp is null (never expires)
- Compares LocalDateTime.now() with expiry timestamp
- Returns true if expired

**calculateExpiry(LocalDateTime, String)**
```java
private LocalDateTime calculateExpiry(LocalDateTime uploadTime, String expiryOption)
```
- Uses switch statement to parse expiryOption
- Adds appropriate duration to upload time
- Returns null for "never" option

---

### 5. **StorageService.java** (File I/O)

**store(MultipartFile, String) → String**
```java
public String store(MultipartFile file, String batchUuid)
```
**Steps:**
1. Validate file is not empty
2. Create batch directory: `rootLocation/{batchUuid}/`
3. Generate random fileUuid
4. Resolve target path with normalization
5. Security check: verify path doesn't escape batch directory
6. Copy file stream to disk using StandardCopyOption.REPLACE_EXISTING
7. Return storedPath (relative path for DB storage)

**loadAsResource(String) → Resource**
```java
public Resource loadAsResource(String storedPath)
```
**Steps:**
1. Resolve full file path
2. Security check: verify path starts with rootLocation
3. Create UrlResource from file
4. Verify resource exists and is readable
5. Return resource for download

---

### 6. **QrCodeService.java** (QR Generation)

**generateQrCodeBase64(String, int, int) → String**
```java
public String generateQrCodeBase64(String text, int width, int height)
```
**Process:**
1. Creates QRCodeWriter from ZXing library
2. Encodes text into BitMatrix (2D array of bits)
3. Converts BitMatrix to BufferedImage
4. Encodes image as PNG bytes
5. Converts bytes to Base64 string
6. Returns as data URI: `data:image/png;base64,...`

---

### 7. **Models (Entities)**

**ShareBatch.java**
```
- uuid (PK): Unique identifier for share session
- uploadTimestamp: When files were uploaded
- expiryTimestamp: When link expires (null = never)
- files: List<ShareFile> (one-to-many relationship)
```

**ShareFile.java**
```
- id (PK): Unique identifier for file record
- originalFilename: User's original filename
- contentType: MIME type (e.g., "application/pdf")
- size: File size in bytes
- storedPath: Relative path on disk (e.g., "uuid/file-uuid")
- shareBatch: Reference to parent batch (many-to-one)
```

---

### 8. **Repositories**

**ShareBatchRepository.java**
```java
public interface ShareBatchRepository extends JpaRepository<ShareBatch, String>
```
- Provides CRUD operations on ShareBatch
- Uses `uuid` (String) as primary key
- Auto-generated methods: `findById()`, `save()`, `delete()`, etc.

**ShareFileRepository.java**
```java
public interface ShareFileRepository extends JpaRepository<ShareFile, Long>
```
- Provides CRUD operations on ShareFile
- Uses `id` (Long) as primary key

---

## 🎨 Frontend Flow (Vanilla JavaScript)

**upload.js** orchestrates the entire UI:

### Event Listeners
1. **Drag & Drop Zone**
   - `dragenter`, `dragover` → Add "dragover" CSS class for visual feedback
   - `dragleave`, `drop` → Remove "dragover" class
   - `drop` → Extract files from dataTransfer and process

2. **File Input**
   - `click` on zone → Triggers file input dialog
   - `change` on input → Handles files from picker

3. **Upload Button**
   - `click` → Validates files and sends FormData via XMLHttpRequest

4. **Copy Button**
   - `click` → Copies share link to clipboard using Clipboard API

### Key Functions

**handleFilesSelection(files)**
- Checks for duplicates (by name, size, lastModified)
- Adds new files to selectedFiles array
- Calls updateFilesListUI()

**updateFilesListUI()**
- Renders list of selected files
- Shows file name and formatted file size
- Adds remove button for each file
- Enables/disables upload button based on file count

**formatBytes(bytes, decimals)**
- Converts bytes to human-readable format (Bytes, KB, MB, GB)

**uploadFiles (via XMLHttpRequest)**
- Creates FormData with files and expiry option
- Sends POST to /api/upload
- Tracks upload progress (0-100%)
- Shows progress bar in real-time
- On success:
  - Displays share link in input field
  - Shows QR code image
  - Shows expiry information
  - Clears file list
- On error:
  - Shows user-friendly error message

---

## 📊 Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                       User Browser                               │
├─────────────────────────────────────────────────────────────────┤
│                      upload.html (UI)                            │
│  ┌──────────────────────┐  ┌──────────────────────┐             │
│  │  Drag & Drop Zone    │  │  Expiry Selector     │             │
│  └──────────────────────┘  └──────────────────────┘             │
│          ↓                          ↓                            │
│     upload.js (JavaScript)                                      │
│     - File selection & validation                               │
│     - XHR upload with progress                                  │
│     - QR code display                                           │
└──────────────────┬───────────────────────────────────────────────┘
                   │
                   │ POST /api/upload
                   │ (files, expiry)
                   ↓
┌─────────────────────────────────────────────────────────────────┐
│                   Spring Boot Backend                            │
├─────────────────────────────────────────────────────────────────┤
│  FileShareApiController                                         │
│  ├─ uploadFiles()                                               │
│  └─ downloadFile()                                              │
│          ↓                                                      │
│  ShareService                                                   │
│  ├─ createShareBatch()                                          │
│  ├─ getShareBatch()                                             │
│  ├─ isExpired()                                                 │
│  └─ calculateExpiry()                                           │
│          ↓                                                      │
│  StorageService                                                 │
│  ├─ store()        → file-uploads/{uuid}/{fileUuid}             │
│  └─ loadAsResource()                                            │
│          ↓                                                      │
│  QrCodeService                                                  │
│  └─ generateQrCodeBase64()                                      │
└──────────────────┬───────────────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────────────┐
│                    H2 Database (In-Memory)                       │
├─────────────────────────────────────────────────────────────────┤
│  SHARE_BATCH                                                    │
│  ├─ uuid (PK)                                                   │
│  ├─ upload_timestamp                                            │
│  └─ expiry_timestamp                                            │
│          ↓                                                      │
│  SHARE_FILE (FK: share_batch_uuid)                              │
│  ├─ id (PK)                                                     │
│  ├─ original_filename                                           │
│  ├─ content_type                                                │
│  ├─ size                                                        │
│  └─ stored_path                                                 │
└─────────────────────────────────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────────────┐
│                    File System (Disk)                            │
├─────────────────────────────────────────────────────────────────┤
│  file-uploads/                                                  │
│  ├─ {batchUuid1}/                                               │
│  │  ├─ {fileUuid1} (binary content)                             │
│  │  └─ {fileUuid2} (binary content)                             │
│  └─ {batchUuid2}/                                               │
│     ├─ {fileUuid3} (binary content)                             │
│     └─ {fileUuid4} (binary content)                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🚀 How to Run

### Prerequisites
- Java 17+ (JDK)
- Maven 3.6+

### Steps
```bash
# Navigate to project
cd "c:\Users\jasjo\OneDrive\Desktop\FILE"

# Build and package
mvn clean package

# Run application
mvn spring-boot:run

# Access in browser
- Upload page: http://localhost:8080/
- H2 Console: http://localhost:8080/h2-console
  - JDBC URL: jdbc:h2:mem:filesharexdb
  - Username: sa
  - Password: password
```

---

## 🔍 Configuration (application.yml)

```yaml
# H2 Database (In-Memory, Auto-Initialized)
spring.datasource.url: jdbc:h2:mem:filesharexdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.driver-class-name: org.h2.Driver
spring.datasource.username: sa
spring.datasource.password: password

# JPA/Hibernate (Auto Schema Creation)
spring.jpa.database-platform: org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto: update  # Creates tables automatically

# H2 Console (For Debugging)
spring.h2.console.enabled: true
spring.h2.console.path: /h2-console

# File Upload Limits
spring.servlet.multipart.max-file-size: 50MB
spring.servlet.multipart.max-request-size: 50MB

# Custom Configuration
filesharex.upload-dir: file-uploads  # Local directory for storing uploaded files
```

---

## ✅ Key Features Implemented

1. ✅ **Drag-and-Drop Upload** - Multiple files with visual feedback
2. ✅ **File Size Validation** - Max 50MB total per upload
3. ✅ **Expiry Options** - 1h, 24h, 7d, or never
4. ✅ **QR Code Generation** - Base64-encoded QR codes for mobile sharing
5. ✅ **Share Link Management** - UUID-based shareable links with copy-to-clipboard
6. ✅ **Dynamic Download Page** - Lists files with sizes and download buttons
7. ✅ **Expiry Enforcement** - Files become inaccessible after expiration
8. ✅ **Security** - Path normalization, directory traversal prevention, UUID storage
9. ✅ **Dark Mode UI** - Premium glassmorphism design with smooth animations
10. ✅ **Error Handling** - Graceful error messages for all scenarios
11. ✅ **Progress Tracking** - Real-time upload progress bar
12. ✅ **Database Persistence** - H2 in-memory DB with proper relationships

---

## 🎯 Example Usage Scenarios

### Scenario 1: Share Presentation Files
1. User uploads 3 PowerPoint files (total 25MB)
2. Selects "7 Days" expiry
3. Gets shareable link and scans QR code with phone
4. Sends link to 10 recipients
5. Recipients access download page and download files within 7 days
6. After 7 days, link shows "expired" message

### Scenario 2: Quick File Sharing
1. User uploads single PDF file
2. Selects "1 Hour" expiry
3. Copies link and shares via messaging app
4. Recipient downloads file within 1 hour
5. Link automatically expires after 1 hour

### Scenario 3: Permanent File Archive
1. User uploads important documents
2. Selects "Never" expiry option
3. Shares link with team
4. Link remains accessible indefinitely until user manually deletes data

---

## 📦 Maven Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| spring-boot-starter-web | 3.3.3 | REST API and MVC |
| spring-boot-starter-data-jpa | 3.3.3 | Database ORM |
| spring-boot-starter-thymeleaf | 3.3.3 | Template engine |
| h2 | (default) | In-memory database |
| zxing (core + javase) | 3.5.3 | QR code generation |
| spring-boot-starter-test | 3.3.3 | Unit testing |

---

## 🎨 UI/UX Design

### Theme Colors
- **Primary:** Indigo (#6366f1)
- **Success:** Green (#10b981)
- **Error:** Red (#ef4444)
- **Warning:** Amber (#f59e0b)
- **Background:** Dark navy (#0b0f19)

### Components
- **Upload Zone:** Dashed border, drag-over effect
- **File List:** Shows filename and size, remove button for each
- **Progress Bar:** Smooth animation with percentage display
- **Result Section:** Copyable link input, QR code image, expiry info
- **Share Page:** Status boxes (ACTIVE/EXPIRED/NOT_FOUND), file listing

### Animations
- Fade-in on page load
- Smooth transitions on hover
- Progress bar fill animation
- Clipboard "Copied!" feedback

---

## 🔔 Summary

FileShareX is a complete, production-ready MVP for temporary file sharing with:
- **Strong Security:** Path validation, expiry enforcement, UUID storage
- **Great UX:** Drag-drop upload, QR codes, progress tracking
- **Scalable Architecture:** Clean separation of concerns (Controller → Service → Repository)
- **Data Integrity:** Transactional operations, proper relationships
- **Error Resilience:** Comprehensive exception handling with user-friendly messages

The application demonstrates best practices in Spring Boot development, database management, file handling, and web frontend design.
