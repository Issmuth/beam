# Beam

An AI learning roadmap generator. Tell Beam what you want to learn, and it builds a roadmap of modules you can work through, track and talk over in a chat.

## Features

- **Roadmaps:** Gemini 2.0 Flash turns a goal into a step-by-step plan of modules
- **Dashboard:** your saved roadmaps and progress in one place
- **Chat:** ask follow-up questions about what you're learning
- **Accounts:** Firebase sign-in

## Stack

Next.js, Tailwind CSS, Firebase Authentication, MySQL on Google Cloud SQL, the Gemini API, and Vitest for tests.

## Run it locally

```bash
npm install
npm run dev      # http://localhost:3000
npm test
```

Add a `.env.local` with:

```env
GEMINI_API_KEY=

# Cloud SQL (MySQL)
DB_USER=
DB_PASS=
DB_NAME=
INSTANCE_CONNECTION_NAME=
GOOGLE_APPLICATION_CREDENTIALS_JSON=

# Firebase
FIREBASE_SERVICE_ACCOUNT_KEY=
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

`node scripts/test-db-connection.js` checks that the database settings work.
