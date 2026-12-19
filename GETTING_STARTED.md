# Getting started

## Install safely

Download the package for your platform from [Releases](https://github.com/avlasov-co/rillforge/releases). Verify the signed checksum manifest with OpenSSL 3. Obtain the public key from a trusted copy of this repository and check its fingerprint independently.

```sh
openssl pkeyutl -verify -pubin -inkey RELEASE-PUBLIC.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
```

Compare the exact package hash with the matching line in SHA256SUMS. Use `shasum -a 256 FILE` on macOS, `sha256sum FILE` on Linux or `Get-FileHash FILE -Algorithm SHA256` in PowerShell. Stop if any check fails. For portable distributions, keep all extracted helpers in the same folder.

On Linux use a desktop session with WebKitGTK 4.1, GTK 3, bubblewrap, a Secret Service keyring and CA certificates. The AppImage also needs a working AppImage runtime environment. Windows needs WebView2 Runtime. Visual control on Mac requires macOS 14 or newer.

## First project

Choose **Use my own model** and enter your endpoint, model name and optional API key. Test tool support before using Agent mode. Start with a disposable project and leave workspace edits off until you need them. Read tool requests before approving. To use the CLI, put the entire extracted CLI folder on PATH, change to your project and run `rillforge connect`.

For an invitation, choose **Sign in**. Keep the one-time code private. Other devices use a device code from an already enrolled device. Your computer needs a network route to the server advertised by the invitation. An IPv6-only endpoint requires IPv6 connectivity.

## Phone control

Open Devices on your own computer, choose the project and create a pairing code. Pairing is distinct from account activation. For visual approvals use a personal automation grant. Phone access depends on the computer being awake, online and reachable. Remove old grants when replacing a device.

## Updating

After active turns finish, run `rillforge stop` before replacing a previous host. Update the desktop app, CLI and background listener together. A legacy private account may need a fresh server device code. Preserve your old workspace and credentials until migration has been verified.

Desktop update checks are optional under Usage. The CLI supports `rillforge update` and `rillforge update --download`. Updates require a signed channel for the target platform. Installation is manual.

## Switch accounts

First sign-in requires a server invitation or a device code. To create a one-time device code, open **Devices → Add a device to my account** on a signed-in desktop. The new device must be able to reach the address in the code. Owner access requires the private server listener.

1. Open **Account** on the desktop or the phone pairing screen. On a paired phone, look under Host or connection settings.
2. Choose **Create new sign-in key** if you need a reusable credential. Save it in your password manager. Creating a new key replaces the previous key across the account. Other signed-in devices stay signed in.
3. Finish active turns and close connected terminals. Choose **Log out or switch account**. On iOS confirm **Log out**.
4. Sign in with the next account's key, a fresh device code or an unused invitation. Choose local mode to continue without an account.

The owner sees Users and global reports. Other members see their own usage. To give someone model access, use an invitation. Never share your sign-in key, device code or recovery code.

Desktop profiles and history stay on this computer when you log out. Phone pairings are saved per account. Signing out attempts to revoke the current session on the server. If the device was offline, use a trusted owner device to block any lost session. Switchers help organize workspaces. People with access to the same operating system login can still read local files. Use separate operating system logins on untrusted shared computers.

## Native terminal

Download the CLI archive for Windows x64, Linux x64 or Apple silicon. Extract the entire archive and put the cli folder on PATH. The Windows and Linux desktop bundles also contain the command.

- `rillforge login` prompts for a private key, invitation or device code.
- `rillforge login-key` rotates and prints the reusable key. Run it in a private terminal and clear scrollback after saving it.
- `rillforge add-device` issues a one-time enrollment code.
- `rillforge logout` leaves the account and returns to local mode. If the response shows `"revoked":false`, the server could not confirm revocation.

## iOS

The public IPA is compiled for iOS devices and unsigned. It needs your own Apple signing identity and provisioning before installation. It is not a direct App Store or TestFlight install.
