# TapGate

Hardware-backed human-in-the-loop (HITL) approval system for infrastructure, secrets, and automation — replicating the "Tap Yes on your phone" prompt with Android Keystore biometric/PIN signatures.

## Architecture

- **`android/`** — Minimal Kotlin + Jetpack Compose Android app:
  - Generates an EC P-256 keypair inside the Android Hardware Keystore (StrongBox / TEE) requiring fresh biometric or device PIN unlock (`BiometricPrompt` + `CryptoObject`) for every signature.
  - Receives instant wakeup challenges via Firebase Cloud Messaging (FCM) — push payloads carry only a `challenge_id`, never secrets.
  - Renders structured challenge details (WYSIWYS: *What You See Is What You Sign*) with optional 2-digit number matching for high-risk actions.
- **`server/`** — Lightweight Go approval server:
  - Exposes a generic challenge API (`POST /v1/challenges`, long-poll/SSE wait, optional signed callback webhooks).
  - Verifies hardware-backed ECDSA signatures over `(challenge_id, nonce, action, sha256(details), decision, timestamp)`.
  - Pluggable action handlers — starting with **OpenBao JIT tokens** (`auth/token/create/<role>` with `X-Vault-Wrap-TTL` single-use response wrapping), plus n8n workflow gates, Ansible/agent approvals, and break-glass SSH/sudo.
- **`cli/`** — Small CLI helper (`tapgate`) for requesting approvals and unwrapping OpenBao JIT tokens directly to `~/.openbao-token` (`0600`).

## Security Notes

- Never commit `google-services.json`, Firebase Admin SDK service account JSON files, Android release keystores (`*.jks`, `*.keystore`), or OpenBao tokens.
- All challenge details are hashed into the signed payload so parameters cannot be modified in transit.
