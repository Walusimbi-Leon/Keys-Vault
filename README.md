<p align="center">
  <img src="art/keys-vault-icon.png" alt="Keys Vault Icon" width="144" height="144" />
</p>

<h1 align="center">Keys Vault</h1>

<p align="center">
  <strong>Offline, open-source password &amp; passkey vault for Android</strong><br/>
  Developed &amp; maintained by <strong>SGSS</strong> · Package ID: <code>org.sgss.keysvault</code>
</p>

---

## Overview

**Keys Vault** is a fast, privacy-first, completely offline password and passkey manager for Android compatible with the open **KeePass** database format (`.kdb` and `.kdbx` 3.1 / 4.x). It does **not** request internet permission, displays zero ads, collects zero telemetry, and keeps every credential encrypted strictly on your device or in the storage provider of your choice.

Whether you are securing personal logins, banking credentials, recovery codes, SSH notes, file attachments, or hardware-backed passkeys, Keys Vault gives you full control over your cryptographic keys.

## Key Features

- **Industry-Standard Encryption & Formats**
  - Full read/write support for `.kdb` and `.kdbx` (v3.1 and v4.0 / v4.1) encrypted databases.
  - Strong cipher choices: **AES-256**, **Twofish**, and **ChaCha20**.
  - Memory-hard key derivation functions: **Argon2d**, **Argon2id**, and **AES-KDF**.
- **Flexible Authentication & Quick Unlock**
  - Master password, **keyfile**, combined credentials, and **hardware key** challenge-response support.
  - Optional **biometric / device unlock** (fingerprint, face, or PIN/pattern) using Android Keystore.
- **Seamless Autofill & Passkeys**
  - Native Android **Autofill Service** integration for apps and web browsers.
  - **Passkeys & Credential Manager** support (create, store, and use passkeys directly from your vault on supported Android versions).
  - **Magikeyboard**: a dedicated privacy-focused input method for filling credentials into legacy apps or browsers without leaving clipboard traces.
- **Built-in TOTP / HOTP Authenticator**
  - Store and generate time-based (TOTP) and counter-based (HOTP) one-time passwords alongside your logins, with automatic clipboard copy or autofill.
- **Strong Password & Passphrase Generator**
  - Generate random passwords or memorable passphrases with configurable length, character sets (uppercase, lowercase, digits, symbols, brackets, extended ASCII), ambiguity exclusion, and live strength analysis powered by `nbvcxz`.
- **Rich Entry Management**
  - Nested groups, templates, tags, custom fields, protected notes, entry history snapshots, expiration reminders, and search/filtering.
  - Store and preview **file attachments** securely inside the encrypted database.
  - Built-in **classic & Material icon packs**, plus support for custom icons.
- **Customizable Themes & Privacy Controls**
  - Multiple light, dark, and AMOLED black Material Design themes.
  - Automatic database locking on screen-off or timeout, automatic clipboard clearing, screenshot protection mode, and memory cleanup of sensitive fields.
- **100% Offline & Open Storage**
  - Zero internet access permission — your secrets never leave your device unless you choose to sync your `.kdbx` file yourself via your preferred file manager, SD card, USB drive, or cloud storage app.

## Specifications

| Property | Value |
|---|---|
| App Name | **Keys Vault** |
| Android Package ID | `org.sgss.keysvault` |
| Minimum Android Version | Android 4.4 KitKat (API 19) |
| Target / Compile SDK | Android 16 (API 36) |
| Supported Database Formats | KeePass `.kdb`, `.kdbx` 3.1, `.kdbx` 4.x |
| Build Variant | `libre` (closed-store-free, zero tracking) |
| License | GNU General Public License v3.0 (GPL-3.0) |

## Downloading & Installing

Download the latest signed APK directly from the **[Releases](https://github.com/English-Hub1/Keys-Vault/releases)** page of this repository.

Every release APK is built automatically via GitHub Actions and signed with the permanent **Keys Vault** release keystore so future updates install smoothly over previous versions without losing local app settings or unlocked biometric preferences.

## Building from Source

### Prerequisites

- **JDK 17**
- **Android SDK** with Platform 36 (`platforms;android-36`) and Build-Tools

### Build Debug / Unsigned Release APK

```bash
./gradlew assembleLibreRelease --no-daemon
```

### Signed Release APK

Release signing reads credentials strictly from environment variables (or GitHub Actions encrypted secrets):

- `SIGNING_STORE_FILE` — path to the PKCS#12 (`.p12`) release keystore
- `SIGNING_STORE_PASSWORD` — keystore password
- `SIGNING_KEY_ALIAS` — signing key alias
- `SIGNING_KEY_PASSWORD` — signing key password

Never commit keystores or passwords to source control.

## Connect & Support SGSS

If Keys Vault helps keep your digital life secure, consider supporting ongoing development and connecting with us:

- **Donate / Support Developer:** [https://donate-to-sgss.pages.dev/](https://donate-to-sgss.pages.dev/)
- **Amazon Author Page:** [https://www.amazon.com/author/walusimbileon](https://www.amazon.com/author/walusimbileon)
- **GitHub:** [https://www.github.com/Walusimbi-Leon](https://www.github.com/Walusimbi-Leon)
- **LinkedIn:** [https://www.linkedin.com/in/walusimbileon](https://www.linkedin.com/in/walusimbileon)
- **SGSS on LinkedIn:** [https://www.linkedin.com/company/sgss-org](https://www.linkedin.com/company/sgss-org)
- **Join the community on Discord:** [https://discord.gg/sRdgEJmDwp](https://discord.gg/sRdgEJmDwp)
- **Email:** [walusimbileon2@gmail.com](mailto:walusimbileon2@gmail.com)

## License

Keys Vault is free and open-source software released under the **GNU General Public License v3.0 (GPL-3.0)**. See the [`LICENSE`](LICENSE) file and [`LICENSES/`](LICENSES/) directory for full details.
