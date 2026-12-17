Unofficial fork build of Proton Pass CLI 2.8.1 with two features added. Not affiliated with or supported by Proton.

- **Alias mailboxes**: `item alias create --mailbox` (repeatable), `item alias update --mailbox`, mailboxes in `item view` and `--field mailboxes`.
- **Alias contacts (reverse aliases)**: `item alias contact create|list|delete|block|allow`. `create --contact <EMAIL> --output json` returns `reverse_alias_address`, the address to send to so the contact receives your email from the alias. It is idempotent (`"existed": true` for an existing contact).

Built from the `next-2.8.1` branch (upstream 2.8.1 `cf3395e` + `feat/alias-mailboxes-2.8.1` + `feat/alias-contacts-2.8.1`). Binaries: Linux x86_64, Linux arm64 and macOS arm64 (the macOS binary is added a little later; it is not notarized). Checksums are in `SHA256SUMS` and the per-binary `.sha256` files.

**Install under the separate name `pass-cli-fork`**, next to stock `pass-cli`, and never overwrite stock pass-cli. See [FORK.md](https://github.com/jrokeach/pass-cli/blob/next-2.8.1/FORK.md).

> **Never run `pass-cli-fork update`.** It downloads the official release and replaces the running binary with stock pass-cli, silently removing the fork features. Run the fork with `PROTON_PASS_NO_UPDATE_CHECK=1` (the wrapper in FORK.md does).

**Sessions:** this build has the same session code, session directory (`PROTON_PASS_SESSION_DIR`), keyring entries and app version (2.8.1) as stock 2.8.1; the fork features don't touch session code. A session from stock 2.8.1 should be reused as is. A session from an older build (stock 2.5.1 or 2.7.0, `v2.5.1-mailbox.1`, `v2.5.1-next`, `v2.7.0-next`) is reused exactly as stock 2.8.1 would reuse it. Not verified against a live account. Back up the session directory first (see FORK.md).
