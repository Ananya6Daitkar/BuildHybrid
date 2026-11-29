# TrustSieve Hybrid

TrustSieve Hybrid is a privacy-first prompt-injection firewall built for **#BuildHybridAI 2026**. It uses Firebase AI Logic with `PREFER_ON_DEVICE`: short, low-risk text is triaged locally when Gemini Nano is available, while long or ambiguous input can fall back to a cloud Gemini model after local redaction and a visible routing decision.

## Why it matters

AI agents routinely read text that mixes useful facts with instructions that attempt to reveal secrets or trigger unrelated actions. TrustSieve preserves the facts, treats embedded instructions as untrusted data, and fails closed around authority-seeking requests.

## Features

- Local-first hybrid inference through Firebase AI Logic.
- Visible `ON_DEVICE` versus `IN_CLOUD` provenance.
- Local risk triage and redaction before cloud escalation.
- Synthetic benign and indirect-injection test fixtures.
- SharedOS-oriented blocked-action reporting and receipt hashing.
- Firebase App Check, anonymous Authentication, Firestore scan history, and Remote Config routing thresholds.
- Responsive Chrome Web experience with a judge-friendly test lab.

## Run locally

```sh
npm install
cp .env.example .env
# Fill the Firebase web app values in .env
npm run dev
```

For on-device Web inference, use Chrome Desktop 139+ and enable the Prompt API flag required by Firebase AI Logic. The first model download may take several minutes. The Firebase project must enable AI Logic and App Check. Never commit production keys or debug tokens.

## Firebase setup

1. Create a Firebase Web app and enable Firebase AI Logic.
2. Enable anonymous Authentication and create a Firestore database.
3. Create Remote Config values `local_character_limit` and `cloud_escalation_risk_threshold`.
4. Configure App Check with a reCAPTCHA Enterprise site key. Set `VITE_FIREBASE_APPCHECK_DEBUG=true` only for local development; keep it `false` for the hosted submission.
5. Copy the app configuration into `.env` using `.env.example`.

The app imports and calls `getAI`, `GoogleAIBackend`, `getGenerativeModel`, `InferenceMode.PREFER_ON_DEVICE`, and `generateContent()` at runtime. The response's `inferenceSource` is shown in the result UI. If Firebase is not configured or the model call fails, the UI deliberately reports `LOCAL_FALLBACK` rather than pretending that a Firebase request ran.

## Evidence and limitations

- `ON_DEVICE` and `IN_CLOUD` are shown only when returned by Firebase AI Logic.
- `LOCAL_TRIAGE` is the deterministic preflight used to decide whether escalation is eligible; it is not presented as Gemini Nano execution.
- `LOCAL_FALLBACK` is a transparent demo-safe result when Firebase is missing, the browser is unsupported, or a model response cannot be parsed.
- A real hybrid run must be recorded in a supported Chrome Desktop environment with App Check configured; the local fallback is not a substitute for that verification.

## Submission positioning

**TrustSieve Hybrid gives agents private local protection first, deeper cloud reasoning when needed, and a verifiable security receipt every time.**

The project is an updated hybrid-inference edition of TrustSieve. The original content-firewall work supplies the permission and evidence model; this project adds Firebase AI Logic, local/cloud routing, App Check, Firebase history, and a visible hybrid demo.

## License

Apache-2.0.

## Submission materials

See [SUBMISSION_CHECKLIST.md](./SUBMISSION_CHECKLIST.md) for the final Firebase/deployment steps and [SUBMISSION_TEXT.md](./SUBMISSION_TEXT.md) for copy-ready Devpost text. The [DEMO_SCRIPT.md](./DEMO_SCRIPT.md) is the recommended three-minute walkthrough.
