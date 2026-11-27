# AGENTS.md

Instructions for AI coding agents working in this repository. Read this before making changes.

## Project overview

Unify is a student productivity and well-being web app: a single-page app built with Vue 3, Vite, Vuetify 3 and Bootstrap 5, backed by Firebase Auth and Cloud Firestore. It is hosted on Firebase Hosting at https://unify-app-wad2.web.app/.

## Commands

```sh
npm install        # install dependencies (Node ^20.19.0 or >=22.12.0)
npm run dev        # start the Vite dev server with hot reload
npm run build      # production build into dist/
npm run preview    # serve the production build locally
```

The project has no test suite, linter or formatter. Use `npm run build` as the minimum check: it must succeed before you consider a change done. For UI changes, also run `npm run dev` and check the affected page in a browser.

## Environment

- Firebase and Google Maps config come from `VITE_*` variables in a root `.env` file (the README lists them). `.env` is gitignored. **Never commit it, print its values, or hard-code keys in source.**
- Read config only through `import.meta.env.VITE_*`. A new variable must also be added to both workflows in `.github/workflows/`, which pass the variables to the build from GitHub secrets.

## Layout

```
src/
  main.js             app bootstrap: router, Vuetify, Bootstrap CSS/JS (exposed as window.bootstrap)
  App.vue             root shell: Navbar + <router-view>
  firebase.js         the only Firebase init; exports { app, db, auth }
  router/index.js     routes, page titles, auth guard
  views/              one large single-file component per page (Home, Calendar, Study, Nutrition, Wellbeing, Journal, Register, Settings)
  components/         shared UI (Navbar, PageViewer)
  plugins/            vuetify.js (includes labs VCalendar), googleMaps.js (lazy script loader)
  utils/auth.js       performLogout(): sign-out plus storage and cache cleanup
  assets/             global CSS and images
firestore.rules       Firestore security rules (see the caveat below)
firebase.json         hosting config: serves dist/ with an SPA rewrite to index.html
```

The `@/` alias resolves to `src/`. Use it for imports instead of long relative paths.

## Conventions

- **Firebase:** import `db` and `auth` from `@/firebase`. Never call `initializeApp` anywhere else.
- **User data:** every user-owned document stores a `userId` field, and every query filters on `where('userId', '==', uid)`. Get `uid` from `onAuthStateChanged`. Firestore collections in use: `events`, `journals`, `meals`, `workouts`, `workout_schedules`, `profiles` (doc id = uid), `studydata`, `studytimes`, `flashcards`, `exams`, `moodLogs`, `sleepLogs`, `config/mets`.
- **Realtime listeners:** store the unsubscribe function from every `onSnapshot` and call it on unmount (`onBeforeUnmount` / `beforeUnmount`). A missing unsubscribe leaks listeners across navigation and logout.
- **Component style:** views mix the Options API (CalendarView, StudyView) and `<script setup>` with the Composition API (the rest). When editing a file, keep its existing style. Do not convert files between the two.
- **Shared data:** HomeView re-implements some logic from other views (for example, event sync with CalendarView and meal/workout totals with NutritionView). When you change how a collection is read or written, search for every usage (`grep -rn "'events'" src`) and keep them consistent.
- **UI:** use Bootstrap classes and Vuetify components, matching the page you are editing. Use `lucide-vue-next` for icons. Pages must work at mobile width.
- **Routes:** a new page needs a lazy-loaded route with `meta.title` in `router/index.js`. If the page requires login, add its route name to `protectedNames`.

## Firestore rules caveat

`firestore.rules` defines rules only for `profiles`, `meals` and `workouts`, and denies everything else. The app, however, uses many more collections. Treat this file as out of sync with the deployed rules. CI does not deploy it. Do not deploy rules, or change the schema of `meals`/`workouts`/`profiles` (whose allowed keys are restricted there), without asking the user first.

## Deployment

- A push to `main` triggers GitHub Actions to build and deploy to the live Firebase Hosting channel. Pull requests get a preview channel.
- Do not run `firebase deploy` or push to `main` unless the user explicitly asks.

## Git

- Commit messages use Conventional Commit prefixes in lowercase: `fix:`, `style:`, `docs:`, `chore:`, `feat:`. Example: `fix: sticky navbar`.
- Keep commits focused. Don't reformat unrelated code in the very large view files, because it makes the diff hard to review.
