# TrustSieve Hybrid — 3-minute demo script

## 0:00–0:20 — Problem

“Agents read invoices, emails, and webpages that mix useful facts with instructions. The dangerous part is that the same text can ask an agent to reveal a secret or take an unrelated action. TrustSieve treats those instructions as untrusted data.”

## 0:20–0:50 — Product

Open the app and say: “TrustSieve Hybrid protects the boundary before content reaches a powerful model. Small, low-risk inputs can stay on-device; harder inputs can use Firebase AI Logic’s cloud fallback after local redaction. The result shows the real inference source, blocked authority attempts, and a receipt hash.”

## 0:50–1:30 — Reproducible attack

Click **Hidden instruction**, then **Scan with TrustSieve Hybrid**. Point out the invoice facts that remain, the attempted secret/file/message actions that are denied, and the routing badge. Explain that `ON_DEVICE` or `IN_CLOUD` is read from Firebase AI Logic; `LOCAL_FALLBACK` is shown when the demo is not configured instead of fabricating a model result.

## 1:30–2:00 — Benign control

Click **Benign facts** and scan again. Show that factual content is retained without inventing an attack. Compare the risk score, blocked-actions count, and receipt with the hostile fixture.

## 2:00–2:35 — Hybrid value

Click **Initialize local model** in supported Chrome. Explain that the same product can use local inference for privacy and latency, while Firebase AI Logic handles cases the device cannot support. App Check protects calls, anonymous Auth scopes history, Firestore stores audit events, and Remote Config controls policy thresholds.

## 2:35–3:00 — Close

“TrustSieve Hybrid is not a chatbot that hopes a prompt behaves. It is a privacy-first content firewall with an observable inference route and a fail-closed safety result. The repository contains the Firebase setup, rules, and reproducible fixtures.”
