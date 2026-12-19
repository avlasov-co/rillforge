# Privacy in Rillforge 0.2.1

## Local use

Local workspaces do not require a Rillforge account. Conversations, attachments, project state and usage counters can persist on your computer. Keep your OS account and backups secure. Your chosen model endpoint receives prompts, context and tool results. Check its operator's privacy policy before sharing sensitive work.

Browser automation can submit forms and reach network resources. Visual processing runs on the host. Extracted window text can enter model context and conversation history. A visual approval can send a window preview to a paired device with explicit automation permission. Keep sensitive windows closed.

## Optional connections

* Shared servers can see inference requests and model output. An administrator can see usage totals, cache and error counters, account labels, device names, model grants and administrative activity. The operator controls retention. Per-user usage reports expose only the authenticated user's token totals. The service uses counters for reporting and limits.
* Pairing shares project data according to the grant you choose. Protect pairing codes, invitations and device keys as credentials. The receiving endpoint can observe connection metadata such as an IP address.
* One-time diagnostics are optional and off by default. Local desktop users can preview a report before sending it to the server named by a diagnostics code. It includes UTC date, a daily pseudonymous identifier and token, cache, error and request counts. The report excludes prompts, model output, file paths and API keys. Only the current UTC day's reports are displayed. The previous day's file is replaced when the next report arrives. This mechanism does not promise network anonymity.
* Enabling automatic desktop update checks contacts GitHub on launch at most once a day. Manual updates, visiting this repository and downloading releases also expose ordinary request metadata to GitHub.

To end access, remove device pairings and ask the server operator to revoke the account or remove server records. Uninstalling an app can leave credentials, configuration and history on disk. Never post credentials or sensitive logs in public issues.

## Signing out

The account server stores a digest of the reusable sign-in key. A new key invalidates the previous key. Sign-out clears this client’s active credentials. Account workspaces, model credentials and saved pairings can remain on the device so you can return to them. Logging out does not delete server records or erase local files.
