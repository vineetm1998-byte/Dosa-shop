# South Dosa - Ready-to-push Repo

This repository is prepared for you. Follow the steps below to get a signed APK built automatically via GitHub Actions.

## What's included
- `lib/main.dart` - Flutter app source (South Dosa)
- `pubspec.yaml` - dependencies
- `assets/` - placeholder images and bg
- `.github/workflows/flutter-build.yml` - GitHub Actions workflow to build APK
- `scripts/make_keystore.sh` and `make_keystore.bat` - helper scripts to generate keystore and keystore.b64
- `README.md` - this file

## Steps to get APK (easy)
1. Extract this ZIP and review files.
2. Create a new repository on GitHub (e.g., `south-dosa-app`) and push all extracted files to the repo.
   - Or use GitHub web upload for initial commit.
3. On your computer, run the script to create keystore and keystore.b64:
   - Linux/Mac: `bash scripts/make_keystore.sh`
   - Windows: double-click `scripts\make_keystore.bat`
4. Open `keystore.b64`, copy the content and add it as a GitHub secret:
   - `KEYSTORE_BASE64` → content of keystore.b64
   - `KEYSTORE_PASSWORD` → the keystore password you entered
   - `KEYSTORE_ALIAS` → alias you entered (note: in workflow we expect KEY_ALIAS)
   - `KEY_PASSWORD` → key password you entered
   *Note*: In the workflow we expect secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`
5. Push your repo to GitHub (if not already pushed). The workflow will run on push to `main` or `master` and produce an artifact:
   - Go to **Actions** → choose the workflow run → **Artifacts** → download `app-release-apk`.
6. Install the downloaded APK on your Android device and test.

## Notes
- Replace product images or texts in `lib/main.dart` with your own if needed.
- For production payments and push notifications, you'll need to integrate Razorpay / Firebase and add required config files (`google-services.json`) and API keys.
- If you want, I can guide you step-by-step during your first push and secret setup.

Enjoy — your South Dosa app is ready!
