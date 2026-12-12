# FileShareX - Architecture Diagrams & Visual Flows

## 1. High-Level System Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER (Browser)                           │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  upload.html              share.html                                    │
│  (Drag-drop UI)          (Download page)                                │
│       ↓                        ↑                                         │
│  upload.js (XHR)         (Thymeleaf template)                           │
│       │                        ↑                                         │
└───────┼────────────────────────┼────────────────────────────────────────┘
        │                        │
        │ POST /api/upload       │ GET /share/{uuid}
        │ GET /api/download/{id} │ GET /
        │                        │
┌───────▼────────────────────────▼────────────────────────────────────────┐
│                    CONTROLLER LAYER (Spring MVC)                        │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────┐    ┌──────────────────────────┐           │
│  │ FileShareApiController  │    │  WebController           │           │
│  ├─────────────────────────┤    ├──────────────────────────┤           │
│  │ POST /api/upload        │    │ GET /                    │           │
│  │ GET /api/download/{id}  │    │ GET /share/{uuid}        │           │
│  │ Exception handlers      │    └──────────────────────────┘           │
│  └─────────────────────────┘                                           │
│           │                              │                              │
└───────────┼──────────────────────────────┼──────────────────────────────┘
            │                              │
┌───────────▼──────────────────────────────▼──────────────────────────────┐
│                       SERVICE LAYER (Business Logic)                    │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ ShareService                                                     │  │
│  │ ├─ createShareBatch(files, expiry)                              │  │
│  │ │  ├─ Validates files                                           │  │
│  │ │  ├─ Generates UUID                                            │  │
│  │ │  ├─ Calculates expiry time                                    │  │
│  │ │  ├─ Calls StorageService.store() for each file                │  │
│  │ │  ├─ Creates ShareFile entities                                │  │
│  │ │  └─ Saves batch to database                                   │  │
│  │ ├─ getShareBatch(uuid)                                          │  │
│  │ ├─ getShareFile(id)                                             │  │
│  │ ├─ isExpired(batch)                                             │  │
│  │ └─ calculateExpiry(uploadTime, expiryOption)                    │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                 │                                        │
│  ┌──────────────────────────────┼────────────────────────────────────┐  │
│  │ StorageService               │                                    │  │
│  │ ├─ store(file, batchUuid)    │                                    │  │
│  │ │  ├─ Creates batch dir      │  ┌──────────────────────────────┐ │  │
│  │ │  ├─ Generates file UUID    │  │ QrCodeService               │ │  │
│  │ │  ├─ Normalizes path        │  │ ├─ generateQrCodeBase64()   │ │  │
│  │ │  ├─ Validates security     │  │ │  ├─ ZXing encoder          │ │  │
│  │ │  ├─ Saves file to disk     │  │ │  ├─ PNG rendering          │ │  │
│  │ │  └─ Returns storedPath     │  │ │  └─ Base64 conversion      │ │  │
│  │ └─ loadAsResource(path)      │  │ └──────────────────────────────┘ │  │
│  │    ├─ Validates path         │                                     │  │
│  │    ├─ Checks boundaries      │                                     │  │
│  │    └─ Returns file Resource  │                                     │  │
│  └──────────────────────────────┼────────────────────────────────────┘  │
│                                 │                                        │
└─────────────────────────────────┼────────────────────────────────────────┘
                                  │
┌─────────────────────────────────▼────────────────────────────────────────┐
│                   REPOSITORY LAYER (Data Access)                         │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────┐         ┌──────────────────────┐              │
│  │ ShareBatchRepository │         │ ShareFileRepository  │              │
│  │ (JpaRepository)      │         │ (JpaRepository)      │              │
│  │ ├─ findById(uuid)    │         │ ├─ findById(id)      │              │
│  │ ├─ save(batch)       │         │ ├─ save(file)        │              │
│  │ └─ ...other CRUD     │         │ └─ ...other CRUD     │              │
│  └──────────────────────┘         └──────────────────────┘              │
│           │                              │                              │
└───────────┼──────────────────────────────┼──────────────────────────────┘
            │                              │
            └──────────────┬───────────────┘
                           │
