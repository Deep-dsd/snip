# Snip — URL Shortener

A minimal, modern URL shortener built with vanilla JavaScript and Firebase.

## Features

- **Create Short URLs** — Generate short 6-character codes for long URLs
- **View All URLs** — Browse all your shortened links in one place
- **Instant Redirect** — Fast lookup and redirect to original URLs
- **Copy to Clipboard** — One-click copy for easy sharing

## Tech Stack

- HTML, CSS, Vanilla JavaScript
- Firebase Firestore (database)
- Firebase Hosting

## Design

Clean glassmorphism UI with a dark theme, featuring:
- Moody charcoal background with subtle gradients
- Warm amber accent colors
- Backdrop blur effects
- Syne font for headings, DM Mono for URLs

## Setup

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/snip.git
cd snip
```

2. Create your Firebase configuration
```bash
cp firebase-config.template.js firebase-config.js
```

3. Edit `firebase-config.js` and add your Firebase project credentials:
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or select existing one
   - Add a web app and copy the configuration
   - Paste your config in `firebase-config.js`

4. Enable Firestore Database in Firebase Console
   - Go to Firestore Database
   - Create database in test mode
   - Add security rules (see below)

5. Serve locally
```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /urls/{document=**} {
      allow read, write: if true;
    }
  }
}
```

## Deploy to Firebase

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy --only hosting
```

## Project Structure

```
snip/
├── index.html         # Main app (Create & My URLs views)
├── redirect.html      # Redirect handler
├── style.css          # Glassmorphism styling
├── app.js             # Main application logic
├── redirect.js        # Redirect logic
└── firebase-config.js # Firebase configuration
```

## How It Works

1. User enters a long URL
2. App generates a random 6-character code
3. Saves the mapping to Firestore
4. Returns a short URL like `yoursite.com/redirect.html?code=abc123`
5. When visited, the short URL redirects to the original

---

Built with ❤️ for learning Firebase and web development
