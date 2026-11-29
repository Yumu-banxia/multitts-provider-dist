# MultiTTS Next Provider Distribution

This public repository is the read-only distribution surface for first-party MultiTTS Next Provider APKs and the signed Provider repository index. Source code, Publisher Toolkit code, signing keys, credentials, models and build output remain in private repositories or controlled storage outside Git.

## Published artifacts

Each Provider is published from the private `multitts-providers` build repository under an independent tag:

```text
provider-<module>-v<versionName>
```

The aggregate repository index is published under:

```text
first-party-repo-v0.1.0
```

The aggregate Release contains only:

- `repo.json`
- signed `index.json`
- `SHA256SUMS`
- `provider-repository-release.json`

Provider APK downloads are referenced from their independent Releases. The aggregate Release does not duplicate source code, models or native libraries.

## Host enrollment

MultiTTS Next does not embed this repository URL. The Host accepts it only after manual enrollment by the user. Use the exact `repo.json` asset URL from the aggregate Release; the Host then pins the repository public-key fingerprint and resolves `index.json` from the same Release.

## Integrity

Before publication, release automation verifies:

- every APK package name, version code, ABI and signer;
- the repository ECDSA P-256 signature;
- the aggregate Provider dependency graph;
- every uploaded asset size and SHA-256 digest;
- that every Release remains a draft until maintainer review.

Do not open pull requests that add APKs, keys, models, source code or credentials to this repository.