┌──────────────────────────▼─────────────────────────────────────────────┐
│                    DATABASE LAYER (H2 In-Memory)                       │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌────────────────────────────┐  ┌─────────────────────────────┐   │
│  │ SHARE_BATCH Table          │  │ SHARE_FILE Table            │   │
│  ├────────────────────────────┤  ├─────────────────────────────┤   │
│  │ uuid (PK)                  │  │ id (PK)                     │   │
│  │ upload_timestamp           │  │ original_filename           │   │
│  │ expiry_timestamp           │  │ content_type                │   │
│  └────────────────────────────┘  │ size                        │   │
│           ▲                       │ stored_path                 │   │
│           │                       │ share_batch_uuid (FK) ──┐  │   │
│           │ 1                     └─────────────────────────┼──┘   │
│           │                            ▲ Many             │       │
│           └────────────────────────────┴──────────────────┘       │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
            │
            │
┌───────────▼──────────────────────────────────────────────────────────┐
│                  STORAGE LAYER (File System)                         │
├───────────────────────────────────────────────────────────────────┤
│                                                                    │
│  file-uploads/                                                   │
│  ├─ {batchUuid1}/                                                │
│  │  ├─ {fileUuid1} ← stored file content                         │
│  │  └─ {fileUuid2} ← stored file content                         │
│  ├─ {batchUuid2}/                                                │
│  │  └─ {fileUuid3} ← stored file content                         │
│  └─ {batchUuidN}/                                                │
│     └─ {fileUuidN} ← stored file content                         │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 2. Upload Flow Sequence Diagram

```
User                Browser              Controller           Service            Storage          Database
 │                    │                     │                  │                 │                  │
 ├─ Click upload ────→│                     │                  │                 │                  │
 │                    │ Drag & drop files   │                  │                 │                  │
 │                    │ (load in memory)    │                  │                 │                  │
 │                    │                     │                  │                 │                  │
 │                    │ Click "Upload"      │                  │                 │                  │
 │                    ├──────────────────→  │                  │                 │                  │
 │                    │ POST /api/upload    │                  │                 │                  │
 │                    │ (multipart/form)    │                  │                 │                  │
 │                    │ files: [...]        │                  │                 │                  │
 │                    │ expiry: "24h"       │                  │                 │                  │
 │                    │                     │                  │                 │                  │
 │                    │                     ├─ Validate ──────→│                 │                  │
 │                    │                     │ files empty?     │                 │                  │
 │                    │                     │                  ├─ Generate ────→ │                  │
 │                    │                     │                  │ batchUuid      (mkdir)             │
 │                    │                     │                  │                 │                  │
 │                    │                     │                  ├─ For each file:│                  │
 │                    │                     │                  │                 │                  │
 │                    │                     │                  ├─ store() ──────→│                  │
 │                    │                     │                  │ (file1)         ├─ Save file ──→  │
 │                    │                     │                  │                 │ {uuid}/{uuid}    │
 │                    │                     │                  │                 │ ← Path returned  │
 │                    │                     │                  │ ← storedPath    │                  │
 │                    │                     │                  │                 │                  │
 │                    │                     │                  ├─ Create ────────────────────────→ │
 │                    │                     │                  │ ShareFile ent.                 INSERT
 │                    │                     │                  │ (repeat for all files)         │
 │                    │                     │                  │                 │                  │
 │                    │                     │                  ├─ calculateExp ──────────────────→ │
 │                    │                     │                  │ iry()                          UPDATE
 │                    │                     │                  │ (now + 1 day)   │                  │
 │                    │                     │                  │                 │                  │
 │                    │                     │                  ├─ Save batch ───────────────────→ │
 │                    │                     │                  │ (with all files) COMMIT         │
 │                    │                     │                  │ ← batch object ◄────────────────┤
 │                    │                     │                  │                 │                  │
 │                    │                     │ Generate QR ────→│ (in controller)  │                  │
 │                    │ ← JSON Response ◄───│ Return JSON      │                 │                  │
 │                    │ {shareUrl, qr,      │                  │                 │                  │
 │                    │  uuid, expiry}      │                  │                 │                  │
 │                    │                     │                  │                 │                  │
 │ ← Show results ◄───│                     │                  │                 │                  │
 │ (share link,      │                     │                  │                 │                  │
 │  QR code,        │                     │                  │                 │                  │
 │  copy button)     │                     │                  │                 │                  │
 │                    │                     │                  │                 │                  │
 ├─ Copy link ───────→│                     │                  │                 │                  │
 │ (to clipboard)     │                     │                  │                 │                  │
```

