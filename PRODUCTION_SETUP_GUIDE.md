# 🚀 Nagar Mitram - Production Setup Guide

Complete guide to set up, configure, and deploy the Nagar Mitram civic issue management platform in development and production environments.

---

## 📋 Prerequisites

Before starting, ensure you have:

* Node.js 18+ installed
* npm installed
* Git installed
* Firebase account
* Supabase account
* Expo account (for mobile application)
* Vercel account (for Admin Dashboard deployment)
* Render account (for Backend deployment)

---

## 🗄️ Step 1: Database Setup

### 1.1 Create Supabase Project

1. Visit https://app.supabase.com
2. Create a new project named `nagarmitram`
3. Choose your organization and region
4. Set a strong database password
5. Wait for project provisioning

After setup, save the following credentials:

* Project URL
* Anon Public Key
* Service Role Key
* Database Password

These credentials will be required for both the Admin Dashboard and Mobile Application.

### 1.2 Configure Database Schema

1. Open the project SQL Editor
2. Open `supabase-setup.sql` from the project root
3. Copy the SQL contents
4. Execute the script
5. Verify the following tables are created:

* users
* issues
* comments
* votes
* notifications
* activities

### 1.3 Configure Storage

1. Open Storage in Supabase Dashboard
2. Create a bucket named `issues`
3. Set bucket visibility to Public
4. Apply storage policies from `supabase-storage-setup.md`
5. Verify file upload functionality

---

## 🔥 Step 2: Firebase Setup

### Create Firebase Project

1. Visit https://console.firebase.google.com
2. Create a new project named `nagarmitram`
3. Enable Authentication
4. Enable Email/Password Sign-In
5. Optionally enable Google Sign-In
6. Register Web and Mobile applications
7. Save Firebase configuration values for environment variables.

### Firebase Storage Rules

```firebase
rules_version = '2';

service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```
