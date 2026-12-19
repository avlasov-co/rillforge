# Rillforge

Rillforge runs coding agents on your computer. Connect a model on your network or bring an API key. Use the desktop app and terminal for the same project, then open a paired phone to review work, queue a message or approve an action.

[Downloads and release notes](https://github.com/avlasov-co/rillforge/releases) · [Getting started](GETTING_STARTED.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md)

## 0.2.1 public beta

This repository hosts distribution materials and documentation. A build is available when it appears under **Releases**. GitHub's automatic source archives contain the documentation tree. Choose a platform package from the release assets.

| Platform | Package |
| --- | --- |
| macOS on Apple silicon | [Desktop DMG](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-macOS-arm64.dmg) · [CLI](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-CLI-macOS-arm64.tar.gz) |
| Windows x64 | [Installer](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-Windows-x64-Setup.exe) · [Portable ZIP](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-Windows-x64.zip) · [CLI](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-CLI-Windows-x64.zip) |
| Linux x64 | [Debian](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-Linux-x64.deb) · [AppImage](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-Linux-x64.AppImage) · [Portable](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-Linux-x64.tar.gz) · [CLI](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-CLI-Linux-x64.tar.gz) |
| Android | [Release APK](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-Android-release.apk) |
| iOS | [Unsigned IPA](https://github.com/avlasov-co/rillforge/releases/download/v0.2.1/Rillforge-iOS-unsigned.ipa) for personal signing and provisioning |

**Windows builds have no Authenticode publisher signature.** Windows may display an unknown publisher warning. The Mac app is Developer ID signed and notarized. Verify the signed checksums for every platform before installing.

## Switch accounts

Before signing out, save a sign-in key in a password manager or make sure you have another device signed in. Choose **Account → Log out or switch account**. Sign back in with your private key or a fresh device code to return to your workspace. [Account guide](GETTING_STARTED.md#switch-accounts)

## Choose a connection

* **Your model.** Start without an account. Use the URL of a local server or a compatible provider. An agent needs a working Responses tool interface.
* **Shared model.** A server administrator can issue a private one-time invitation. The model runs remotely. Your tools run on your computer.
* **Paired computer.** Scan a project pairing code with the companion app. Give each device only the permissions it needs.

An invitation for a shared model grants no access to the administrator's personal projects or computers. You can use local models independently of the shared service.

## Credits

Rillforge includes a modified version of the open-source OpenAI Codex CLI. Rillforge is independent and is not endorsed by OpenAI. See [third-party notices](THIRD_PARTY_NOTICES.txt) and [distribution terms](DISTRIBUTION.md).
