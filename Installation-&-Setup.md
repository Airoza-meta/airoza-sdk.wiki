# Installation & Setup

## 1. Prerequisites
*   Node.js v16+ (Download from nodejs.org)
*   Firebase Project (for Firestore Database)

## 2. Fast Track Installation
```bash
git clone https://github.com/your-repo/airoza
cd airoza
npm install
```

## 3. Database Configuration
Airoza requires Firebase Firestore.
1.  Download your **Service Account Key** JSON from Firebase Console.
2.  Save it as `serviceAccountKey.json` in the project root.

## 4. Running the Engine
**Development:**
```bash
npm run dev
```

**Production:**
```bash
npm run build
pm2 start ecosystem.config.js
```

## 5. First Login
The default admin credentials are:
*   **User**: `admin`
*   **Pass**: `admin123`