---

## 3. Download Flow Sequence Diagram

```
Recipient            Browser              Controller           Service            Storage          Database
    │                   │                     │                  │                 │                  │
    ├─ Receives ──→ │ Navigate to          │                  │                 │                  │
    │ share link     │ /share/{uuid}        │                  │                 │                  │
    │                   │                     │                  │                 │                  │
    │                   ├──────────────────→  │                  │                 │                  │
    │                   │ GET /share/{uuid}   │                  │                 │                  │
    │                   │                     │                  │                 │                  │
    │                   │                     ├─ Get batch ─────→│                 │                  │
    │                   │                     │ by uuid          ├─ Query ────────→│                  │
    │                   │                     │                  │ findById()    SELECT                │
    │                   │                     │                  │                 │ ← batch object  │
    │                   │                     │                  │ ← batch       ◄─┤                  │
    │                   │                     │                  │                 │                  │
    │                   │                     │ ← Check expiry ◄──┤                 │                  │
    │                   │                     │ isExpired()?      │                 │                  │
    │                   │                     │                  ├─ now > expiry?  │                  │
    │                   │                     │                  │ NO (active)     │                  │
    │                   │                     │                  │                 │                  │
    │                   │ ← HTML page  ◄────────────────────────│                 │                  │
    │                   │ (render upload.html  │ (status=ACTIVE) │                 │                  │
    │                   │  with files list)    │ + batch/files   │                 │                  │
    │                   │                     │                  │                 │                  │
    │ ← See files ◄────│ (show file list)     │                  │                 │                  │
    │ - file1.pdf      │                     │                  │                 │                  │
    │ - file2.xlsx     │                     │                  │                 │                  │
    │ - file3.jpg      │                     │                  │                 │                  │
    │                   │                     │                  │                 │                  │
    ├─ Click ────────→│ Click download       │                  │                 │                  │
    │ download         │ for file1            │                  │                 │                  │
    │ file1            │                     │                  │                 │                  │
    │                   │ GET /api/download/5 │                  │                 │                  │
    │                   ├──────────────────→  │                  │                 │                  │
    │                   │                     ├─ Get file ──────→│                 │                  │
    │                   │                     │ by ID:5          ├─ Query ────────→│                  │
    │                   │                     │                  │ findById(5)   SELECT                │
    │                   │                     │                  │                 │ ← ShareFile obj │
    │                   │                     │                  │ ← shareFile   ◄─┤                  │
    │                   │                     │                  │                 │                  │
    │                   │                     │ Get batch ─────→ │ Get batch       │                  │
    │                   │                     │                  │ from entity     │                  │
    │                   │                     │                  │ ← batch object  │                  │
    │                   │                     │                  │                 │                  │
    │                   │                     │ Check expiry ◄───┤                 │                  │
    │                   │                     │ isExpired()?      │                 │                  │
    │                   │                     │                  ├─ now > expiry?  │                  │
    │                   │                     │                  │ NO (valid)      │                  │
    │                   │                     │                  │                 │                  │
    │                   │                     │ Load resource ─→ │                 │                  │
    │                   │                     │ (storedPath)     ├─ Read from ────→│                  │
    │                   │                     │                  │ disk          (file stream)        │
    │                   │                     │                  │                 │ ← file bytes ◄──┤
    │                   │                     │                  │ ← Resource    ◄─┤                  │
    │                   │                     │                  │                 │                  │
    │                   │ ← File binary ◄─────│ Set headers:     │                 │                  │
    │                   │ + headers:           │ - Content-Type   │                 │                  │
    │                   │ - Content-Disp:      │ - Content-Length │                 │                  │
    │                   │   "attach;          │ - Content-Disp   │                 │                  │
    │                   │    filename=..."     │                 │                 │                  │
    │                   │                     │                  │                 │                  │
    │ ← Save file ◄────│ Download starts      │                  │                 │                  │
    │ to downloads      │ "file1.pdf"         │                  │                 │                  │
    │ folder            │                     │                  │                 │                  │
```

---

