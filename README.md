# CommUnity — Responsive Civic Engagement Platform

A responsive civic engagement prototype connecting citizens, students, universities, industries and local authorities. The frontend uses HTML, CSS and vanilla JavaScript. Firebase Authentication manages accounts and Cloud Firestore stores shared civic data with real-time listeners.

## Run locally

Use VS Code Live Server or:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Main files

- `index.html` — application structure and Firebase SDK includes.
- `style.css` — responsive styling.
- `data.js` — sample data, validation constants and password-safe local cache.
- `script.js` — application logic and role-specific interactions.
- `firebase-config.js` — Firebase web configuration.
- `firebase-service.js` — authentication integration, sample-data initialization, Firestore writes and real-time listeners.
- `firestore.rules` — prototype Firestore security rules.
- `FIREBASE_SETUP.md` — Firebase Console and deployment instructions.
- `assets/` — SVG logo and civic issue illustrations.

## Demo logins

All one-click demo accounts use password `demo123`:

| Role | Email |
|---|---|
| Citizen | `ananya.citizen@community.demo` |
| Student | `arjun.student@community.demo` |
| University | `civiccell@metrotech.demo` |
| Industry | `csr@apexinfra.demo` |
| Government | `ward151@municipality.demo` |
| Admin | `admin@community.demo` |

The first click creates that demo account in Firebase Authentication. These are public demonstration identities only.

## Shared features

- Firebase Email/Password authentication.
- Shared problem reports, supporters and discussion threads.
- Shared initiatives, petitions, simulated funding campaigns and notifications.
- Firestore real-time listeners across signed-in devices.
- Local cache for fast initial display and limited offline resilience.

## Still simulated / future scope

- Image hosting: new photo uploads remain local to the submitting browser; other devices show the category illustration.
- Payments and financial pledges.
- GPS/photo authenticity verification.
- Institutional and government account verification.
- Production-grade server-enforced role authorization, audit logs and abuse prevention.
