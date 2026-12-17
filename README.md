# Thrift Number Allocator

A small browser app to assign unique random numbers to participants (useful for raffles, thrift allocations, and draws).

Enter a collector name and list participants. The app assigns each person a distinct random number, saves the draw to Firestore, and provides a shareable link that reopens the saved results.

## Features

- Generate unique random numbers for a list of people
- Persist results to Firestore and share a link to each draw

## Files

- [index.html](index.html) — Main input UI, draw generation, and saved results
- [Test/index.html](Test/index.html) — Alternate input UI
- [Test/app.js](Test/app.js) — Alternate UI logic and Firestore writes
- [Test/result.html](Test/result.html) — Alternate saved-results page
- [Test/firebase.js](Test/firebase.js) — Shared Firebase initialization (client-side)
- [Test/style.css](Test/style.css) — Styles

## Local usage

1. From the repository directory, run `python -m http.server 8000`.
2. Open `http://localhost:8000/` in a modern browser that supports ES modules.
3. Enter a collector name and one person per line.
4. Click `Generate random numbers` — results are saved to Firestore and a shareable link is shown.

No build step is required; this is a static client app.

## Firebase & Security

- The main page uses the Firebase configuration in `Test/firebase.js` and stores draws in the `randomResults` Firestore collection.
- Firebase web configuration is public. Configure Firestore Security Rules to allow only the reads and writes your app needs; authorized domains alone do not secure Firestore data.

## License

MIT
