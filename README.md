# 🏛️ Nagar Mitram - Civic Issue Management System

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)

## 🚀 Smart Civic Issue Reporting & Management Platform

Nagar Mitram is a full-stack civic issue management platform that enables citizens to report local issues such as potholes, garbage collection problems, water leakage, streetlight failures, and other municipal concerns. The platform provides real-time issue tracking and an administrative dashboard for monitoring, assigning, and resolving complaints efficiently.

---

## ✨ Key Features

### 📱 User Application

* User registration and authentication
* Report civic issues with images and location
* Track issue status in real time
* Comment on issues
* Vote on community issues
* Receive status notifications
* View issue history

### 💻 Admin Dashboard

* Real-time dashboard and analytics
* Issue management and status updates
* Category-wise issue monitoring
* Interactive issue visualization
* User and complaint management
* Notifications and activity tracking
* Department-wise issue assignment

---

## 🛠️ Technology Stack

### Frontend

* Next.js 14
* React.js
* TypeScript
* Tailwind CSS
* Material UI
* Zustand

### Mobile Application

* React Native
* Expo

### Backend

* Node.js
* Express.js

### Database & Services

* Supabase
* Firebase Authentication
* Firebase Storage

### Development Tools

* Git & GitHub
* npm
* Postman
* Vercel
* Render

---

## 📋 Prerequisites

Before running the project locally, install:

* Node.js v18+
* npm
* Git
* Expo Go application
* Supabase account
* Firebase account

---

## 🚀 Local Setup

### Clone Repository

```bash
git clone <your-repository-url>
cd NagarMitram
```

### Install Dependencies

#### Admin Dashboard

```bash
npm install
npm run dev
```

Admin Dashboard:

```text
http://localhost:3001
```

#### Mobile Application

```bash
npm install
npm start
```

Scan the QR code using Expo Go or run using an emulator.

---

## 🔐 Environment Variables

Create `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id

NEXTAUTH_URL=http://localhost:3001
NEXTAUTH_SECRET=your_secret
```

---

## 📁 Project Structure

```text
NagarMitram/
├── app/
├── components/
├── lib/
├── styles/
├── packages/
├── CivicIssue_backend/
├── public/
├── scripts/
├── package.json
└── README.md
```

---

## 🔧 Available Scripts

```bash
npm run dev
npm run build
npm start
npm run lint
npm run type-check
npm run test
npm run analyze
```

---

## 🧪 Core Functionalities

### User Workflow

1. Register and Login
2. Report Civic Issue
3. Upload Images
4. Track Issue Progress
5. Add Comments
6. Vote on Issues
7. Receive Updates

### Admin Workflow

1. View Dashboard Analytics
2. Monitor Reported Issues
3. Assign Issues
4. Update Issue Status
5. Review Comments
6. Track Activities
7. Monitor Resolution Progress

---

## 🚢 Deployment

### Admin Dashboard

* Platform: Vercel

```bash
vercel
```

### Backend

* Platform: Render

### Mobile Application

* Platform: Expo EAS Build

```bash
eas build --platform android
eas build --platform ios
```

---

## 📈 Future Enhancements

* Push notifications
* Offline support
* Advanced analytics dashboard
* Multi-language support
* Report export functionality
* AI-assisted issue categorization
* Performance monitoring

---

## 🤝 Contribution

Contributions and suggestions are welcome. Feel free to open issues and submit pull requests.

---

## 📝 License

This project is licensed under the MIT License.

---

## 🎯 Project Objective

To improve communication between citizens and municipal authorities by providing a digital platform for reporting, tracking, and resolving civic issues efficiently and transparently.

---

**Built with ❤️ using Next.js, React Native, Supabase, Firebase, and Node.js.**
