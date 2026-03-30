# Budget Tracker — Deploy Guide

## Step 1: Firebase Setup (10 mins)

1. Go to **console.firebase.google.com**
2. Click "Add project" → name it `budget-tracker` → Create
3. In the left sidebar: **Firestore Database** → Create database → Start in **test mode** → Choose a region close to Kenya (e.g. `europe-west1`) → Enable
4. In the left sidebar: **Project Settings** (gear icon) → scroll to "Your apps" → click the **</>** (Web) icon
5. Register app with nickname "budget-tracker" → copy the `firebaseConfig` object

## Step 2: Add your Firebase config

Open `src/firebase.js` and replace the placeholder values with your actual config:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "budget-tracker-xxxxx.firebaseapp.com",
  projectId: "budget-tracker-xxxxx",
  storageBucket: "budget-tracker-xxxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123",
};
```

## Step 3: Set your user ID

In `src/App.js`, line 19, change:
```js
const USER_ID = "metro"; // ← your name/handle
```

## Step 4: Deploy to Vercel

```bash
# Install dependencies
npm install

# Test locally first
npm start

# Push to GitHub
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/budget-tracker.git
git push -u origin main
```

Then:
1. Go to **vercel.com** → Sign in with GitHub
2. Click "Add New Project" → Import your `budget-tracker` repo
3. Click **Deploy** — Vercel auto-detects Create React App
4. Your app is live at `https://budget-tracker-xxxx.vercel.app` 🎉

## Step 5: Secure Firestore (optional but recommended)

In Firebase Console → Firestore → Rules, replace with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if true; // lock this down when you add Auth
    }
  }
}
```

## Features
- ✅ Real-time sync via Firestore (works across phone + laptop)
- ✅ Weekly spending with day-by-day bar chart
- ✅ M-PESA SMS paste & auto-parse
- ✅ Monthly budgets per category
- ✅ Full transaction history with category filters
# budget-tracker-
