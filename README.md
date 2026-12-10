# Obsidian Credential Manager

[中文文档](./README.zh-CN.md)

> Lightweight credential and link management inside Obsidian — with encryption, backup, recycle bin, and import/export support.

![Obsidian Credential Manager](./assets/demo.png)

## 📖 Introduction

**Obsidian Credential Manager** is a lightweight credential management plugin for Obsidian, designed for storing and organizing daily-use credentials directly inside your vault.

It uses a JSON-based data structure and provides a three-column management interface that allows quick switching between groups, entries, and details. For common scenarios such as website accounts, software logins, and simple key records, this approach is lighter and easier to manage alongside your notes.

## ✨ Features

- 🔐 **Encrypted storage** – Supports local encryption of the entire credential vault. Unlock method and re-verification timing are configurable.
- 🗂️ **Multiple credential types** – Manage logins, app registrations, API tokens, database credentials, certificates, SSH keys, cloud credentials, webhooks, personal IDs, payment cards, and generic secrets.
- 📂 **Group management** – Create custom groups (default, website keys, personal profiles, etc.) for easy classification.
- 🔍 **Quick search** – Real-time search by title, credential metadata, link, note, or group name.
- 💾 **Backup & restore** – Export all data as a one-click JSON snapshot and restore anytime.
- 📝 **Auto-export to Markdown** – Automatically sync and export the complete credential vault to a specified Markdown file, convenient for read-only access, review, or integration into your note-taking workflow.
- 📤 **Import / Export** – Supports Markdown / JSON formats for migration or collaboration with other tools.

> [!WARNING]
> Markdown exports are not encrypted. They contain every exported credential field in plaintext, including passwords, tokens, private keys, personal IDs, and payment-card details. Store and sync these files accordingly; use encrypted library export when plaintext is not acceptable.
- 🗑️ **Recycle bin** – Deleted entries are temporarily stored in the recycle bin and can be restored or permanently removed.

## 🚀 Installation

### Manual installation (BRAT)

1. Install the [BRAT](https://github.com/TfTHacker/obsidian-brat) plugin.
2. Add `https://github.com/pinei/obsidian-credential-manager` in BRAT settings.
3. Enable the plugin.

### Local manual installation

- Download the latest `main.js`, `manifest.json`, and `styles.css` into your vault's `.obsidian/plugins/obsidian-credential-manager/` folder.
- Restart Obsidian and enable the plugin.

## 🔒 Security Notes

- This plugin **does not** transmit any data over the network; all information remains within your local Obsidian Vault.
- The current encryption implementation is based on the browser's native Web Crypto API: **PBKDF2 with SHA-256** is used to derive a key from the user-supplied encryption password, with **250,000** iterations; the actual data is encrypted using **AES-GCM 256-bit**, with a unique `salt` and `iv` generated for each encryption operation.
- When encryption is enabled, the plugin encrypts the entire credential vault (`data.json`) for storage; password verification is performed via a separate verifier ciphertext, without storing the plaintext password in a reversible form.
- Credential data is stored by default under `.credential/`; this plugin does not read the former `.password/` storage folder. This allows the credential manager and the legacy password manager to coexist in the same vault.
- If you use Git to sync your vault, make sure `.gitignore` excludes any encryption key files (if present), or be aware that the ciphertext inside the JSON files will be committed.

> If you need more comprehensive professional credential management capabilities, this plugin is better suited as a lightweight recording tool rather than a full replacement for dedicated credential managers.

## 📝 Development & Contribution

- Repository: [https://github.com/pinei/obsidian-credential-manager](https://github.com/pinei/obsidian-credential-manager)
- Issues, PRs, and suggestions are welcome.
- Local development:

```bash
git clone https://github.com/pinei/obsidian-credential-manager.git
npm install
npm run dev
```

The production bundle is generated at `main.js`. Obsidian release files are `main.js`, `manifest.json`, and `styles.css`.

## 👏 Acknowledgments

Developed by:
- [PandaNocturne](https://github.com/PandaNocturne)
- [Pinei](https://github.com/pinei)

## 📄 License

[MIT](LICENSE)