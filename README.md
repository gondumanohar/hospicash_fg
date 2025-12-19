# HospiCash FG Automation Pipeline - Complete Beginner's Guide

Welcome to the HospiCash FG Automation Pipeline! This document will help you understand the entire codebase from scratch, even if you have zero knowledge about the project.

## 📋 Table of Contents
1. [What is This Project?](#what-is-this-project)
2. [High-Level Architecture](#high-level-architecture)
3. [Technology Stack](#technology-stack)
4. [Project Structure](#project-structure)
5. [Data Flow & Pipeline](#data-flow--pipeline)
6. [Key Components Explained](#key-components-explained)
7. [Database Schema](#database-schema)
8. [External Services Integration](#external-services-integration)
9. [Entry and Exit Points](#entry-and-exit-points)
10. [How to Get Started](#how-to-get-started)

---

## 🎯 What is This Project?

**HospiCash FG Automation** is an intelligent automation bot that processes insurance claim documents. Think of it as a digital assistant that:

1. **Receives** insurance claim requests with document references
2. **Downloads** claim documents from a Document Management System (DMS)
3. **Processes** documents through AI services (OCR, Classification, Extraction)
4. **Extracts** important information (bank details, claim data, health card info)
5. **Submits** the processed claim to the FG insurance portal automatically

This eliminates manual data entry and speeds up claim processing significantly!

---

## 🏗️ High-Level Architecture

```
┌─────────────────┐
│  External API   │ ──► Triggers the pipeline with claim_number
│   (Trigger)     │
└─────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│              FastAPI Application (app.py)                │
│  Entry Point: POST /process_mail                        │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           1. Database Record Creation                    │
│  - Creates PROCESSING record                             │
│  - Creates STATUS_TRACKER record                         │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           2. Document Download (DMS API)                 │
│  - Fetches documents from FG DMS system                  │
│  - Saves to local_storage/{ref_id}/                      │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           3. File Processing                             │
│  - Merges PDFs and images into single PDF                │
│  - Output: merged_files.pdf                              │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           4. ICR (Optical Character Recognition)         │
│  - Extracts text from all pages                          │
│  - Output: icr_json.json                                 │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           5. Document Classification                     │
│  - Identifies document types (bank, claim form, etc.)    │
│  - Output: classification_json.json                      │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           6. Data Extraction                             │
│  - Bank Details Extraction                               │
│  - Claim Form Extraction (commented out)                 │
│  - Hospital Details Extraction (commented out)           │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           7. Database Storage                            │
│  - Saves extracted data to BANK_DATA table               │
│  - Updates STATUS_TRACKER with progress                  │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│           8. Browser Automation (Playwright)             │
│  - Logs into FG Portal (omniapp)                         │
│  - Fills claim registration form                         │
│  - Submits the claim                                     │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────┐
│  Exit: Success  │
│  or Error       │
└─────────────────┘
```

---

## 💻 Technology Stack

| Technology | Purpose | Why Used |
|------------|---------|----------|
| **Python 3.x** | Programming Language | Async support, rich ecosystem |
| **FastAPI** | Web Framework | High performance, async, auto docs |
| **Uvicorn** | ASGI Server | Runs the FastAPI application |
| **SQLAlchemy** | ORM (Database) | Async database operations |
| **MySQL** | Database | Stores processing records |
| **Playwright** | Browser Automation | Automates FG portal interactions |
| **PyMuPDF** | PDF Processing | Merges and extracts PDF pages |
| **Pillow** | Image Processing | Converts images to PDF |
| **Pydantic** | Data Validation | Type-safe data models |
| **AWS S3** | Cloud Storage | Stores documents (optional) |
| **Docker** | Containerization | Deployment |

---

## 📁 Project Structure

```
hospicash_fg/
│
├── app.py                      # Main entry point (starts Uvicorn server)
├── requirements.txt            # Python dependencies
├── .env                        # Environment variables (credentials, URLs)
├── Dockerfile                  # Docker configuration
├── compose.yaml                # Docker Compose setup
│
├── src/                        # Core application code
│   ├── __init__.py            # FastAPI app initialization & lifecycle
│   ├── config.py              # Configuration management
│   ├── logger.py              # Logging setup
│   ├── middlewares.py         # Request logging middleware
│   ├── token_verification.py # JWT token verification
│   ├── routes/                # API route handlers
│   │   ├── processing.py      # Main processing endpoint
│   │   ├── health_check.py    # Health check endpoint
│   │   └── test_*.py          # Test endpoints
│   ├── schemas/               # Pydantic models for requests/responses
│   └── utils/                 # Utility functions
│
├── database/                   # Database layer
│   ├── database.py            # Database connection & session management
│   ├── models/                # SQLAlchemy ORM models
│   │   ├── processing_model.py      # PROCESSING table
│   │   ├── status_tracker.py        # STATUS_TRACKER table
│   │   ├── bank_details.py          # BANK_DATA table
│   │   └── classification_details.py
│   └── repo/                  # Repository pattern (data access)
│       ├── processing_repository.py
│       ├── status_tracker_repository.py
│       └── bank_details_repository.py
│
├── file_processing/            # Document processing logic
│   ├── process_req.py         # Main processing orchestrator
│   ├── pdf_image_processing.py # PDF/image manipulation
│   └── schema.py              # Processing data models
│
├── crawler/                    # Browser automation
│   ├── login/                 # FG portal login automation
│   │   ├── omniapp_login.py   # Login logic (Playwright)
│   │   ├── captcha_info.py    # CAPTCHA handling
│   │   └── schema.py          # Login data models
│   └── register_claim/        # Claim registration automation
│       ├── fg_portal.py       # Form filling logic
│       └── schema.py          # Claim data models
│
├── iassist_api/                # External API integrations
│   ├── central_auth/          # Authentication service
│   ├── classification_api/    # Document classification
│   ├── extraction/            # Data extraction services
│   │   ├── icr/               # OCR service
│   │   └── bank/              # Bank details extraction
│   ├── iassist_ai/            # AI-powered extraction
│   ├── outlook_api/           # Email integration
│   └── queue_code/            # Message queue (RabbitMQ)
│
├── fg_api/                     # FG-specific APIs
│   └── dms_api/               # Document Management System
│       └── get_document.py    # Downloads documents from DMS
│
├── bussiness_logic/            # Business rules
│   ├── unique_ids.py          # ID extraction/validation
│   └── tracknumber.py         # Tracking number generation
│
├── storage/                    # Cloud storage
│   └── aws/                   # AWS S3 integration
│
├── local_storage/              # Local file storage
│   └── {ref_id}/              # Per-request storage
│       └── files/             # Processed files
│
└── logs/                       # Application logs
```

---

## 🔄 Data Flow & Pipeline

### Input Flow

**1. Request Arrives**
```
POST /process_mail
{
  "ref_id": "REF123456",
  "claim_no": "CLM789",
  "win_number": "WIN001"
}
```

**2. Database Initialization**
- Creates `PROCESSING` record with `ref_id` as primary key
- Creates `STATUS_TRACKER` record linked to `PROCESSING`
- Initial status: `PENDING`, stage: `RECEIVED`

**3. Document Download**
```
Input: claim_number, win_number
↓
FG DMS API Call
↓
Output: List of PDF/image files saved to local_storage/{ref_id}/
```

**4. File Processing**
```
Input: Downloaded files (PDFs + images)
↓
Convert images → PDF (combined_image.pdf)
↓
Merge all PDFs → merged_files.pdf
↓
Output: Single merged PDF
```

**5. ICR (Text Extraction)**
```
Input: merged_files.pdf
↓
iAssist ICR API (OCR service)
↓
Output: icr_json.json
{
  "1": {"lines": ["text from page 1"]},
  "2": {"lines": ["text from page 2"]},
  ...
}
```

**6. Classification**
```
Input: icr_json.json
↓
iAssist Classification API
↓
Output: classification_json.json
{
  "bank_doc": [3, 4],        # Pages 3-4 are bank documents
  "claim_form": [1, 2],      # Pages 1-2 are claim forms
  "discharge_summary": [5]    # Page 5 is discharge summary
}
```

**7. Extraction**
```
Input: merged_files.pdf + classification results
↓
Extract bank document pages → bank_doc.pdf
↓
Bank Digitalization API
↓
Output: Bank details (account_no, ifsc, bank_name, holder_name)
↓
Save to BANK_DATA table
```

**8. Browser Automation**
```
Input: Extracted data + claim_number
↓
Playwright launches browser
↓
Login to FG Portal (omniapp_login.py)
↓
Navigate to claim registration
↓
Fill form with extracted data (fg_portal.py)
↓
Submit claim
↓
Output: Success/Failure
```

### Output Flow

**Success Path:**
```
STATUS_TRACKER updated → status: SUCCESS, stage: COMPLETED
↓
Response: {"status": "success", "message": "Processing the request"}
```

**Error Path:**
```
STATUS_TRACKER updated → status: FAILED, process_remark: ERROR_REASON
↓
Response: {"status": "error", "message": "Error details"}
```

---

## 🔑 Key Components Explained

### 1. **app.py** - The Starting Point

```python
# This is where everything begins!
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "src:app",              # Points to the FastAPI app in src/__init__.py
        host=Config.APP_HOST,   # Usually 0.0.0.0
        port=Config.APP_PORT,   # Usually 8000
        reload=False
    )
```

**What it does:** Starts the web server that listens for incoming requests.

---

### 2. **src/__init__.py** - Application Lifecycle

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # STARTUP: Runs once when app starts
    await create_tables()           # Create database tables
    await get_s3_client()           # Connect to cloud storage
    await BrowserLifecycleManager.startup()  # Initialize browser
    
    yield  # App runs here
    
    # SHUTDOWN: Runs when app stops
    await BrowserLifecycleManager.shutdown()  # Close browser
```

**What it does:** Manages what happens when the app starts and stops.

---

### 3. **src/routes/processing.py** - Main Endpoint

```python
@processing.post("/process_mail")
async def process_mail(request_body: ProcessMailRequest, ...):
    # 1. Check if ref_id already exists (prevent duplicates)
    # 2. Create database records
    # 3. Download documents from DMS
    # 4. Process files (merge PDFs)
    # 5. Extract data (ICR, classification, bank details)
    # 6. Automate browser to submit claim
    # 7. Return response
```

**What it does:** This is the **MAIN ENTRY POINT** of the automation pipeline.

---

### 4. **file_processing/process_req.py** - Processing Orchestrator

This is the **brain** of the pipeline. It coordinates all processing steps:

```python
async def process_request(ref_id, win_number, claim_number, ...):
    # Step 1: Get authentication token
    auth_response = get_token(...)
    
    # Step 2: Download documents from DMS
    dms_response = get_documents_from_dms(...)
    
    # Step 3: Merge files into single PDF
    merged_files = process_files(...)
    
    # Step 4: OCR (text extraction)
    icr_result = process_file(merged_files.data)
    
    # Step 5: Classify documents
    classification_result = await classification(icr_result)
    
    # Step 6: Extract bank details
    bank_details = await get_bank_details(classification_result)
    
    # Step 7: Save to database
    await bank_repo.add_bank_details(...)
    
    return extracted_data
```

---

### 5. **crawler/login/omniapp_login.py** - Browser Automation

```python
class BrowserLifecycleManager:
    # Manages browser instance lifecycle
    
    async def startup():
        # Launch browser when app starts
        browser = await playwright.chromium.launch()
    
    async def login():
        # Navigate to FG portal
        # Enter username/password
        # Handle CAPTCHA
        # Click login button
    
    async def shutdown():
        # Close browser when app stops
```

**What it does:** Automates logging into the FG insurance portal using Playwright.

---

### 6. **crawler/register_claim/fg_portal.py** - Form Automation

```python
async def star_processing(claim_data, ...):
    # 1. Ensure logged in
    # 2. Navigate to claim registration page
    # 3. Fill form fields with extracted data
    # 4. Upload documents if needed
    # 5. Submit form
    # 6. Handle success/error messages
```

**What it does:** Fills and submits the claim registration form automatically.

---

### 7. **database/models/** - Data Storage

**PROCESSING Table:**
```python
class Processing:
    ref_id: str (PK)           # Unique request identifier
    claim_number: str          # Insurance claim number
    received_time: datetime    # When request was received
    processed_time: datetime   # When processing completed
    status: enum               # SUCCESS, FAILED, PENDING
    stage: enum                # RECEIVED, PROCESSING, COMPLETED
```

**STATUS_TRACKER Table:**
```python
class StatusTracker:
    ref_id: str (PK, FK)           # Links to PROCESSING
    bank_api_ref_id: str           # Bank API request ID
    bank_api_status: int           # Bank API response status
    bank_api_received: bool        # Bank data received?
    icr_ref_id: str                # ICR API request ID
    icr_status: int                # ICR response status
    icr_received: bool             # ICR data received?
    health_card_ref_id: str        # Health card API request ID
    health_card_status: int        # Health card response status
    health_card_received: bool     # Health card data received?
    claim_form_ref_id: str         # Claim form API request ID
    claim_form_status: int         # Claim form response status
    claim_form_received: bool      # Claim form data received?
    file_location: str             # Where files are stored
```

**BANK_DATA Table:**
```python
class BankDetails:
    ref_id: str (PK, FK)       # Links to PROCESSING
    account_no: str            # Bank account number
    ifsc_code: str             # IFSC code
    bank_name: str             # Bank name
    holder_name: str           # Account holder name
```

---

## 📊 Database Schema

![Database Schema](file:///D:/comuputer%20language%20material/hospicash_fg/hospicash_fg/assets/DB_SCHEMA.svg)

**Relationships:**
- `PROCESSING` (1) ──has──► (1) `STATUS_TRACKER`
- `STATUS_TRACKER` (1) ──tracks──► (0..1) `BANK_DATA`
- `STATUS_TRACKER` (1) ──tracks──► (0..1) `CLAIM_DATA`
- `STATUS_TRACKER` (1) ──tracks──► (0..1) `ICR_DATA`

---

## 🌐 External Services Integration

### 1. **FG DMS API** (Document Management System)
- **Purpose:** Download claim documents
- **Input:** `claim_number`, `win_number`
- **Output:** List of document file paths
- **Location:** `fg_api/dms_api/get_document.py`

### 2. **iAssist Central Auth**
- **Purpose:** Authentication for iAssist services
- **Input:** `username`, `password`
- **Output:** JWT `access_token`
- **Location:** `iassist_api/central_auth/auth.py`

### 3. **iAssist ICR (OCR)**
- **Purpose:** Extract text from PDF pages
- **Input:** PDF file
- **Output:** JSON with text per page
- **Location:** `iassist_api/extraction/icr/icr_repo.py`

### 4. **iAssist Classification API**
- **Purpose:** Classify document types
- **Input:** ICR JSON data
- **Output:** Page numbers for each document type
- **Location:** `iassist_api/classification_api/classification.py`

### 5. **Bank Digitalization API**
- **Purpose:** Extract bank account details
- **Input:** Bank document PDF
- **Output:** Account number, IFSC, bank name, holder name
- **Location:** `iassist_api/extraction/bank/extraction.py`

### 6. **iAssist AI Extraction**
- **Purpose:** Extract hospital/claim information
- **Input:** Document pages
- **Output:** Structured claim data
- **Location:** `iassist_api/iassist_ai/extraction.py`

---

## 🚪 Entry and Exit Points

### **Entry Point**

**HTTP Endpoint:**
```
POST http://localhost:8000/fg_bot/process_mail
Content-Type: application/json

{
  "ref_id": "REF123456",
  "claim_no": "CLM789",
  "win_number": "WIN001"
}
```

**Code Location:** `src/routes/processing.py` → `process_mail()` function

---

### **Exit Points**

**1. Success Exit:**
```json
{
  "status": "success",
  "message": "Processing the request",
  "status_code": 202
}
```

**2. Error Exit (Duplicate):**
```json
{
  "status": "error",
  "message": "Duplicate Entry",
  "status_code": 409
}
```

**3. Error Exit (Internal):**
```json
{
  "status": "error",
  "message": "Internal server error: <error details>",
  "status_code": 500
}
```

---

## 🚀 How to Get Started

### Prerequisites
1. **Python 3.10+** installed
2. **MySQL database** running
3. **Environment variables** configured in `.env`

### Step 1: Install Dependencies
```bash
cd "D:\comuputer language material\hospicash_fg\hospicash_fg"
pip install -r requirements.txt
```

### Step 2: Configure Environment
Edit `.env` file with your credentials:
```env
# Database
DATABASE_URL=mysql+asyncmy://user:password@localhost/hospicash_db

# FG Portal
FG_PORTAL_USER=your_username
FG_PORTAL_PASSWORD=your_password

# iAssist Auth
CAUN=central_auth_username
CAP=central_auth_password

# APIs
ICR_URL=https://iassistlabs.com/iassist-icr/fast_icr
CLASSIFIER_URL=https://iassistlabs.com/iail_classifier/main_classifier
```

### Step 3: Run the Application
```bash
python app.py
```

The server will start at `http://localhost:8000`

### Step 4: Test the API
```bash
curl -X POST http://localhost:8000/fg_bot/process_mail \
  -H "Content-Type: application/json" \
  -d '{
    "ref_id": "TEST001",
    "claim_no": "CLM123",
    "win_number": "WIN456"
  }'
```

### Step 5: Check Logs
Logs are stored in `logs/` directory. Check for processing details:
```bash
tail -f logs/app.log
```

---

## 📝 Important Notes for New Developers

### 1. **Async/Await Pattern**
This project uses Python's async/await for concurrent operations:
```python
# ❌ Wrong
def process_data():
    result = api_call()

# ✅ Correct
async def process_data():
    result = await api_call()
```

### 2. **Repository Pattern**
Database operations use the repository pattern:
```python
# Don't write SQL directly
# Use repository methods instead:
bank_repo = BankDetailsRepository(db_session)
await bank_repo.add_bank_details(...)
```

### 3. **Logging Best Practices**
Always use the logger, not print():
```python
# ❌ Wrong
print(f"Processing {ref_id}")

# ✅ Correct
LOG.info(f"Ref Id {ref_id}: Starting processing")
```

### 4. **Error Handling**
Always wrap operations in try-except:
```python
try:
    result = await risky_operation()
except Exception as e:
    LOG.error(f"Error: {e}", exc_info=True)
    return ErrorResponse(message=str(e))
```

### 5. **Configuration**
Never hardcode values, use Config:
```python
# ❌ Wrong
url = "https://api.example.com"

# ✅ Correct
url = Config.API_URL
```

---

## 🎓 Learning Path

**Week 1: Understand the Flow**
1. Read this document thoroughly
2. Trace one request from entry to exit
3. Understand the database schema

**Week 2: Explore Components**
1. Study `src/routes/processing.py`
2. Understand `file_processing/process_req.py`
3. Learn about each external API

**Week 3: Hands-On**
1. Set up local environment
2. Run the application
3. Test with sample data
4. Add logging to understand flow

**Week 4: Make Changes**
1. Fix a small bug
2. Add a new field to extraction
3. Improve error handling

---

## 🆘 Common Issues & Solutions

**Issue 1: Database Connection Failed**
```
Solution: Check DATABASE_URL in .env file
Verify MySQL is running: mysql -u root -p
```

**Issue 2: Browser Automation Fails**
```
Solution: Install Playwright browsers:
playwright install chromium
```

**Issue 3: API Authentication Errors**
```
Solution: Verify CAUN and CAP credentials in .env
Check if auth service is accessible
```

**Issue 4: File Not Found Errors**
```
Solution: Ensure local_storage/ directory exists
Check file permissions
```

---

## 📞 Need Help?

- **Code Questions:** Check inline comments in the code
- **API Issues:** Review `iassist_api/` integration code
- **Database:** See `database/models/` for schema
- **Automation:** Check `crawler/` for browser logic

---

**Happy Coding! 🚀**

This automation pipeline is designed to save time and reduce errors in insurance claim processing. Take your time to understand each component, and don't hesitate to ask questions!
