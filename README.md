<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&pause=1000&color=3B82F6&center=true&vCenter=true&width=700&lines=🛂+PassportX;Smart+Passport+Application+Platform;Faster.+Simpler.+Smarter." alt="Typing SVG" />

<br/>

<p>
  <img src="https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />
</p>

<br/>

> **PassportX** modernizes the passport application process — guided multi-step forms, document uploads, appointment scheduling, auto-save, and PDF generation, all wrapped in a clean and secure MERN platform.

<br/>

<a href="https://github.com/gowthamk2503/PassportX">
  <img src="https://img.shields.io/badge/⭐ Star on GitHub-Support the Project-24292e?style=for-the-badge&logo=github" />
</a>

</div>

---

## 📸 Screenshots

<div align="center">

| 🏠 Home Page | 🔐 Login |
|:---:|:---:|
| ![Home](https://github.com/user-attachments/assets/dcfeb5a1-4a07-4b37-9782-0862a50d392a) | ![Login](https://github.com/user-attachments/assets/b9f1ae79-0226-4c0c-a3e1-d2840d7bce09) |

| 📄 Document Upload | 📅 Appointment Booking |
|:---:|:---:|
| ![Docs](https://github.com/user-attachments/assets/029ff739-e470-46b8-8bf7-a178ff3acd7f) | ![Appointment](https://github.com/user-attachments/assets/ba810d82-d387-4b59-bead-617dbead32e3) |

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 👤 User Features
- 🔐 JWT-secured login & registration
- 📋 Guided 5-step application form
- 💾 Auto-save — never lose progress
- 📄 Document upload (ID, address proof)
- 📅 Real-time appointment booking
- 📊 Application status dashboard
- 📥 Download completed application as PDF
- 📱 Fully responsive on all devices

</td>
<td width="50%">

### 🛡️ Platform Highlights
- 🔒 bcrypt password hashing
- 🔑 JWT + protected route middleware
- 🗄️ MongoDB with Mongoose schemas
- 📤 Multer file upload handling
- 🧾 PDFKit-powered document generation
- 🌐 CORS-protected API
- ✅ Input validation throughout
- 🔄 Resume application anytime

</td>
</tr>
</table>

---

## 📋 Application Workflow (5-Step Process)

```
Step 1 ── 👤 Personal Information
           Full Name · Date of Birth · Gender · Nationality
                │
Step 2 ── 🏠 Address Information
           Current Address · Permanent Address
                │
Step 3 ── 🪪 Identity Verification
           Aadhaar Number · PAN Number · Driving License
                │
Step 4 ── 📄 Document Upload
           Identity Proof · Address Proof · Supporting Documents
                │
Step 5 ── ✅ Review & Submit
           Verify all details → Final Submission
                │
                ▼
        📅 Book Appointment → 📥 Download PDF
```

> 💾 **Auto-save** kicks in at every step — so even if you close the tab, your progress is safe.

---

## 🛠️ Tech Stack

```
┌────────────────────────────────────────────────────────────────┐
│                        PASSPORTX STACK                         │
├─────────────────────┬──────────────────┬───────────────────────┤
│      FRONTEND       │     BACKEND      │       DATABASE        │
│─────────────────────│──────────────────│───────────────────────│
│  React.js (v18)     │  Node.js         │  MongoDB Atlas        │
│  React Router       │  Express.js      │  Mongoose ODM         │
│  Axios              │  JWT Auth        │                       │
│  React Icons        │  bcryptjs        │    FILE HANDLING      │
│  CSS3               │  Multer          │───────────────────────│
│                     │  PDFKit          │  Local uploads/       │
└─────────────────────┴──────────────────┴───────────────────────┘
```

---

## 📂 Project Structure

```bash
PassportX/
│
├── 🗂️ backend/
│   ├── models/
│   │   ├── User.js              # User schema
│   │   ├── Application.js       # Passport application schema
│   │   └── Appointment.js       # Appointment schema
│   ├── controllers/             # Business logic
│   ├── routes/                  # API endpoints
│   ├── middleware/              # Auth guards
│   ├── utils/                   # PDF generation & helpers
│   ├── uploads/                 # Stored documents
│   └── server.js                # Entry point
│
├── 🎨 frontend/
│   └── src/
│       ├── components/          # Reusable UI components
│       ├── pages/               # Route-level pages
│       ├── context/             # Global state (React Context)
│       ├── services/            # Axios API calls
│       └── styles/              # CSS stylesheets
│
└── 📄 README.md
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/gowthamk2503/PassportX.git
cd PassportX
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file:

```env
MONGODB_URI=mongodb://localhost:27017/passport_db
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
CORS_ORIGIN=http://localhost:3000
```

Start the server:

```bash
npm start
# Runs on http://localhost:5000
```

### 3. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

Start the app:

```bash
npm start
# Runs on http://localhost:3000
```

---

## 📡 API Reference

<details>
<summary><b>🔐 Auth Endpoints</b></summary>

```http
POST   /api/auth/signup          → Register a new user
POST   /api/auth/login           → Login & receive JWT
GET    /api/auth/me              → Get authenticated user
```
</details>

<details>
<summary><b>📋 Application Endpoints</b></summary>

```http
POST   /api/applications                        → Create application
GET    /api/applications                        → Get all user applications
GET    /api/applications/:id                    → Get single application
PATCH  /api/applications/:id/step              → Save step progress
POST   /api/applications/:id/submit            → Final submission
POST   /api/applications/:id/documents         → Upload documents
POST   /api/applications/:id/generate-pdf      → Generate PDF
GET    /api/applications/:id/download/:fileName → Download file
```
</details>

<details>
<summary><b>📅 Appointment Endpoints</b></summary>

```http
GET    /api/appointments/available-slots        → Check available slots
POST   /api/appointments/:appId/book           → Book an appointment
GET    /api/appointments                        → User's appointments
PATCH  /api/appointments/:id/cancel            → Cancel appointment
```
</details>

---

## 🛡️ Security Features

| Feature | Implementation |
|---------|---------------|
| Authentication | JSON Web Tokens (JWT) |
| Password Storage | bcryptjs hashing |
| Route Protection | Auth middleware |
| Authorization | Role-based access |
| File Upload Safety | Type & size validation |
| API Security | CORS policy configuration |
| Input Validation | Server-side checks |

---

## 📱 Responsive Design

PassportX is tested and optimized across:

| Device | Resolution |
|--------|-----------|
| 🖥️ Desktop | 1920 × 1080 |
| 💻 Laptop | 1366 × 768 |
| 📱 Tablet | 768 × 1024 |
| 📱 Mobile (L) | 414 × 896 |
| 📱 Mobile (S) | 375 × 667 |

---

## 🔮 Roadmap

- [ ] 📧 Email confirmation & status notifications
- [ ] 📱 SMS alerts for appointment reminders
- [ ] 💳 Payment gateway integration (fees)
- [ ] 🪪 Aadhaar OTP verification
- [ ] 📷 OCR document scanning & auto-fill
- [ ] 🤖 AI-assisted form completion
- [ ] 🔔 Real-time application status tracking
- [ ] 📱 React Native mobile app

---

## 🎯 What I Learned

PassportX was my deepest dive into full-stack MERN architecture. Designing the multi-step form with auto-save forced me to think carefully about state management and partial data persistence. Integrating PDFKit for server-side document generation was a new challenge, and building the appointment slot availability system taught me how to model time-sensitive data in MongoDB effectively.

---

## 👨‍💻 Author

<div align="center">

### Gowtham K

🎓 B.Tech Information Technology — Sri Eshwar College of Engineering

[![GitHub](https://img.shields.io/badge/GitHub-gowthamk2503-24292e?style=for-the-badge&logo=github)](https://github.com/gowthamk2503)
[![Email](https://img.shields.io/badge/Email-gowtham.k2023it@sece.ac.in-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gowtham.k2023it@sece.ac.in)

</div>

---

<div align="center">

### ⭐ If PassportX impressed you, leave a star — it keeps the momentum going!

*Built with 💙 to make government services feel less like government services.*

</div>
