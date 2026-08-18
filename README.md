# 🚀 InnovateX 2026 - Event Team Registration System

A complete, production-ready, and privacy-compliant **Event Team Registration Web Application** built with **Node.js, Express, Excel Data Store (`xlsx`), and Nodemailer**.

---

## 🌟 Key Features

* **Multi-Step Registration Workflow (5 Steps):**
  * **Step 1: Event Details** — Displays event name, description, date, time, venue, key guidelines, and team size parameters.
  * **Step 2: Team Leader Details** — Collects and validates Team Leader Name, 10-digit Contact Number, Email ID, and UPI ID.
  * **Step 3: Team Details** — Collects Team Name and interactive selection between **2 Members** or **3 Members**.
  * **Step 4: Team Member Details** — Dynamic interface that displays Member 2 details and automatically toggles Member 3 input fields with full client-side validation when 3 Members is selected.
  * **Step 5: Review & Rules Acceptance** — Complete summary preview with mandatory event regulations acceptance checkbox before final submission.
* **🛡️ Strict Data Privacy Enforcement:**
  * Member 2 and Member 3 personal information is validated for venue check-in requirements but is **strictly excluded** from the persistent Excel data store.
* **📊 Excel Data Store (`event_registrations.xlsx`):**
  * Automatically initialized on startup with standard headers.
  * Writes only 7 permitted fields: `Registration ID`, `Team Leader Name`, `Contact Number`, `UPI ID`, `Team Name`, `Team Size`, `Registration Date`.
* **🔢 Guaranteed Unique Registration IDs:**
  * Formatted sequentially as `EVT-2026-0001`, `EVT-2026-0002`, `EVT-2026-0003`, etc.
* **📧 Automated Email Confirmations (Nodemailer):**
  * Sends HTML + plain text confirmation email to the Team Leader.
  * Gracefully logs to console in development mode if SMTP credentials are not yet configured.
* **✨ Modern Glassmorphism UI:**
  * Cyber Midnight theme, responsive stepper, instant real-time field validation, animated loading indicators, and registration ticket generation with "Copy ID" and "Print Slip" capabilities.

---

## 📁 Project Structure

```text
event-registration/
│
├── backend/
│   ├── server.js                          # Express app entrypoint, security headers & routing
│   ├── routes/
│   │   └── registrationRoutes.js          # REST API endpoints (/api/register, /api/event, /api/registrations)
│   ├── services/
│   │   ├── excelService.js                # Excel store manager with strict whitelist & ID generator
│   │   ├── emailService.js                # Nodemailer email dispatcher with HTML templates
│   │   └── registrationService.js         # Core validation, sanitization & registration pipeline
│   └── data/
│       └── event_registrations.xlsx       # Excel workbook data store
│
├── frontend/
│   ├── index.html                         # Semantic multi-step registration UI
│   ├── style.css                          # Modern glassmorphism design system & responsive layout
│   └── script.js                          # Multi-step state, dynamic toggling & API client
│
├── tests/
│   └── test_suite.js                      # Comprehensive automated test suite (10 test scenarios)
│
├── .env                                   # Active environment configuration
├── .env.example                           # Template environment configuration
├── .gitignore                             # Git ignore rules (node_modules, .env, logs)
├── package.json                           # Dependencies and scripts
└── README.md                              # Documentation
```

---

## 📦 Dependencies Installed

* **express**: Fast, unopinionated web framework.
* **xlsx**: High-performance Excel reading and writing library.
* **nodemailer**: Secure email sending service.
* **validator**: String validation and sanitization.
* **helmet**: HTTP security headers middleware.
* **cors**: Cross-Origin Resource Sharing.
* **express-rate-limit**: Basic rate-limiting to protect registration endpoints.
* **dotenv**: Zero-dependency module that loads environment variables.

---

## 🚀 Quick Start Guide

### 1. Install Dependencies
```bash
npm install
```

### 2. Start the Application
```bash
npm start
```
* The server will start at: **`http://localhost:5000`**
* The web registration interface will be accessible directly at **`http://localhost:5000`** in your browser.

