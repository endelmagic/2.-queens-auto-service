QUEEN’S AUTO SERVICE — RELEASE 1.0.0

This package is the stable baseline. It preserves the existing Supabase configuration and application data.

DEPLOYMENT
1) Extract this ZIP.
2) Upload/publish the CONTENTS of the folder `2.-queens-auto-service-main` to the ROOT of the existing GitHub Pages branch (same location as index.html). Keep all files together, including version.json and sw.js.
3) Do not replace, reset, or modify the Supabase project/database.

HOW FUTURE UPDATES WORK
- The app checks version.json approximately once per minute.
- When a different version is published, signed-in users are prompted to reload; the login screen can reload automatically.
- The app defers reload while a modal, operation, or pending save is active.
- For each future release, update APP_VERSION in index.html AND the `version` field in version.json to the same semantic version (for example 1.0.1), update notes, then publish the complete site files.
- The browser cannot securely publish files to GitHub Pages by itself. Publishing the release is still an owner/deployment step; applying the update happens on devices from the in-app prompt. Never place a GitHub token in index.html.

TESTING
Before a production release, test on two devices: publish a test version change, confirm the second device receives the prompt, and confirm no prompt interrupts an open operation or pending save.
