# BuildHybridAI submission checklist

## Already complete

- [x] Public GitHub repository: `https://github.com/Ananya6Daitkar/BuildHybrid`
- [x] Apache-2.0 open-source license
- [x] Firebase AI Logic imported and called at runtime
- [x] `InferenceMode.PREFER_ON_DEVICE` configured
- [x] App Check, anonymous Auth, Firestore, and Remote Config integration
- [x] Synthetic hostile-instruction and benign-control fixtures
- [x] Transparent `ON_DEVICE`, `IN_CLOUD`, `LOCAL_TRIAGE`, and `LOCAL_FALLBACK` labels
- [x] Per-user Firestore rules
- [x] Responsive web UI and 3-minute demo script
- [x] Production build verified with `npm run build`
- [x] Public Firebase Hosting deployment verified at `https://trustseive-hybrid.web.app`
- [x] Production App Check enforced with a domain-restricted reCAPTCHA Enterprise key
- [x] Chrome Prompt API enabled and a live `on_device` result captured in supported Chrome

## Required account-level steps

1. Create a Firebase project and Web app.
2. Enable Firebase AI Logic, Anonymous Authentication, Firestore, and App Check.
3. Copy `.env.example` to `.env` and replace every `replace-me` value.
4. Install/login to the Firebase CLI, then run:

   ```sh
   npm run build
   firebase use YOUR_PROJECT_ID
   firebase deploy --only hosting,firestore:rules
   ```

5. Open the hosted URL in supported Chrome and capture one real `ON_DEVICE` result and one real `IN_CLOUD` fallback result. (Both were verified during setup.)
6. Record an English demo of no more than three minutes and upload it publicly to YouTube.
7. Create the Devpost submission, select **Web (Chrome)**, and paste the project text from `SUBMISSION_TEXT.md`.
8. Add the hosted URL, GitHub URL, YouTube URL, screenshots, and team members, then submit before the deadline.

## Do not claim until verified

- Do not describe `LOCAL_FALLBACK` as Gemini Nano execution.
- Do not claim that the app works offline.
- Do not place Firebase secrets, App Check production keys, or personal data in GitHub or Devpost.
