---
"react-native-passkeys": minor
---

- feat: add `preferImmediatelyAvailableCredentials` to `get()`. With no passkey for the account on the device, the call rejects (iOS `NoCredentialsException`, Android `NoCredentialException`) instead of showing the system sheet.
