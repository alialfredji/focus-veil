# Publish a release

Public releases must use a Developer ID Application certificate and an Apple notary-service keychain profile. With those installed, set the profile name and run:

```sh
FOCUS_VEIL_NOTARY_PROFILE="focus-veil-notary" ./scripts/release-app.sh --publish
```

The release script builds the universal app with Hardened Runtime and a secure timestamp, creates and signs the DMG, submits it with `notarytool`, staples the accepted ticket, validates it with Gatekeeper, writes a SHA-256 checksum, tags the commit, and publishes the artifacts to GitHub Releases. Credentials remain in the macOS keychain and are never written to this repository.