## 4. Database Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SHARE_BATCH                                  │
├─────────────────────────────────────────────────────────────────────┤
│ PK  uuid              VARCHAR(36)        ← Unique share identifier  │
│     upload_timestamp  TIMESTAMP          ← When files were uploaded│
│     expiry_timestamp  TIMESTAMP (NULL)   ← When link expires       │
└─────────────────────────────────────────────────────────────────────┘
                           ▲
                           │ 1
                           │ (One Batch)
                           │
                           │
                           │ (Many Files)
                           │ N
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        SHARE_FILE                                   │
├─────────────────────────────────────────────────────────────────────┤
│ PK  id                    BIGINT AUTO_INC  ← File record ID         │
│     original_filename     VARCHAR          ← User's original name  │
│     content_type          VARCHAR          ← MIME type (image/png) │
│     size                  BIGINT           ← File size in bytes    │
│     stored_path           VARCHAR          ← Disk location         │
│ FK  share_batch_uuid      VARCHAR(36)      ← Link to batch (PK)   │
└─────────────────────────────────────────────────────────────────────┘

Example Data:
┌──────────────────────────────────────────────────────────────────────┐
│ SHARE_BATCH Table                                                    │
├──────────────┬─────────────────────┬───────────────────────────────┤
│ uuid         │ upload_timestamp    │ expiry_timestamp              │
├──────────────┼─────────────────────┼───────────────────────────────┤
│ 550e8400...  │ 2026-08-30 12:00:00 │ 2026-08-31 12:00:00 (24h)    │
│ 6fa9c1b8...  │ 2026-08-30 13:00:00 │ 2026-09-06 13:00:00 (7d)     │
└──────────────┴─────────────────────┴───────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────┐
│ SHARE_FILE Table                                                          │
├────┬──────────────────┬────────────────────┬────────┬──────────────┬──────┤
│ id │ original_filename│ content_type       │ size   │ stored_path  │ uuid │
├────┼──────────────────┼────────────────────┼────────┼──────────────┼──────┤
│ 1  │ document.pdf     │ application/pdf    │ 2621440│ 550e8400.../│ 550e │
│    │                  │                    │        │ 38f7bc02    │ 8400 │
├────┼──────────────────┼────────────────────┼────────┼──────────────┼──────┤
│ 2  │ image.jpg        │ image/jpeg         │ 3932160│ 550e8400.../│ 550e │
│    │                  │                    │        │ 72a1d3c8    │ 8400 │
├────┼──────────────────┼────────────────────┼────────┼──────────────┼──────┤
│ 3  │ report.xlsx      │ application/vnd... │ 1048576│ 550e8400.../│ 550e │
│    │                  │ .ms-excel          │        │ a5e2f1c9    │ 8400 │
├────┼──────────────────┼────────────────────┼────────┼──────────────┼──────┤
│ 4  │ presentation.ppt │ application/vnd... │ 5242880│ 6fa9c1b8.../│ 6fa9 │
│    │                  │ .ms-powerpoint     │        │ e7f9c3d1    │ c1b8 │
└────┴──────────────────┴────────────────────┴────────┴──────────────┴──────┘
```

---

## 5. File Storage Structure

```
Disk: C:\Users\jasjo\OneDrive\Desktop\FILE\
│
└─ file-uploads/
   │
   ├─ 550e8400-e29b-41d4-a716-446655440000/    ← batchUuid1
   │  │
   │  ├─ 38f7bc02-5a0d-42d9-81c3-8c7e2b9d3e1a  ← fileUuid (no ext)
   │  │  (Binary: PDF content of document.pdf)
   │  │
   │  ├─ 72a1d3c8-9e6f-4b2a-9c5f-1b8d4e6f7a9c  ← fileUuid (no ext)
   │  │  (Binary: JPEG content of image.jpg)
   │  │
   │  └─ a5e2f1c9-3b4d-7a9e-2c1f-5d8e7b4a9f2c  ← fileUuid (no ext)
   │     (Binary: XLSX content of report.xlsx)
   │
   ├─ 6fa9c1b8-2d1f-4c3a-8e9f-5b7d2e4a3c6f/    ← batchUuid2
   │  │
   │  └─ e7f9c3d1-4b5a-9f2e-1c7d-3a8b6e9f2c1d  ← fileUuid (no ext)
   │     (Binary: PPTX content of presentation.ppt)
   │
   └─ (more batches...)


