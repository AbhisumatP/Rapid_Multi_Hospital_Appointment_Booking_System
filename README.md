# QuickCare — Hospital Appointment Booking System

> **Core USP:** Confirmed hospital appointments in under 10 minutes via atomic, database-enforced slot locking.

---

## 🏗️ Architecture Overview

```
       Browser (HTML5, Vanilla CSS3, ES6+ JS)
                       ↕  REST JSON
       C++ Backend (Crow HTTP Server + OpenSSL)
                       ↕  MySQL Protocol
           MySQL 8 Database (InnoDB Engine)
```

---

## 👥 Team Member Details
* **Student Name:** Abhisumat Parashar
* **Enrollment ID:** EN23CS301052
* **Class & Section:** 6A CSE
* **Project Role:** Lead Full-Stack Developer & Database Architect

---

## 🛠️ Technology Stack & Tools Used

### Frontend (User Interface)
* **Core:** HTML5 (semantic layouts for patients, doctors, and admins)
* **Styling:** Vanilla CSS3 (curated dark-mode HSL palettes, glassmorphism, responsive CSS grid/flexbox layouts, dynamic interactive hover states, and smooth micro-animations)
* **Logic:** Vanilla JavaScript (ES6+, dynamic asynchronous API calling via Fetch API)
* **State Management:** Isolated LocalStorage helper clients (`DoctorSession`, `AdminSession`, `Session`)

