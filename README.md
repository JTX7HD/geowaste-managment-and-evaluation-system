# ♻️ GeoWaste — E-Waste Management & Valuation System

> A comprehensive web-based platform for structured e-waste disposal — featuring real-time valuation, geolocation-based pickup scheduling, OTP-verified handover, and full administrative oversight.

![PHP](https://img.shields.io/badge/PHP-8.0+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Leaflet.js](https://img.shields.io/badge/Leaflet.js-1.9.4-199900?style=flat-square&logo=leaflet&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📌 Overview

GeoWaste is a multi-portal E-Waste Management and Valuation System built as a mini project for the Department of Computer Science and Engineering, Amal Jyothi College of Engineering (Autonomous), Kanjirappally, under APJ Abdul Kalam Technological University.

The platform bridges the gap between consumers wishing to dispose of e-waste responsibly and authorized collectors, backed by a powerful admin control layer — all within a single integrated web application.

---

## 🚀 Features

### 👤 User Panel
- OTP-based email verification at registration
- Dynamic E-Waste Valuation Engine (weight × price/kg)
- Leaflet.js map interface for geolocation-based pickup booking
- Real-time booking status tracking (Pending → Assigned → In Progress → Completed)
- Downloadable PDF receipts for completed transactions

### 🚛 Collector Panel
- Role-based login and task dashboard
- OTP-verified on-site handover (tamper-proof chain of custody)
- Photo upload as proof of collection
- Task status management

### 🛠️ Admin Panel
- Analytics dashboard (bookings by status, revenue, profit margin)
- Full CRUD for Users, Collectors, Categories, and Bookings
- Configurable Pricing Engine (per-category, per-kg rate, instant effect)
- Geospatial booking map with Leaflet.js markers
- Collector assignment workflows
- Financial payout management

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.0+ |
| Database | MySQL 8.0 (XAMPP) |
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| Maps | Leaflet.js v1.9.4 + OpenStreetMap |
| Email (OTP) | PHPMailer v6.6 via SMTP |
| PDF Generation | mPDF v8.0 |
| Charts | Chart.js |
| Dev Server | XAMPP (Apache 2.4 + MySQL 8.0) |
| Version Control | Git / GitHub |

---

## 🗂️ System Architecture

GeoWaste uses a **three-tier architecture**:

```
Presentation Tier  →  HTML5/CSS3/JS (User, Collector, Admin Panels)
Application Tier   →  PHP (Auth, Valuation, Booking, OTP, PDF, Admin Logic)
Data Tier          →  MySQL (Users, Bookings, Categories, OTP Tokens, Payouts)
```

External integrations: OpenStreetMap (via Leaflet.js), SMTP server (OTP dispatch).

---

## 🗄️ Database Schema

Six primary tables normalized to **3NF**:

- `users` — registered consumer accounts
- `collectors` — field agent profiles
- `ewaste_categories` — category definitions + pricing rates
- `bookings` — full pickup transaction records
- `otp_tokens` — registration & handover OTP lifecycle
- `payouts` — financial disbursement records

---

## ⚙️ Setup & Installation

### Prerequisites
- XAMPP (PHP 8.0+, MySQL 8.0, Apache 2.4)
- Composer (for PHPMailer and mPDF)
- A Gmail / SMTP2GO account for OTP email dispatch

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/JTX7HD/geowaste-managment-and-evaluation-system.git
cd geowaste-managment-and-evaluation-system

# 2. Place in XAMPP htdocs
# Copy the project folder to: C:/xampp/htdocs/geowaste/

# 3. Import the database
# Open phpMyAdmin → Create DB 'geowaste' → Import geowaste.sql

# 4. Configure environment
# Edit config/db.php with your DB credentials
# Edit config/mail.php with your SMTP credentials

# 5. Install PHP dependencies
composer install

# 6. Start XAMPP and visit
# http://localhost/geowaste/
```

---

## 🔐 Security Features

- Passwords hashed with `bcrypt` via `password_hash()`
- OTP tokens are cryptographically random, **10-minute expiry**, single-use
- All DB queries use **prepared statements** (SQL injection prevention)
- Session tokens regenerated on login (session fixation prevention)
- File uploads validated by MIME type before storage
- Collector OTP lockout after 3 failed attempts

---

## 🧪 Testing

All **25 test cases** passed across:
- User Registration & OTP Verification
- Booking & Valuation Engine
- Collector Panel (OTP handover, photo upload)
- Admin Panel (pricing, assignment, map, payouts)

Tested on Chrome, Firefox, and Edge. Responsive down to 375px (iPhone SE).

---

## 📊 Comparison with Existing Systems

| Feature | CPCB Portal | Cashify | GeoWaste |
|---|---|---|---|
| Consumer Accessibility | Low | High | **High** |
| E-Waste Valuation | None | Yes | **Dynamic** |
| Pickup Scheduling | None | Yes | **Map-Based** |
| OTP Handover Verify | No | No | **Yes** |
| Admin Analytics | Basic | Internal | **Full Dashboard** |
| Open-Source Stack | Partial | No | **Full** |
| Photo Proof Upload | No | No | **Yes** |
| Geospatial Map View | No | No | **Yes** |

---

## 🔭 Future Scope

- 📱 Native iOS/Android apps for User and Collector portals
- 🛰️ Real-time GPS tracking of collector vehicles
- 🤖 ML-based valuation using device condition + commodity price data
- ⛓️ Blockchain audit trail (Hyperledger Fabric) for regulatory compliance
- 💳 Payment gateway integration (Razorpay/UPI) for instant payouts
- 🌐 CPCB EPR Portal API integration
- 🗣️ Malayalam/Hindi/Tamil language support

---

## 👤 Author

**Joel Thomas Jacob** (AJC23CS119)  
Department of Computer Science and Engineering  
Amal Jyothi College of Engineering (Autonomous), Kanjirappally  
APJ Abdul Kalam Technological University  

**Guide:** Ms. Honey Joseph, Assistant Professor, Dept. of CSE  
**Project Coordinator:** Ms. Resmipriya MG  
**HoD:** Dr. Juby Mathew

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

> *"GeoWaste demonstrates that a modest open-source technology stack can deliver enterprise-grade functionality for socially and environmentally important applications."*