Database Reference:
┌─────────────────────────────────────────────────────────┐
│ When user downloads file with ID=2:                     │
│ 1. Query: SELECT * FROM SHARE_FILE WHERE id=2          │
│ 2. Get: stored_path = "550e8400-e29b-41d4-a716-4466..." │
│         original_filename = "image.jpg"                 │
│         content_type = "image/jpeg"                     │
│ 3. Load: /file-uploads/550e8400-e29b-41d4-a716-4466... │
│                        /72a1d3c8-9e6f-4b2a-9c5f-...     │
│ 4. Return as: attachment; filename="image.jpg"          │
│              Content-Type: image/jpeg                   │
└─────────────────────────────────────────────────────────┘
```

---

## 6. Authentication & Security Layers

```
┌────────────────────────────────────────────────────────────────┐
│ INPUT VALIDATION LAYER                                         │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. File Upload:                                              │
│     ├─ Check: files != null && files.length > 0             │
│     ├─ Check: at least one file is not empty()              │
│     ├─ Check: total size <= 50MB (handled by Spring)        │
│     └─ Check: MIME types are known (stored as-is)           │
│                                                                │
│  2. URL Parameters:                                           │
│     ├─ Check: uuid is valid format (36 chars)               │
│     ├─ Check: fileId is valid Long                          │
│     └─ Check: expiry option is in allowed list              │
│                                                                │
└────────────────────────────────────────────────────────────────┘
                             ▼
┌────────────────────────────────────────────────────────────────┐
│ ACCESS CONTROL LAYER (UUID-Based)                             │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. Share Link Security:                                      │
│     ├─ Uses random UUID (hard to guess)                      │
│     ├─ No sequential IDs (prevents enumeration)              │
│     ├─ No user authentication (not required for MVP)         │
│     └─ Anyone with UUID can access files                    │
│                                                                │
│  2. File ID Security:                                        │
│     ├─ FileId is auto-increment BIGINT (internal)           │
│     ├─ Can only download file if in valid share batch       │
│     ├─ Expiry checked before download                       │
│     └─ Path validation prevents directory traversal         │
│                                                                │
└────────────────────────────────────────────────────────────────┘
                             ▼
┌────────────────────────────────────────────────────────────────┐
│ PATH NORMALIZATION & VALIDATION LAYER                         │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. Store Operation:                                          │
│     ├─ Normalize: /file-uploads/uuid/file-uuid              │
│     ├─ Validate: targetLocation.getParent() == batchDir    │
│     ├─ Prevent: ../ directory traversal attacks              │
│     └─ Prevent: absolute paths outside storage root          │
│                                                                │
│  2. Load Operation:                                           │
│     ├─ Normalize: rootLocation.resolve(storedPath)          │
│     ├─ Validate: file.startsWith(rootLocation)              │
│     ├─ Prevent: symlink attacks                              │
│     └─ Prevent: reading arbitrary system files               │
│                                                                │
└────────────────────────────────────────────────────────────────┘
                             ▼
┌────────────────────────────────────────────────────────────────┐
│ BUSINESS LOGIC VALIDATION LAYER                               │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. Expiry Check (on every download):                        │
│     ├─ If expiry_timestamp IS NULL → never expires          │
│     ├─ If NOW > expiry_timestamp → HTTP 410 GONE            │
│     └─ Otherwise → file is downloadable                     │
│                                                                │
│  2. Existence Check:                                          │
│     ├─ Query DB: ShareFile with given ID                    │
│     ├─ If not found → HTTP 404 NOT FOUND                    │
│     ├─ If found → check expiry of parent batch              │
│     └─ Check file exists on disk before serving             │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 7. Error Handling Flow

```
User Request
    │
    ├─→ FILE VALIDATION
    │   ├─ Empty files? → 400 Bad Request
    │   ├─ No files selected? → 400 Bad Request
    │   └─ Size > 50MB? → 400 Bad Request (MaxUploadSizeExceededException)
    │
    ├─→ DATABASE QUERY
    │   ├─ UUID not found? → Display "Link not found" on share page
    │   ├─ FileId not found? → 404 Not Found
    │   └─ DB error? → 500 Internal Server Error
    │
    ├─→ EXPIRY CHECK
    │   ├─ Link expired? → 410 Gone (download) or "Expired" (share page)
    │   └─ Not expired? → Continue
    │
    ├─→ FILE SYSTEM
    │   ├─ File not on disk? → 500 Internal Server Error
    │   ├─ Path outside storage? → 500 Security Exception
    │   ├─ Not readable? → 500 Internal Server Error
    │   └─ File readable? → Return with headers
    │
    └─→ RESPONSE SENT TO USER

Exception Handling:
    MaxUploadSizeExceededException
        ├─ Caught by: @ExceptionHandler
        ├─ Returns: 400 Bad Request
        └─ Message: "File upload failed: Total size exceeds 50MB"

    IllegalArgumentException
        ├─ Caught by: try-catch in controller
        ├─ Returns: 400 Bad Request
        └─ Message: e.getMessage() (from service)

    SecurityException
        ├─ Caught by: try-catch in controller
        ├─ Returns: 500 Internal Server Error
        └─ Message: "Error retrieving physical file"

    Other Exceptions
        ├─ Caught by: try-catch
        ├─ Returns: 500 Internal Server Error
        └─ Message: "Failed to upload/download files"
```

