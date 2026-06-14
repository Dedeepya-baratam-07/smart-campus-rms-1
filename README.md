# Smart Campus Resource Management System (SCRMS)

> A centralized web platform for colleges to manage classrooms, labs, seminar halls, and equipment with real-time availability, smart booking, conflict detection, QR check-in, and analytics.

---

## Features

- **Real-time availability** — live status for all campus resources powered by Firestore listeners
- **Smart booking** — conflict detection, buffer enforcement, and recurring bookings
- **Room recommendation engine** — suggests best-matched rooms based on capacity, equipment, and department
- **QR check-in** — unique QR per approved booking; no-show auto-detection after 15 minutes
- **Waitlist system** — FIFO queue with auto-allocation on cancellation
- **Multi-role dashboards** — tailored views for Students, Faculty, and Admins
- **Analytics** — utilisation rates, peak hours heatmap, booking trends, no-show tracking
- **Notifications** — in-app, email (SendGrid), and SMS (Twilio)
- **Timetable integration** — auto-block rooms from uploaded semester CSV
- **Themes** — Light, Dark, and Sepia modes; font size and high contrast controls

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3 (custom properties), Vanilla JavaScript ES6+ |
| Database | Firebase Firestore (real-time NoSQL) |
| Auth | Firebase Authentication (Email, Phone OTP, Google) |
| Storage | Firebase Storage (QR codes, resource photos) |
| Functions | Firebase Cloud Functions (Node.js) |
| Email | SendGrid (transactional email) |
| SMS | Twilio |
| Charts | Chart.js |
| Hosting | Firebase Hosting |
| Version Control | GitHub |

---

## Project Structure

```
scrms/
├── index.html                 # Entry point
├── firebase.json              # Firebase hosting + functions config
├── .firebaserc                # Firebase project alias
├── .env                       # Local environment variables (never commit)
├── .gitignore
│
├── pages/
│   ├── login.html
│   ├── register.html
│   ├── dashboard-student.html
│   ├── dashboard-faculty.html
│   ├── dashboard-admin.html
│   ├── resources.html
│   ├── resource-detail.html
│   ├── booking-form.html
│   ├── analytics.html
│   └── settings.html
│
├── components/
│   ├── navbar.js
│   ├── sidebar.js
│   ├── resource-card.js
│   ├── availability-calendar.js
│   ├── booking-form.js
│   ├── notification-panel.js
│   └── qr-scanner.js
│
├── scripts/
│   ├── firebase.js            # Firebase initialisation & exports
│   ├── auth.js                # Auth functions
│   ├── bookings.js            # Booking CRUD
│   ├── resources.js           # Resource queries
│   ├── conflict-engine.js     # Conflict detection
│   ├── recommendation.js      # Room recommendation engine
│   ├── waitlist.js            # Waitlist management
│   ├── notifications.js       # In-app notification handler
│   └── analytics.js           # Analytics data fetching
│
├── styles/
│   ├── variables.css          # CSS custom properties (all themes)
│   ├── global.css             # Resets, typography, base styles
│   ├── components.css         # Shared component styles
│   └── pages/                 # Page-specific styles
│
├── assets/
│   ├── icons/
│   └── images/
│
├── functions/                 # Firebase Cloud Functions
│   ├── index.js
│   ├── notifications.js
│   ├── qr.js
│   ├── waitlist.js
│   └── analytics.js
│
└── docs/
    ├── tasks.md
    ├── design.md
    ├── requirements.md
    └── README.md
```

---

## Local Setup

### Prerequisites
- Node.js 18+
- Firebase CLI: `npm install -g firebase-tools`
- A Firebase project (see [Firebase Console](https://console.firebase.google.com))

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/smart-campus-rms.git
cd smart-campus-rms
```

### 2. Install dependencies
```bash
npm install
cd functions && npm install && cd ..
```

### 3. Configure environment
```bash
cp .env.example .env
# Fill in your Firebase config values in .env
```

### 4. Connect Firebase
```bash
firebase login
firebase use --add   # Select your Firebase project
```

### 5. Set Cloud Function environment variables
```bash
firebase functions:config:set \
  sendgrid.api_key="YOUR_SENDGRID_KEY" \
  twilio.account_sid="YOUR_TWILIO_SID" \
  twilio.auth_token="YOUR_TWILIO_TOKEN" \
  twilio.phone_number="YOUR_TWILIO_NUMBER" \
  qr.signing_secret="YOUR_RANDOM_SECRET"
```

### 6. Start Firebase Emulators (local dev)
```bash
firebase emulators:start
```
Opens: Auth on :9099 · Firestore on :8080 · Functions on :5001 · Hosting on :5000

### 7. Seed development data
```bash
node scripts/seed.js
```

---

## Deployment

```bash
# Deploy everything
firebase deploy

# Deploy only hosting
firebase deploy --only hosting

# Deploy only functions
firebase deploy --only functions

# Deploy only Firestore rules
firebase deploy --only firestore:rules
```

---

## Branch Strategy

```
main          ← production (protected; requires PR review)
  └── develop ← integration branch
        └── feature/task-001   ← individual task branches
        └── feature/task-002
        └── fix/auth-otp-timeout
```

**Commit format:**
```
feat(module): short description         ← new feature
fix(module): short description          ← bug fix
docs(readme): short description         ← documentation
chore(deps): short description          ← maintenance
```

---

## Task Progress

See [tasks.md](./tasks.md) for the full 39-task development checklist broken by phase.

| Phase | Tasks | Status |
|---|---|---|
| 0 — Setup | #001–#004 | [ ] |
| 1 — Auth | #005–#009 | [ ] |
| 2 — Resources | #010–#013 | [ ] |
| 3 — Bookings | #014–#018 | [ ] |
| 4 — Waitlist | #019–#020 | [ ] |
| 5 — Smart | #021–#022 | [ ] |
| 6 — Notifications | #023–#025 | [ ] |
| 7 — Dashboards | #026–#028 | [ ] |
| 8 — Analytics | #029–#030 | [ ] |
| 9 — Admin Tools | #031–#033 | [ ] |
| 10 — Settings | #034–#035 | [ ] |
| 11 — Deploy | #036–#039 | [ ] |

---

## Contributing

1. Pick the next uncompleted task from `tasks.md`
2. Create a branch: `git checkout -b feature/task-NNN`
3. Implement the task against its acceptance criteria
4. Commit: `git commit -m "feat(module): description (Task #NNN)"`
5. Push and open a PR against `develop`
6. PR requires one review before merge

---

## License

MIT — built for educational and hackathon purposes.
