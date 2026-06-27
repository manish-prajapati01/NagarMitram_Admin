# ⚡ Nagar Mitram - Quick Start Guide

Get the Nagar Mitram platform running locally in under 10 minutes.

---

## 🎯 Setup Overview

1. Configure Database
2. Start Admin Dashboard
3. Start Mobile Application
4. Verify Core Features

---

## 1️⃣ Database Setup

### Create Supabase Project

1. Visit https://app.supabase.com
2. Create or select your Supabase project
3. Open **SQL Editor**

### Configure Database Schema

1. Open `supabase-setup.sql` from the project root
2. Copy the complete SQL script
3. Paste it into the SQL Editor
4. Execute the script
5. Verify the following tables are created:

* users
* issues
* comments
* votes
* notifications
* activities

### Configure Storage

1. Open **Storage**
2. Create a bucket named `issues`
3. Set bucket visibility to **Public**
4. Apply storage policies from `supabase-storage-setup.md`

Database setup complete.

---

## 2️⃣ Admin Dashboard

### Install Dependencies

```bash
npm install
npm run dev
```

### Open Application

Visit:

```text
http://localhost:3001
```

### Create Administrator Account

1. Open the Sign Up page
2. Create an administrator account
3. Sign in using your credentials

Admin Dashboard is ready.

---

## 3️⃣ Mobile Application

### Install Dependencies

```bash
npm install
npm start
```

### Launch Application

#### Option A - Physical Device

1. Install Expo Go
2. Start the development server
3. Scan the QR code

#### Option B - Emulator

* Press `a` for Android
* Press `i` for iOS

Mobile application is ready.

---

## 4️⃣ Verify Functionality

### Test Issue Reporting

1. Create a user account
2. Login
3. Open Report Issue
4. Select a category
5. Add title and description
6. Upload image (optional)
7. Submit issue

### Test Admin Dashboard

1. Open the dashboard
2. Verify the issue appears
3. Open issue details
4. Review information

### Test Status Updates

1. Change issue status
2. Save changes
3. Verify updates appear correctly

### Test Comments and Voting

1. Open issue details
2. Add a comment
3. Submit a vote
4. Verify updates are reflected

---

## ✅ Core Features Checklist

* Database connectivity
* Authentication
* Issue reporting
* Image uploads
* Comments
* Voting system
* Status management
* Notifications

---

## 🐛 Troubleshooting

### Admin Dashboard Fails to Start

```bash
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Mobile Application Fails to Connect

```bash
expo start -c
```

### Data Is Not Displayed

* Verify environment variables
* Verify database schema execution
* Verify Supabase connection
* Restart the development server

### Image Upload Issues

* Verify `issues` bucket exists
* Verify bucket visibility is Public
* Verify storage policies are configured

---

## 🚀 Useful Commands

### Admin Dashboard

```bash
npm run dev
npm run build
npm start
npm run lint
```

### Mobile Application

```bash
npm start
npm run android
npm run ios
expo start -c
```

---

## 💡 Development Tips

* Keep both applications running during development.
* Use browser developer tools for debugging.
* Use Expo Developer Tools for mobile debugging.
* Create separate test accounts for different user roles.
* Monitor console logs for errors.

---

## 📚 Next Steps

1. Configure environment variables
2. Deploy Admin Dashboard on Vercel
3. Deploy Backend on Render
4. Configure production database and storage
5. Perform end-to-end testing

---

**Happy Building! 🚀**
