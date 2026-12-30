# Security

port22 handles passwords and private keys, so reports are very welcome. The app has not had an independent security audit.

## Report a problem

Use **Report a vulnerability** on this repository's [Security tab](https://github.com/iret33/port22/security) to reach the maintainer privately. Please don't open a public issue for a problem that could put users at risk.

Say what you found, how to reproduce it, and which version you used. Never send real passwords, private keys or server addresses.

## How port22 protects data

- Server keys are checked by SHA-256 fingerprint. You approve a key the first time, and a changed key blocks the connection.
- Passwords, private keys, passphrases, trusted fingerprints and app data are in the iOS Keychain, readable only while the device is unlocked and only on that device.
- A saved key passphrase sits beside its private key. The biometric lock covers the screen when the app goes to the background. It does not ask again each time a key is used.
- Optional iCloud snapshots use scrypt and AES-GCM with your own passphrase, and never hold credentials.
- Port forwarding listens only on the device itself.
