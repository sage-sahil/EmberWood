<p align="center"><img src="icon-192.png" width="96" alt="EmberWood icon"></p>

<h1 align="center">EmberWood</h1>
<p align="center">A daily tracker for 2027 that changes with the seasons. Keep the ember alive.</p>
<p align="center"><a href="https://sage-sahil.github.io/EmberWood/"><b>Open EmberWood</b></a></p>

## What it does

- **Daily tracking:** rate diet, gym, DSA, ML, domain study or your own tasks on a four-level bar, or enter an amount (steps, minutes) and let the target decide.
- **Calendar:** move from year to month, week and day. Each day takes the colour of its score.
- **Lock in:** confirm your day between 7 pm and 2 am. Locked and past days cannot be edited.
- **Streaks:** a day scoring 50 or more out of 100 keeps your streak going.
- **Special days:** mark a trip, festival or other day with no score.
- **Reports and reminders:** review your progress and set reminders on any date.
- **Seasons:** weather, scenery, sounds and music change through the year.

## Seasons

| Season | When |
|---|---|
| Winter | 16 November to January |
| Spring | February to April |
| Summer | May to 15 June |
| Monsoon | 16 June to August |
| Autumn | September to 15 November |

## Using it

Sign in with Google to save your data and use it on your phone and laptop. Each account sees only its own entries in the app; the site owner can view stored data through the Firebase console.

You can also visit without signing in. Entries then stay in that browser only.

To use it like an app, add it to your home screen (phone) or Dock (Mac).

## Built with

HTML, CSS and JavaScript, with Canvas, WebGL and Web Audio. Google sign-in and Cloud Firestore from Firebase. Hosted on GitHub Pages.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole website |
| `firebase-config.js` | Connection to the Firebase project |
| `songs/` | Season music |
| `manifest.webmanifest`, icons | App name and icon |

## Run your own copy

1. Create a Firebase project, turn on Google sign-in and create a Firestore database.
2. Put your own web app settings in `firebase-config.js`.
3. Publish these Firestore rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

4. Turn on GitHub Pages and add your `github.io` address to Firebase's authorised domains.

Made by [sage-sahil](https://github.com/sage-sahil).
