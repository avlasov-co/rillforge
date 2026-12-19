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

For an invitation, choose **I have an invitation** in a fresh workspace. Keep the one-time code private. Other devices use a device code from an already enrolled device. Your computer needs a network route to the server advertised by the invitation. An IPv6-only endpoint requires IPv6 connectivity.

## Phone control

Open Devices on your own computer, choose the project and create a pairing code. Pairing is distinct from account activation. For visual approvals use a personal automation grant. Phone access depends on the computer being awake, online and reachable. Remove old grants when replacing a device.

## Updating

After active turns finish, run `rillforge stop` before replacing a previous host. Update the desktop app, CLI and background listener together. A legacy private account may need a fresh server device code. Preserve your old workspace and credentials until migration has been verified.

Desktop update checks are optional under Usage. The CLI supports `rillforge update` and `rillforge update --download`. Updates require a signed channel for the target platform. Installation is manual.

## Use an existing account

1. On a signed-in desktop, open **Devices → Add a device to my account**. Keep the short-lived code private. The terminal equivalent is `rillforge add-device`.
2. On the new device, choose **I have an invitation** and paste the account device code. The new device needs a route to the account server. Owner access requires its private listener.
3. An owner sees **Users** and the global dashboard under **Usage**. A member sees personal usage only. Independent local use has no server administration.

Use a separate OS user for another person. For isolated desktop testing, start the app with CV2_HOME set to a fresh absolute directory. Workspaces are bound to one account. A project pairing code grants only the selected remote controls and cannot sign you into the owner account.
