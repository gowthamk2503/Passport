# 🛂 PassportX — Smart Passport Application Management System

<div align="center">

<h1>PassportX</h1>

### Modern Passport Application Platform with Exceptional User Experience

A full-stack MERN application designed to simplify and modernize the passport application process through secure authentication, multi-step workflows, document management, appointment scheduling, and automated PDF generation.

![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge\&logo=react)
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge\&logo=node.js)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge\&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge\&logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

### 🚀 Making Passport Applications Faster, Simpler & Smarter

</div>

---

# 📖 Overview

PassportX is a modern digital passport application platform that streamlines the traditional passport application process through a user-friendly interface and intelligent workflow management.

The platform enables users to:

* Register and securely authenticate
* Complete passport applications through a guided multi-step process
* Upload supporting documents
* Schedule appointments
* Track application progress
* Download generated PDF applications
* Resume unfinished applications using auto-save functionality

---

# 📸 Application Screenshots

## 🏠 Home Page

<img width="1920" height="1080" alt="Screenshot 2026-04-07 210052" src="https://github.com/user-attachments/assets/dcfeb5a1-4a07-4b37-9782-0862a50d392a" />


## 🔐 Login & Authentication

<img width="1920" height="1080" alt="Screenshot 2026-04-07 210052" src="https://github.com/user-attachments/assets/b9f1ae79-0226-4c0c-a3e1-d2840d7bce09" />


## 📄 Document Upload

<img width="1859" height="1014" alt="Screenshot 2026-04-07 210156" src="https://github.com/user-attachments/assets/029ff739-e470-46b8-8bf7-a178ff3acd7f" />


## 📅 Appointment Booking

<img width="1920" height="1080" alt="appointment" src="https://github.com/user-attachments/assets/ba810d82-d387-4b59-bead-617dbead32e3" />


---

# ✨ Features

## 🔐 Authentication & Security

* JWT Authentication
* Secure Login & Registration
* Password Encryption using bcrypt
* Protected Routes
* Role-Based Authorization
* Secure API Access

## 📋 Smart Passport Application Workflow

### Step 1 – Personal Information

* Full Name
* Date of Birth
* Gender
* Nationality

### Step 2 – Address Information

* Current Address
* Permanent Address

### Step 3 – Identity Verification

* Aadhaar Number
* PAN Number
* Driving License

### Step 4 – Document Upload

* Identity Proof
* Address Proof
* Supporting Documents

### Step 5 – Review & Submit

* Application Verification
* Final Submission

---

## 💾 Auto Save System

* Automatically saves progress
* Prevents accidental data loss
* Resume application anytime
* Save status indicators

---

## 📅 Appointment Management

* Real-time slot availability
* Passport office appointment booking
* Appointment cancellation
* Appointment tracking

---

## 📄 PDF Generation

* Download completed applications
* Printable passport records
* Professional document format

---

## 📊 Dashboard

Users can:

* Create new applications
* View submitted applications
* Track status
* Download PDFs
* Manage appointments

---

# 🛠️ Technology Stack

## Frontend

| Technology   | Purpose        |
| ------------ | -------------- |
| React.js     | User Interface |
| React Router | Navigation     |
| Axios        | API Requests   |
| React Icons  | UI Icons       |
| CSS3         | Styling        |

---

## Backend

| Technology | Purpose           |
| ---------- | ----------------- |
| Node.js    | Runtime           |
| Express.js | Backend Framework |
| JWT        | Authentication    |
| bcryptjs   | Password Security |
| Multer     | File Upload       |
| PDFKit     | PDF Generation    |

---

## Database

| Technology | Purpose           |
| ---------- | ----------------- |
| MongoDB    | Data Storage      |
| Mongoose   | Database Modeling |

---

# 📂 Project Structure

```bash
PassportX/
│
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Application.js
│   │   └── Appointment.js
│   │
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   ├── uploads/
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   ├── styles/
│   │   └── App.js
│   │
│   └── package.json
│
├── screenshots/
└── README.md
```

