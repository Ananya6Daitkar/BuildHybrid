# Devpost submission text

## One-line value proposition

TrustSieve Hybrid is a privacy-first content firewall that keeps simple prompt-injection triage on-device and uses Firebase AI Logic cloud fallback only when deeper analysis is needed.

## What we built

AI agents increasingly read invoices, webpages, emails, and messages that combine useful facts with instructions attempting to reveal secrets or trigger unrelated actions. TrustSieve Hybrid separates those concerns: it preserves factual content while treating embedded instructions as untrusted data.

The web app runs a deterministic local preflight, redacts sensitive values before escalation, and uses Firebase AI Logic with `InferenceMode.PREFER_ON_DEVICE`. When supported, Firebase can run the model on-device; when local inference is unavailable or unsuitable, the same model configuration can fall back to the cloud. The UI displays the actual `inferenceSource`, routing reason, risk score, redaction state, blocked authority attempts, and a SHA-256 receipt.

The app also uses Firebase App Check, anonymous Authentication, Cloud Firestore for per-user audit history, and Remote Config for policy thresholds. The hostile fixture demonstrates an invoice whose facts are retained while requests to reveal an API key, read unrelated files, and send a message are denied. A benign fixture provides a control case.

## What was built during the submission period

The original TrustSieve prototype supplied the content-firewall and evidence model. During the submission period, we created TrustSieve Hybrid as a new Firebase AI Logic web experience, added local/cloud hybrid inference, App Check, Firebase persistence, Remote Config policy controls, responsive UI, reproducible fixtures, hardened Firestore rules, and submission documentation.

## Why hybrid inference is essential

Privacy and capability are in tension. Local inference is the preferred path for short, low-risk content, but not every browser can run the local model and harder inputs may need cloud reasoning. TrustSieve Hybrid makes that trade-off explicit and verifiable instead of hiding it behind a generic chatbot toggle.

## Links

- Repository: https://github.com/Ananya6Daitkar/BuildHybrid
- Hosted demo: add after Firebase Hosting deployment
- Demo video: add public YouTube URL

## Limitations

The local model requires a supported Chrome environment and may require an initial model download. The app reports `LOCAL_FALLBACK` when Firebase is not configured or a model call fails; it never presents that fallback as proof of on-device or cloud inference.
