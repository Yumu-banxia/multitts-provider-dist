# MultiTTS Next Provider Distribution

This public repository is the read-only distribution surface for first-party MultiTTS Next Provider APKs and the signed Provider repository index. Source code, Publisher Toolkit code, signing keys, credentials, models and build output remain in private repositories or controlled storage outside Git.

## Repository identity

| Field | Value |
|---|---|
| Aggregate repository ID | `org.multitts.next.providers.first-party` |
| Aggregate release tag | `first-party-repo-v0.1.0` |
| Index revision | `1` |
| Signing algorithm | `ECDSA-P256-SHA256` |
| Public-key SHA-256 | `05c376e497db9b2d894b21318b6fbad0c7e809c3d2445aa7d98b2709ade514a1` |

The aggregate entry point is:

```text
https://github.com/Yumu-banxia/multitts-provider-dist/releases/download/first-party-repo-v0.1.0/repo.json
```

The current candidate Releases are drafts. The URL becomes publicly reachable only after the maintainer publishes the corresponding Release.

## Provider Releases

Each Provider has an independent tag, version and Release. A Provider Release contains the APK, a single-Provider `repo.json`, its signed `index.json`, release metadata and `SHA256SUMS`.

| Provider tag | Runtime |
|---|---|
| `provider-edge-v0.1.0` | `runtime:edge` |
| `provider-volcengine-v0.1.0` | `runtime:volcengine` |
| `provider-readspeaker-v0.1.0` | `runtime:readspeaker` |
| `provider-google-translate-v0.1.0` | `runtime:google-translate` |
| `provider-microsoft-translator-v0.1.0` | `runtime:microsoft-translator` |
| `provider-clipchamp-v0.1.0` | `runtime:clipchamp` |
| `provider-guagua-v0.1.0` | `runtime:guagua` |
| `provider-android-tts-bridge-v0.1.0` | `runtime:android-tts-bridge` |
| `provider-cloud-openai-v0.1.0` | `runtime:cloud-openai` |
| `provider-cloud-gemini-v0.1.0` | `runtime:cloud-gemini` |
| `provider-cloud-mimo-v0.1.0` | `runtime:cloud-mimo` |
| `provider-cloud-fishaudio-v0.1.0` | `runtime:cloud-fishaudio` |
| `provider-cloud-azure-v0.1.0` | `runtime:cloud-azure` |
| `provider-cloud-dashscope-v0.1.0` | `runtime:cloud-dashscope` |
| `provider-cloud-polly-v0.1.0` | `runtime:cloud-polly` |
| `provider-cloud-volcengine-v0.1.0` | `runtime:cloud-volcengine` |
| `provider-bytedance-v0.1.0` | `runtime:bytedance-offline` |

The ByteDance APK is `arm64-v8a` only. Its model and native payload remain outside Git and are assembled from the private deterministic payload Release during Provider publication.

## Host enrollment

MultiTTS Next does not embed this repository URL. Add the exact `repo.json` asset URL after publication. The Host pins the repository public-key fingerprint, verifies the signed index and downloads Provider APKs only after the user confirms the system installer flow.

## Integrity

Before publication, release automation verifies every APK package name, version code, ABI and signer; every single-Provider and aggregate ECDSA signature; the complete Provider dependency graph; every asset size and SHA-256 digest; and the uploaded Release contents after downloading them again.

Do not open pull requests that add APKs, keys, models, source code, credentials or binaries to this repository.
