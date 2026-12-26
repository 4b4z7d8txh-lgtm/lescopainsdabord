# lescopainsdabord

A small shared calendar for four friends to find the best dates to meet.

- `index.html`: the whole app. Firebase keys and group settings are at the top.
- `firestore.rules`: security rules to paste into the Firebase console.

## Setup

1. In the [Firebase console](https://console.firebase.google.com), create a project (Analytics is not needed). Stay on the free Spark plan.
2. Open **Firestore**, choose **Create database**, **Standard edition**, the default database ID, a location near you (`europe-west2` is London) and **production mode**.
3. In Firestore's **Rules** tab, replace everything with the contents of `firestore.rules` and press **Publish**.
4. In **Project settings > General > Your apps**, add a web app (`</>`), without Firebase Hosting. Copy the `firebaseConfig` values into the block at the top of `index.html`.
5. In this repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

To remove somebody, delete their document (`p1` to `p4`) in the `availability` collection in the Firebase console.

## What the rules protect

They limit the database to four documents containing valid fields, and block listing, deleting and all other collections.
They do **not** check who is asking. Anyone who finds this site can read or change the group's data, because the passcode and keys are visible in the page. Don't store anything sensitive.