---

## 8. Concurrency & Transaction Model

```
User 1: POST /api/upload              User 2: POST /api/upload
        (files: A, B, C)                      (files: X, Y)
              │                                      │
              ▼                                      ▼
    @Transactional BEGIN                 @Transactional BEGIN
         │                                       │
         ├─ Generate UUID1                       ├─ Generate UUID2
         │ "550e8400..."                         │ "6fa9c1b8..."
         │                                       │
         ├─ Store file A                         ├─ Store file X
         │ ├─ mkdir 550e8400/                    │ ├─ mkdir 6fa9c1b8/
         │ └─ save 550e8400/38f7bc02            │ └─ save 6fa9c1b8/e7f9c3d1
         │                                       │
         ├─ Create ShareFile (A)                ├─ Create ShareFile (X)
         │ INSERT into SHARE_FILE                │ INSERT into SHARE_FILE
         │                                       │
         ├─ Store file B                         ├─ Store file Y
         │ └─ save 550e8400/72a1d3c8            │ └─ save 6fa9c1b8/a1b2c3d4
         │                                       │
         ├─ Create ShareFile (B)                ├─ Create ShareFile (Y)
         │ INSERT into SHARE_FILE                │ INSERT into SHARE_FILE
         │                                       │
         ├─ Store file C                         ├─ COMMIT (Success)
         │ └─ save 550e8400/a5e2f1c9            │
         │                                       │
         ├─ Create ShareFile (C)                Database Updated:
         │ INSERT into SHARE_FILE                - SHARE_BATCH: 6fa9c1b8...
         │                                       - SHARE_FILE: X, Y
         ├─ Create & Save ShareBatch
         │ INSERT into SHARE_BATCH
         │
         ├─ COMMIT (Success)
         │
    Database Updated:
    - SHARE_BATCH: 550e8400...
    - SHARE_FILE: A, B, C

Atomicity: If any step fails before COMMIT, entire transaction rolls back
```

---

## 9. Frontend Component Tree

