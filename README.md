SecureVault (Electron)

A cross-platform Electron desktop app that looks like a scientific calculator but unlocks a hidden encrypted vault after entering a secret PIN and master password.

Run

1) Install Node.js 18+.
2) In this folder, install deps:

```bash
npm install
```

3) Start the app:

```bash
npm start
```

- Default PIN: `0000` (type on the calculator and press `=`).
- On first unlock, you will be asked to set the master password.

Features

- Calculator disguise UI.
- Hidden unlock via PIN, then master password.
- AES-256-GCM encryption with PBKDF2-SHA256 key derivation.
- Vault stored under Electron `userData` directory.
- Add files, export decrypted, delete, change password.
- Auto-locks after 5 minutes idle or when window closes.

Security Notes

- Password never stored in plain text; only `{hash,salt,iterations}` are stored in `vault.db.json`.
- Encrypted file payloads and metadata are stored in the `vault_files/` directory beneath `userData`.

Building

This minimal setup runs in dev mode via `npm start`. Packaging for distribution can be added later with `electron-builder`.