### Backend (Server Engine)
* **Core:** Modern C++ (C++17 standard)
* **Web Framework:** [Crow HTTP Framework](https://crowcpp.org) (ultra-high-performance microservice framework serving REST endpoints and static assets)
* **Security & Auth:** OpenSSL (SHA-256 password hashing, cryptographically secure hex tokens)
* **Database Driver:** `libmysqlclient` (Native MySQL C API client for optimized low-latency query pipelines)

### Database Layer
* **RDBMS:** MySQL 8.x Server
* **Engine:** InnoDB (configured with custom transaction scopes, row-level locks, and foreign keys)
* **Concurrency Engines:** Row-level locks via `SELECT FOR UPDATE` inside atomic stored procedures, database triggers, views, and index optimizations.

---

## 🌟 Key Features & Functionalities

### 1. ⏱️ 10-Minute Atomic Slot Locking (Core USP)
* **Concurrency Protection:** When a slot is selected, the database calls `sp_lock_slot`, which runs `SELECT FOR UPDATE` inside a transaction. This locks the specific slot row instantly, preventing other users from selecting it.
* **Countdown Timer:** The patient interface renders an active 10-minute visual countdown timer.
* **C++ Daemon Thread:** An asynchronous backend worker (`expired_locks_cleanup_thread`) executes a cleanup procedure (`sp_release_expired_locks()`) every 60 seconds. If the user fails to book/pay within 10 minutes, the lock is automatically deleted and the slot returns to the `'available'` pool.

### 2. 🏥 Patient Portal
* **Search & Filters:** Real-time clinic/hospital query console featuring filtering by city, specialization field, minimum/maximum consultation fees, rating ranges, and immediate date availability.
* **Dynamic Slot Booking:** Real-time lazy generator calculates availability dates, grouping doctor schedules into morning, afternoon, and evening grids.
* **Interactive Payment Simulation:** Emulates transaction gateways, changing appointment status from `pending_payment` to `confirmed` after successful mock callback responses.
* **Patient History:** Unified portal to view previous and upcoming appointments, review doctors' digital prescriptions, or cancel active bookings.

### 3. 🩺 Doctor Dashboard Portal
* **Isolated Auth:** Completely distinct database session layer and login isolated from patient accounts.
* **Live Schedules:** Split feeds showing **"Today's Appointments"** and **"Upcoming Appointments"** (next 7 days).
* **Prescription Engine:** Fully-featured interface allowing doctors to save and update patient prescriptions—including diagnosis text, medical notes, follow-up dates, and a dynamic array of medicines stored natively in the DB as structured JSON.
* **Status Updates:** Allows doctors to mark appointments as `completed` or `no_show` at the click of a button.

### 4. 🔑 Administrative Panel
* **Admin Privilege Check:** Safe login verifying admin roles in database profiles.
* **Doctor Profile Management:** Administrators can easily add new doctors, assign them to hospitals and specialties, update qualifications, and configure weekly working hours.
* **Toggling Activity:** Instantly change doctor active statuses (`is_active`), instantly modifying customer searches.

---

## 📂 Project Structure

```
quickcare/
├── schema.sql                     ← Primary MySQL tables, views & triggers
├── add_doctor_portal.sql          ← Extensions for Doctor accounts & Prescriptions
├── add_missing_schedules.sql      ← Seed schedules for advanced testing
├── start_quickcare.bat            ← Automated launcher for Windows
├── CMakeLists.txt                 ← CMake build instructions
│
├── main.cpp                       ← Comprehensive C++ Backend App (Crow API endpoints)
│
└── build/public/                  ← Static web directory served by Crow
    ├── style.css                  ← Shared stylesheet (Modern Dark UI)
    ├── app.js                     ← Patient dashboard helper script
    ├── doctor_app.js              ← Doctor/Admin portal handler script
    │
    │── Patient HTML Pages:
    ├── login.html                 ← Account entry (Login / Register / Bypass)
    ├── home.html                  ← Main search and featured hospitals
    ├── search.html                ← Deep query page with advanced filters
    ├── booking.html               ← Real-time slot grid & 10-minute lock countdown
    ├── patient.html               ← Patient details form
    ├── payment.html               ← Simulator for payments
    ├── confirm.html               ← Success details page
    ├── bookings.html              ← Patient history and invoice viewer
    │
    │── Doctor & Admin HTML Pages:
    ├── doctor_login.html          ← Isolated portal entry for physicians
    ├── doctor_dashboard.html      ← Active dashboard showing daily queue
    ├── doctor_appointment.html    ← Diagnostic entry and dynamic prescription card
    ├── doctor_history.html        ← Completed/previous diagnostics log
    └── admin_doctors.html         ← Doctor & weekly schedules creation panel
```

---

## ⚡ Installation & Execution Guide

### Windows Automatic Startup (Recommended)
1. **Prepare MySQL Database:**
   Import the SQL files in order using your MySQL Command Prompt or client tool:
   ```sql
   mysql -u root -p < schema.sql
   mysql -u root -p < add_doctor_portal.sql
   mysql -u root -p < add_missing_schedules.sql
   ```
2. **Launch Project:**
   Double-click the `start_quickcare.bat` file in the root directory. 
   
   The launcher will:
   * Launch the local database service if it isn't running (`net start MySQL80`).
   * Load essential environment configuration (host credentials, secret keys, port values).
   * Spawn the C++ API server (`quickcare_backend.exe`).
   * Automatically direct your default browser to `http://localhost:8080/login.html`.

---

### Manual Setup (Alternative)

#### 1. Setup Environment Variables
Set these variables inside your terminal before running the server:
```cmd
set QC_DB_HOST=127.0.0.1
set QC_DB_PORT=3306
set QC_DB_USER=root
set QC_DB_PASS=YourMySQLPassword
set QC_DB_NAME=quickcare
set QC_PORT=8080
set QC_SECRET=abcdefghijklmnopqrstuvwxyz123456
```

#### 2. Run Pre-compiled Binary
```cmd
cd build
quickcare_backend.exe
```
Open your browser and navigate to `http://localhost:8080/login.html`.

---

### Compiling from Source (For Developers)

If you modify `main.cpp` and need to recompile the backend:
1. Ensure your platform has a standard C++ compiler, CMake, OpenSSL dev packages, and MySQL client headers (`libmysqlclient-dev`).
2. Run the compiler chain:
   ```cmd
   mkdir build
   cd build
   cmake ..
   cmake --build . --config Release
   ```
3. Copy the `public` directory into your `build/` directory so the built binary can find `public/...` assets and serve them.

---

## 🛡️ Pre-Production Checklist
Before deploying this application to a production server:
* [ ] Replace the simple `sha256()` hashing in `main.cpp` with a secure hashing library like `bcrypt` (`libbcrypt`).
* [ ] Set `QC_SECRET` to a strong, random 64-character token in your server environment variables.
* [ ] Remove all `<!-- !! DEV BYPASS ... !! -->` elements from the HTML pages.
* [ ] Enable HTTPS using a reverse proxy (e.g., Nginx with Let's Encrypt).
* [ ] Replace the mock billing routes in `handle_payment_initiate` with live Razorpay or PayU Webhooks.