For development with hot-reloading:
```bash
npm run dev
```

---

## 📧 Email Configuration (`.env`)

Configure your email settings in the `.env` file:

```env
PORT=5000
NODE_ENV=development

# Email Configuration (Nodemailer)
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_gmail_app_password
EMAIL_FROM="InnovateX 2026 <no-reply@innovatex.org>"
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false

# Event Information
EVENT_NAME="InnovateX 2026: National Hackathon"
EVENT_DATE="October 15-16, 2026"
EVENT_TIME="09:00 AM - 05:00 PM IST"
EVENT_VENUE="Main Innovation Hall, Block C, Tech Campus"
```

> **Note for Gmail users:** Generate an **App Password** from *Google Account Security → 2-Step Verification → App passwords* and paste it into `EMAIL_PASSWORD`.
> If `EMAIL_USER` and `EMAIL_PASSWORD` are left blank, the application runs in development mode and logs confirmation emails directly to the server terminal.

---

## 📊 Excel File Location & Format

* **File Location:** `backend/data/event_registrations.xlsx`
* **Sheet Name:** `Registrations`

### Columns:
| Registration ID | Team Leader Name | Contact Number | UPI ID | Team Name | Team Size | Registration Date |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| EVT-2026-0001 | Arun Kumar | 9876543210 | arun@okhdfcbank | Code Warriors | 2 | 2026-08-14 |
| EVT-2026-0002 | Divya Patel | 9811223344 | divya@paytm | Cyber Knights | 3 | 2026-08-14 |

### 🔒 Privacy Verification
**Member 2 and Member 3 personal details (Name, Email, Contact Number) are NEVER written to the Excel file.** The `excelService.appendRegistration()` method strictly constructs rows using only the 7 approved columns.

---

## 🧪 Running Automated Tests

Run the complete test suite covering all 10 required scenarios:

```bash
npm test
```

### Test Coverage:
1. **Scenario 1:** Register a 2-member team.
2. **Scenario 2:** Register a 3-member team.
3. **Scenario 3:** Rejection of invalid team sizes (e.g. 1 or 4).
4. **Scenario 4:** Rejection when event rules are not accepted.
5. **Scenario 5:** Validation failure on empty Team Leader Name.
6. **Scenario 6:** Validation failure on invalid mobile contact number.
7. **Scenario 7:** Validation failure on invalid UPI ID format.
8. **Scenario 8:** Validation of sequential unique Registration IDs (`EVT-2026-0001`, `EVT-2026-0002`, ...).
9. **Scenario 9:** Validation of Excel headers and data persistence.
10. **Scenario 10:** Privacy check ensuring Member 2 and Member 3 personal data is completely absent from Excel.

---

## 🌐 API Reference

### `POST /api/register`
Registers a new team.

**Sample Request Body (3 Members):**
```json
{
  "teamLeaderName": "Arun Kumar",
  "contactNumber": "9876543210",
  "email": "arun.kumar@gmail.com",
  "upiId": "arun@okhdfcbank",
  "teamName": "Code Warriors",
  "teamSize": 3,
  "member2": {
    "name": "Priya Sharma",
    "contactNumber": "9123456780",
    "email": "priya.sharma@gmail.com"
  },
  "member3": {
    "name": "Rahul Verma",
    "contactNumber": "9876501234",
    "email": "rahul.verma@gmail.com"
  },
  "rulesAccepted": true
}
```

**Sample Success Response (201 Created):**
```json
{
  "success": true,
  "registrationId": "EVT-2026-0001",
  "message": "Registration successful",
  "data": {
    "registrationId": "EVT-2026-0001",
    "eventName": "InnovateX 2026: National Hackathon",
    "teamName": "Code Warriors",
    "teamSize": 3,
    "teamLeaderName": "Arun Kumar",
    "contactNumber": "9876543210",
    "registrationDate": "2026-08-14"
  }
}
```
#   R E G I S T R A T I O N  
 