```
┌────────────────────────────────────────────────────────┐
│ index.html (layout)                                    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  <header>                                              │
│  ├─ .brand-name ("FileShareX")                        │
│  └─ .tagline ("Secure, temporary file sharing...")    │
│                                                        │
│  <main>                                                │
│  ├─ .upload-zone                                       │
│  │  ├─ .upload-icon (⚡)                               │
│  │  ├─ <p> "Drag & drop files..."                      │
│  │  └─ <input type="file" multiple>                   │
│  │                                                     │
│  ├─ .selected-files-container (hidden initially)      │
│  │  └─ .file-item (for each file)                     │
│  │     ├─ .file-name                                  │
│  │     ├─ .file-meta (size)                           │
│  │     └─ .remove-file-btn (×)                        │
│  │                                                     │
│  ├─ .upload-options                                    │
│  │  └─ <select id="expiry-select">                    │
│  │     ├─ 1 Hour                                       │
│  │     ├─ 24 Hours (default)                          │
│  │     ├─ 7 Days                                       │
│  │     └─ Never                                        │
│  │                                                     │
│  ├─ .action-btn#upload-btn                            │
│  │  ("Upload & Share")                                │
│  │                                                     │
│  ├─ .progress-container (hidden initially)            │
│  │  ├─ .progress-bar-wrapper                          │
│  │  │  └─ .progress-bar-fill (animated)               │
│  │  └─ .progress-percent (0% → 100%)                  │
│  │                                                     │
│  ├─ .alert#alert-box (hidden initially)               │
│  │                                                     │
│  └─ .result-section (hidden initially)                │
│     ├─ .result-title                                  │
│     ├─ .share-link-wrapper                            │
│     │  ├─ <input class="share-link-input"> (readonly) │
│     │  └─ #copy-btn ("Copy Link")                    │
│     ├─ .qr-code-wrapper                               │
│     │  └─ <img id="qr-code-img">                      │
│     └─ #expiry-note ("Expires on: ...")              │
│                                                        │
│  <footer>                                              │
│  └─ © 2026 FileShareX...                              │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 10. Request/Response Lifecycle

```
TIME    CLIENT               NETWORK              SERVER
────────────────────────────────────────────────────────────────────
  0ms   User action
        (drag-drop/click)
            │
  10ms      ├─ upload.js:     HTTP POST
            │ handleFilesSelection()
            │ uploadFiles()     ───────────────────→ [Receiving]
            │                     (5MB file)
            │
  100ms     ├─ Show progress  ←─────────────────→ [Streaming in]
            │ bar: 0%             (upload in progress)
            │
  1000ms    ├─ Show progress  ←─────────────────→ [Streaming in]
            │ bar: 50%
            │
  2000ms    ├─ Show progress  ←─────────────────→ [Streaming complete]
            │ bar: 100%
            │                     ← [Processing]
            │                       - Validate files
            │                       - Store on disk
            │                       - Create entities
            │                       - Save to DB
            │                       - Generate QR
            │                     [Ready to respond]
  2500ms    ├─ XHR onload:    ←────────────────── HTTP 200 OK
            │ JSON response       {success, uuid, shareUrl, qrCode, expiry}
            │
  2600ms    ├─ Display:
            │ - Share link input
            │ - QR code image
            │ - Copy button
            │ - Expiry info
            │
  3000ms    ├─ User ready
            │ to share
```

---

## 11. Component Interaction Matrix

```
                    Controller    Service    Repository    Storage    QrCode
Upload          ┌─────────────────────────────────────────────────────────┐
                 │  Upload    │ ← Create  │  ← Save     │ ← Store  │ ← Gen
                 │  Request   │  Batch    │  Batch      │  Files   │ QR
                 └─────────────────────────────────────────────────────────┘

View Share       ┌─────────────────────────┐
Page             │  Get Share │ ← Query  │  Get Batch
                 │  Request   │  By UUID │  Check Expiry
                 └─────────────────────────┘

Download         ┌──────────────────────────────────────────┐
                 │  Download  │ ← Query  │  ← Check  │ ← Load
                 │  Request   │  By ID   │  Expiry   │  File
                 └──────────────────────────────────────────┘
```

---

## 12. Security Threat Model

```
THREAT                      DEFENSE MECHANISM
─────────────────────────────────────────────────────────────
1. Directory Traversal       - Path.normalize()
   (../ attacks)            - Verify path within rootLocation
                            - Check targetLocation.getParent()

2. File Collision           - Random UUID for each file
   (overwrite files)        - No sequential or user-provided names

3. Unauthorized Access      - UUID-based links (hard to guess)
   (guess share URL)        - No authentication (by design for MVP)
                            - No public file list

4. Expired Link Access      - Check LocalDateTime.now() > expiry
   (after expiration)       - Return HTTP 410 GONE

5. Oversized Upload         - MultipartResolver max limits (50MB)
   (DoS attack)             - MaxUploadSizeExceededException handler

6. Sensitive File Types     - No file type restrictions
   (malware/script)         - Users responsible for validation
                            - Downloaded as attachments

7. Data Loss                - H2 in-memory DB (data lost on restart)
   (server crash)           - File system persistent (survives restart)
                            - Not suitable for production

8. Concurrent Modification  - @Transactional isolation
   (race conditions)        - Database ACID properties
                            - Lock management by JPA

9. Memory Exhaustion        - File stream chunking (not loaded to memory)
   (large file uploads)     - Only 50MB limit enforced

10. Error Information       - Generic error messages
    Leakage                 - No stack traces to client
```

---

This architecture ensures:
- **Security:** Path validation, expiry checks, UUID-based access
- **Reliability:** Transactions, proper error handling, validation
- **Performance:** Efficient file streaming, indexed database queries
- **Scalability:** Stateless controllers, cacheable services
- **Maintainability:** Clear separation of concerns, clean code structure
