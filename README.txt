YieldRank Tracker — Offline-first PWA (flat upload edition)

All files are intentionally in one folder. Extract this ZIP, select all the files inside the extracted folder, and upload them together to the ROOT of a GitHub repository.

After GitHub Pages publishes the repository root, open its HTTPS URL in Chrome once while online and wait a few seconds for the offline cache to install. Then use Chrome's menu to Install app.

Local tracker features use browser storage and work offline after the first visit/cache. Firestore sync (Init Client, Wipe & Push, Wipe & Pull) still needs internet. Export JSON backups because clearing browser site data can erase local records. The source and Firebase web config are public in a public repository/site; never place private records, passwords, or tokens in the repository.
