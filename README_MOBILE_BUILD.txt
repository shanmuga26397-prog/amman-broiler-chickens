BUILD THE APK USING ONLY AN ANDROID PHONE

This ZIP contains the Android Studio project and a GitHub Actions cloud-build workflow.
You do not need to install Android Studio on your phone.

1. Download and extract this ZIP on your phone (Files app > Downloads > ZIP > Extract).
2. In Chrome, sign in to GitHub or create an account at https://github.com.
3. Create a new repository. Give it a name such as amman-broiler-chickens. Keep it private if you prefer.
4. Upload the CONTENTS of the extracted ZIP to the repository root. Make sure the .github/workflows/android-build.yml file is included. If GitHub mobile upload hides dot-folders, use Chrome menu > Desktop site, then upload the files/folders.
5. Open the repository's Actions tab. If prompted, enable GitHub Actions.
6. Choose "Build Amman Broiler APK" in the workflow list and tap "Run workflow".
7. Wait for the run to finish with a green check. Open that run, scroll to Artifacts, and download "Amman-Broiler-Chickens-debug-apk".
8. Extract the downloaded artifact ZIP. Tap app-debug.apk and allow your browser/Files app to install unknown apps if Android asks. Only install APKs you built from your own repository.
9. Test the app on your phone.

IMPORTANT
- This creates a DEBUG APK for testing, not a Play Store release APK.
- This is still a prototype. Customer orders are not synced to a cloud owner dashboard, owner login is not secured, and prices/stock are not centrally controlled.
- WhatsApp opens with a prefilled order addressed to Loganathan (+91 99653 78725); the customer must press Send.
- The six sample catalogue prices are the values you supplied. Confirm them before real sales.
- Do not publish or accept real customer data until a secure backend, owner authentication, privacy notice, backups, and proper testing are added.
- GitHub Actions may require accepting GitHub terms or enabling Actions for the repository. The cloud build can fail if GitHub changes its runner/SDK availability; read the failed build log if that happens.
