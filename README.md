# Drive Recorder

A web dashcam for a spare Android phone. It records 1-minute clips, uploads them to a `CarDashcam` folder in your Google Drive and deletes clips older than 48 hours.

App: https://mchanlawala.github.io/dashcam/

## Setup
1. GitHub: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
2. Google Cloud Console: enable the Google Drive API.
3. Set up the OAuth consent screen (External) and add your Gmail address as a test user.
4. Create a Web application OAuth client ID with the authorised JavaScript origin `https://mchanlawala.github.io`.
5. Open the app in Chrome on the phone, paste the client ID and tap Start recording. Allow camera, sign-in and pop-ups.

## Limits
- The screen must stay on with the app in front.
- Google sign-in expires about every hour and may need a tap to renew.
- Old clips are deleted only while the app is running and signed in.
- Up to 120 clips wait on the phone when uploads can't run.

Do not commit a client secret. This app needs only the client ID, entered on the phone.
