# Still — fresh GitHub Pages build

Still is a local-first, installable productivity PWA. It includes tasks, habits, a month calendar, read-only Google Calendar integration, and an optional Canvas assignment sync.

## 1. Create the new GitHub repository

1. On GitHub, choose **New repository**.
2. Name it `Still` (or another name you like).
3. Set it to **Public** (GitHub Pages on a free account generally requires a public repository).
4. Do not add a README, license, or `.gitignore` during creation.
5. Open the new repository and choose **Add file → Upload files**.
6. Upload every file in this folder, including both icon PNG files.
7. Commit the upload to the `main` branch.

## 2. Turn on GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**.
4. Press **Save**.
5. Wait until GitHub displays the published website URL. It will look like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## 3. Set up Google Calendar (read-only)

### A. Google Cloud project

1. Open https://console.cloud.google.com/.
2. Create a new project (or use an existing one).
3. Open **APIs & Services → Library** and enable **Google Calendar API**.
4. Open **Google Auth Platform** (or **APIs & Services → OAuth consent screen**) and configure the app.
5. Choose **External** if asked. While in Testing, add your own Google account as a test user.
6. Create an OAuth client ID. Choose **Web application**.
7. Under **Authorized JavaScript origins**, add only the origin of your GitHub Pages site. Example: `https://YOUR-USERNAME.github.io`. Do not add the repository path or a trailing slash.
8. Save and copy the OAuth Client ID. It ends in `.apps.googleusercontent.com`.

### B. Connect inside Still

1. Open your published Still website.
2. Go to **Settings → Google Calendar**.
3. Paste the OAuth Client ID and choose **Save client ID**.
4. Choose **Connect Google** and sign in to your Google account.
5. Approve the requested access. Still requests calendar-list read access and read-only event access. It cannot create, edit, or delete Google Calendar events.
6. Once connected, the available calendars appear under **Calendars to show**. Select the calendars you want displayed.

### C. Create a private Still event

1. Open **Calendar** and press **Create event**, or use the `+` button.
2. Enter a title, date, start and end time, and optional location/description.
3. Press **Save**. The event is stored only in Still's local browser storage on this device. It does not sync to, or modify, Google Calendar.

**Important Google notes**
- Google OAuth client IDs are designed to be public in browser apps; never put a client secret in this website.
- This app uses the Google Identity Services browser token flow with read-only Google Calendar scopes. The access token is held in memory for the current page session; after a full reload, connect again. Still-created events are separate local records and are never sent to Google.
- Google OAuth apps in Testing can have refresh-token and user limits. This app does not store a refresh token.
- If Google says the origin is invalid, compare the Authorized JavaScript origin with the part of your Pages URL before the repository name.
- If you change OAuth scopes or consent settings, revoke the old Still permission in https://myaccount.google.com/connections and reconnect.

## 4. Optional Canvas LMS setup

1. In Canvas, create a personal access token in your Account settings if your school permits it.
2. In Still → Settings → Canvas LMS, enter your Canvas base URL, such as `https://school.instructure.com`, and paste the token.
3. Save settings, then choose **Sync assignments**.

Canvas API access depends on your school's configuration. Some Canvas instances block browser-based cross-origin requests (CORS); if sync reports a network/CORS error, the school may not allow this static, no-backend approach. Do not share your token. It is stored in this browser's local storage, so only use it on a device/browser profile you control.

## 5. Install on iPhone

1. Open the published URL in Safari.
2. Tap the Share icon.
3. Choose **Add to Home Screen**.
4. Open Still from the new Home Screen icon.

## 6. Data and privacy

- Tasks, habits, check-ins, connection settings, and cached Canvas assignments are stored in the current browser's local storage.
- Google events remain in Google Calendar; Still only reads and caches the events it fetches for display. Events created inside Still are stored locally and never sent to Google.
- No Still account or app server is included.
- Export a backup from **Settings → Your data** before clearing browser website data or changing devices.
- Anyone who can use the same unlocked browser profile may be able to access local app data and a saved Canvas token.

## 7. Updating the website

Upload changed files to the same repository and commit to `main`. GitHub Pages will publish the update. If an old version remains visible, close and reopen the app or refresh the page. The service worker caches the app shell; a new deployment updates the cache version when `sw.js` changes.

## Troubleshooting

- **No Google calendars appear:** confirm Calendar API is enabled, the correct OAuth client ID is saved, the exact Pages origin is listed, and the Google account is a test user. Disconnect/reconnect after changing scopes.
- **Google events do not load:** connect again, select calendars, then use Refresh. Check that the selected calendars have events in the displayed range. Still-created events do not require Google connection.
- **Google events do not appear:** return to Settings and connect Google again; access tokens are session-only. You can always create private Still events without connecting Google.
- **Google origin error:** use the origin only, e.g. `https://yourname.github.io`, not `https://yourname.github.io/repository/`.
- **Canvas sync fails:** verify the Canvas base URL and token. A CORS error means the school may require a server-side integration, which is intentionally not included in this no-backend version.
