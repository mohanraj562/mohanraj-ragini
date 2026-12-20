# Mohanraj & Ragini – Wedding Invitation

A one-page invitation site. Files:

- `index.html` – the whole website
- `couple.jpg` – the photo in the top section
- `firebase.json` – only needed for Firebase Hosting (https://mohanraj-ragini.web.app)

## Put it on GitHub (from a phone)
1. Open github.com/new, name the repository `mohanraj-ragini`, choose Public, tap Create repository.
2. Tap "uploading an existing file", select all four files, tap Commit changes.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
   The site opens at https://mohanraj562.github.io/mohanraj-ragini/

## Put it on https://mohanraj-ragini.web.app (Firebase Hosting)
This step needs a computer (or a friend with one).
1. In console.firebase.google.com, create a project with the ID `mohanraj-ragini`
   (its free address is then mohanraj-ragini.web.app, if the name is free).
2. On the computer, in the folder with these files:
   ```
   npm install -g firebase-tools
   firebase login
   firebase use mohanraj-ragini
   firebase deploy --only hosting
   ```
