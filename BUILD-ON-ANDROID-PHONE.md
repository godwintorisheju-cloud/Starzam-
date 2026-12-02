# Build STARZAM APK using only an Android phone

This project is configured for an Expo EAS **preview APK**. The APK is not included in this ZIP; it must be built by Expo's cloud builder.

## What you need
- An Expo account (you said you have created one).
- A GitHub account with access to GitHub Codespaces. Availability and free usage depend on GitHub's current limits.
- Your phone browser. No Termux or Android Studio is required for this route.

## 1. Upload this project to GitHub
1. Open https://github.com/new and create a repository named `starzam` (a private repository is fine).
2. On the new repository page, choose **Add file → Upload files**.
3. Extract this ZIP on your phone first, then upload the *contents* of the `starzam-starter` folder (not the ZIP itself) into the repository.
4. Commit the uploaded files.

## 2. Open a cloud computer
1. In the repository, tap the green **Code** button.
2. Choose **Codespaces → Create codespace on main**.
3. Wait for the browser-based VS Code editor to load.
4. Open **Terminal → New Terminal**.

## 3. Build the APK
Run these commands in the Codespaces terminal:

```bash
npm install
npx eas-cli login
npx eas-cli build:configure
npx eas-cli build --platform android --profile preview
```

- When `eas-cli login` asks, complete Expo sign-in in the browser.
- If `build:configure` asks to create/link an EAS project, approve it while signed into your own Expo account.
- The build command uploads the project to Expo and starts a cloud Android build.
- Wait for EAS to report **Build finished**. Open the build URL it prints and download the `.apk` to your phone.

## Important
- Do not put Supabase `service_role`, `sb_secret`, database passwords, or account passwords in the app or repository.
- STARZAM's Supabase connection is not live until the correct project URL and publishable key are configured and the SQL schema is applied and tested.
- This is a test build, not a public launch. Before public release, test sign-up, profile creation, likes/matches, chat, blocking/reporting, age gate (18+), account deletion, and privacy disclosures. App stores must review and approve the app before it appears publicly.