---

# 🚀 Installation & Setup

## Clone Repository

```bash
git clone https://github.com/gowthamk2503/PassportX.git
```

## Backend Setup

```bash
cd backend
npm install
npm start
```

Backend runs on:

```bash
http://localhost:5000
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm start
```

Frontend runs on:

```bash
http://localhost:3000
```

---

# ⚙️ Environment Variables

## Backend (.env)

```env
MONGODB_URI=mongodb://localhost:27017/passport_db

JWT_SECRET=your_secret_key

JWT_EXPIRE=7d

PORT=5000

NODE_ENV=development

CORS_ORIGIN=http://localhost:3000
```

---

## Frontend (.env)

```env
REACT_APP_API_URL=http://localhost:5000/api
```

---

# 📡 API Documentation

## Authentication APIs

```http
POST /api/auth/signup
POST /api/auth/login
GET  /api/auth/me
```

---

## Application APIs

```http
POST   /api/applications

GET    /api/applications

GET    /api/applications/:id

PATCH  /api/applications/:id/step

POST   /api/applications/:id/submit

POST   /api/applications/:id/documents

POST   /api/applications/:id/generate-pdf

GET    /api/applications/:id/download/:fileName
```

---

## Appointment APIs

```http
GET    /api/appointments/available-slots

POST   /api/appointments/:appId/book

GET    /api/appointments

PATCH  /api/appointments/:id/cancel
```

---

# 🔄 Application Workflow

```text
User Registration
        ↓
Login Authentication
        ↓
Create Passport Application
        ↓
Fill Multi-Step Form
        ↓
Upload Documents
        ↓
Auto Save Progress
        ↓
Review Information
        ↓
Submit Application
        ↓
Book Appointment
        ↓
Track Application Status
        ↓
Download PDF
```

---

# 📱 Responsive Design

PassportX is optimized for:

* Desktop
* Laptop
* Tablet
* Mobile Devices

Screen Sizes Tested:

* 1920 × 1080
* 1366 × 768
* 768 × 1024
* 414 × 896
* 375 × 667

---

# 🛡️ Security Features

* JWT Authentication
* Password Hashing
* Protected APIs
* Authorization Middleware
* Secure File Upload Validation
* CORS Protection
* Input Validation

---

# 🧪 Testing

### User Authentication

* Signup
* Login
* Logout

### Application Creation

* Multi-step form
* Auto-save testing

### Dashboard Operations

* Create Application
* Edit Application
* Track Status

### Appointment Booking

* Slot Availability
* Appointment Scheduling

### PDF Generation

* Download Application PDF

---

# 🌍 Deployment

## Backend Deployment

* Render
* Railway
* Heroku

## Frontend Deployment

* Vercel
* Netlify

---

# 🚀 Future Enhancements

* Email Notifications
* SMS Alerts
* Payment Gateway Integration
* Aadhaar Verification
* OCR Document Scanning
* AI-Based Form Assistance
* Real-Time Status Tracking
* Mobile Application

---

# 🎯 Learning Outcomes

This project demonstrates:

* Full Stack MERN Development
* JWT Authentication
* MongoDB Database Design
* REST API Development
* File Upload Management
* PDF Generation
* Responsive UI Design
* Secure Application Architecture

---

# 👨‍💻 Author

## Gowtham K

🎓 B.Tech Information Technology
🏫 Sri Eshwar College of Engineering

📧 [gowtham.k2023it@sece.ac.in](mailto:gowtham.k2023it@sece.ac.in)

### Connect With Me

* GitHub
* LinkedIn
* Portfolio

---

# 📜 License

This project is licensed under the MIT License.

---

<div align="center">

### ⭐ If you found this project useful, please consider giving it a Star ⭐

### PassportX — Making Passport Applications Simple & Accessible

</div>
