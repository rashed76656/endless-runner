# 🍬 Candy World Runner - 3D Endless Runner

A 3D endless runner game built with Three.js and Firebase, featuring:
- ✅ Real-time cloud sync across devices
- ✅ User authentication (email/password)
- ✅ Global leaderboard
- ✅ Player analytics dashboard
- ✅ Multiple characters and road themes
- ✅ Daily missions system

## 📦 Quick Start (Local Development)

```bash
python -m http.server 8000
# Open http://localhost:8000 in your browser
```

## 🚀 Deployment to Vercel

### Prerequisites
1. GitHub account
2. Vercel account (free at vercel.com)
3. Firebase project configured

### Step-by-Step Deployment

#### 1. **Initialize Git & Create GitHub Repository**
```bash
cd endless-runner
git init
git add .
git commit -m "Initial commit: Candy World Runner game"
```

Then create a new repository on GitHub.com:
- Go to https://github.com/new
- Name: `candy-world-runner`
- Description: "3D Endless Runner Game with Firebase"
- Click "Create repository"

Push your code:
```bash
git remote add origin https://github.com/YOUR_USERNAME/candy-world-runner.git
git branch -M main
git push -u origin main
```

#### 2. **Connect to Vercel**
- Go to https://vercel.com and sign in with GitHub
- Click "New Project"
- Select your `candy-world-runner` repository
- Click "Import"

#### 3. **Configure Environment Variables in Vercel**
In Vercel dashboard, go to **Settings > Environment Variables** and add these:

From your Firebase Console:
- `VITE_FIREBASE_API_KEY` = Your API Key
- `VITE_FIREBASE_AUTH_DOMAIN` = Your Auth Domain
- `VITE_FIREBASE_PROJECT_ID` = Your Project ID
- `VITE_FIREBASE_STORAGE_BUCKET` = Your Storage Bucket
- `VITE_FIREBASE_MESSAGING_SENDER_ID` = Your Messaging Sender ID
- `VITE_FIREBASE_APP_ID` = Your App ID

#### 4. **Update Firebase Config (Important!)**

Before deploying, update your Firebase config to use environment variables.

Edit `src/config/env.js`:
```javascript
window.CANDY_RUNNER_ENV = {
    firebase: {
        apiKey: process.env.VITE_FIREBASE_API_KEY || 'YOUR_API_KEY',
        authDomain: process.env.VITE_FIREBASE_AUTH_DOMAIN || 'YOUR_AUTH_DOMAIN',
        projectId: process.env.VITE_FIREBASE_PROJECT_ID || 'YOUR_PROJECT_ID',
        storageBucket: process.env.VITE_FIREBASE_STORAGE_BUCKET || 'YOUR_STORAGE_BUCKET',
        messagingSenderId: process.env.VITE_FIREBASE_MESSAGING_SENDER_ID || 'YOUR_MESSAGING_SENDER_ID',
        appId: process.env.VITE_FIREBASE_APP_ID || 'YOUR_APP_ID'
    }
};
```

#### 5. **Deploy Firestore Rules (Important!)**

Your game needs Firestore rules deployed:
1. Go to Firebase Console > Firestore Database > Rules tab
2. Copy content from `firestore.rules` file
3. Paste into Firebase Rules editor
4. Click "Publish"

#### 6. **Deploy to Vercel**
- Go back to Vercel dashboard
- Click "Deploy" 
- Vercel will automatically deploy your code

#### 7. **Verify Deployment**
- Your game will be live at `https://candy-world-runner.vercel.app` (or your custom domain)
- Test login, save data, check leaderboard

## 📁 Project Structure

```
endless-runner/
├── candy-world-runner.html    # Main game file (single HTML)
├── src/
│   ├── config/
│   │   └── env.js             # Firebase config loader
│   ├── data/
│   │   └── game-data.js       # Game constants and data
│   └── systems/
│       └── event-bus.js       # Event system
├── assets/
│   └── ui/                    # UI assets
├── firestore.rules            # Firestore security rules
├── vercel.json                # Vercel config
├── package.json               # Project metadata
├── .gitignore                 # Git ignore rules
└── README.md                  # This file
```

## 🔧 Features

### Authentication
- Email/password signup & login
- Password reset via email
- Persistent sessions across devices
- Anonymous fallback mode

### Cloud Sync
- Automatic save syncing to Firestore
- Multi-device player continuity
- Offline mode support
- Highest score conflict resolution

### Leaderboard
- Real-time global top 100 players
- Sortable by score and candies
- Mobile responsive

### Analytics
- Total games played
- Best score tracking
- Average score calculation
- Total playtime in hours
- Unlocked achievements display

### Security
- Email-scoped Firestore rules
- No unauthorized data access
- Server-side timestamps

## 🐛 Troubleshooting

**Leaderboard not loading?**
- Ensure Firestore rules are deployed
- Check Firebase is initialized in browser console
- Wait for Firestore index to build (if new project)

**Saves not syncing?**
- Verify Firebase credentials in Vercel > Settings > Environment Variables
- Check user is authenticated
- Ensure Firestore database exists

**Game not loading?**
- Check browser console for errors
- Verify All Three.js and Firebase CDN links load
- Check CORS settings if using custom domain

## 📝 Production Checklist

- [ ] Git repo created and pushed
- [ ] Vercel project created and connected
- [ ] Environment variables set in Vercel
- [ ] Firebase config updated to use env vars
- [ ] Firestore rules published
- [ ] Test login/register flow
- [ ] Test save/sync functionality
- [ ] Test leaderboard loads
- [ ] Test analytics dashboard
- [ ] Test on mobile devices

## 🎮 Game Controls

- **Arrow Keys / A/D** - Move left/right
- **Touch** - Tap left/right side of screen
- **Space** - Restart (on game over)

## 📧 Contact

For issues or suggestions, check the GitHub repository.

---

**Deploy Status**: Ready to go live! 🚀
