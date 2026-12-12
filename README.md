# FileShareX MVP

FileShareX is a secure temporary file-sharing platform. This repository contains the initial MVP version built with Java, Spring Boot, Maven, H2 database, and Thymeleaf. It allows users to upload multiple files, specify an expiration duration, generate a shareable download link, and scan a Base64-encoded QR code representing the link.

## Tech Stack
- **Backend:** Java 17, Spring Boot 3.3.3, Spring Data JPA
- **Database:** H2 Database (in-memory)
- **QR Code:** ZXing Library
- **Frontend:** HTML, Vanilla CSS (Premium Dark Mode / Glassmorphism), Vanilla JavaScript, Thymeleaf

## Features Implemented
1. **Drag-and-Drop / File-Picker Upload Form:** Support for multiple file selections (images, PDFs, documents, videos, etc.) up to a total of 50MB.
2. **Custom Expiry Options:** Select validity durations: 1 hour, 24 hours, 7 days, or Never. Expiry is validated dynamically before any download.
3. **Storage:** Saves files in a local folder (`file-uploads/{batchUuid}/{fileUuid}`) using random UUID names to prevent filename collisions and directory traversal attacks. Serves downloads using original file headers.
4. **Interactive Share Results:** Upon successful upload, a unique URL (`/share/{uuid}`) is generated. It includes a Base64-embedded QR code for quick scanning and a "Copy Link" utility.
5. **Dynamic Access Page:** The access URL lists all files in the batch with their sizes (properly formatted as MB/KB/Bytes) and individual download triggers. It handles "Link expired" and "Link not found" states.
6. **Graceful Exception Management:** Custom errors handle empty uploads and requests exceeding the 50MB size limit.

---

## Folder Structure
```text
c:\Users\jasjo\OneDrive\Desktop\FILE
├── pom.xml                                   # Maven Dependencies
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── filesharex
    │   │           ├── FileShareXApplication.java  # Main Class
    │   │           ├── controller
    │   │           │   ├── FileShareApiController.java  # REST API (upload/download/handlers)
    │   │           │   └── WebController.java          # MVC Pages (/ and /share/{uuid})
    │   │           ├── model
    │   │           │   ├── ShareBatch.java             # Database Entity for Upload Batch
    │   │           │   └── ShareFile.java              # Database Entity for File Metadata
    │   │           ├── repository
    │   │           │   ├── ShareBatchRepository.java
    │   │           │   └── ShareFileRepository.java
    │   │           └── service
    │   │               ├── QrCodeService.java          # ZXing QR Generator
    │   │               ├── ShareService.java           # Expiry & Data Orchestration
    │   │               └── StorageService.java         # Disk File Reader/Writer
    │   └── resources
    │       ├── application.yml                 # Configurations (H2, upload sizes)
    │       ├── static
    │       │   ├── css
    │       │   │   └── style.css                   # Premium Dark Mode Theme Style
    │       │   └── js
    │       │       └── upload.js                   # AJAX drag-drop upload & QR renderer
    │       └── templates
    │           ├── share.html                  # Download / Expiry view
    │           └── upload.html                 # Drag-and-drop home view
    └── test
        └── java
            └── com
                └── filesharex
                    └── FileShareXApplicationTests.java  # Unit & Integration Tests
```

---

## How to Run Locally

### Prerequisites
- **Java SE Development Kit (JDK) 17** or higher
- **Apache Maven 3.6+** or higher

### Steps to Run
1. Open your terminal/command prompt and navigate to the project directory:
   ```bash
   cd "c:\Users\jasjo\OneDrive\Desktop\FILE"
   ```
2. Build and package the project to verify all configurations:
   ```bash
   mvn clean package
   ```
3. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```
4. Access the web application:
   - **Upload Page:** Open `http://localhost:8080/` in your browser.
   - **H2 Database Console:** Open `http://localhost:8080/h2-console`
     - **JDBC URL:** `jdbc:h2:mem:filesharexdb`
     - **Username:** `sa`
     - **Password:** `password`
     - *Click 'Connect' to view the tables (`SHARE_BATCH` and `SHARE_FILE`).*
