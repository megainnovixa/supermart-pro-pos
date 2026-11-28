# SuperMart Pro POS

**Complete POS & supermarket management system for Windows** — fast billing, stock control, purchases, customers, accounts and reports in one professional desktop application. Works fully offline: your data stays on your own computer.

![Version](https://img.shields.io/badge/version-v2.2.0-blue) ![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-lightgrey) ![Offline](https://img.shields.io/badge/works-offline-green)

Built for supermarkets and retail stores in Pakistan: PKR (Rs) amounts, DD-MM-YYYY dates, thermal-receipt friendly billing, and a compact, keyboard-first POS screen designed for busy counters.

---

## Download & Install

➡️ **[Download the latest version from Releases](../../releases/latest)** — one setup file: `SuperMartProPOS-Setup-2.2.0.exe` (also kept in the [`download/`](download/) folder of this repo, with its `.sha256` checksum file).

Run the setup, follow the short wizard, and SuperMart Pro POS is installed with Desktop + Start Menu shortcuts. Uninstall any time from **Windows Settings → Apps**.

**Requirements**

- Windows 10 or 11 (64-bit) — everything else installs automatically. The setup carries the .NET runtime inside it, and if SQL Server Express is not already present it downloads and installs it for you; internet is needed once during setup only in that case.

**Your data is safe:** installs, updates and uninstalls never delete your data. The database lives in SQL Server and settings/license files live in `C:\ProgramData\SuperMartProPOS` — removing the program never removes your shop's data.

**Updating:** open **About → Check for Updates** inside the software. SuperMart checks the Releases here on GitHub, shows you the new version and its notes, then — only when you click — downloads the new installer, verifies it with SHA-256, installs it silently and reopens. Internet is used **only** for updates; everything else runs fully offline.

---

## Screenshots

**Login**

![Login](screenshots/login.png)

**Dashboard**

![Dashboard](screenshots/dashboard.png)

**Point of Sale**

![Point of Sale](screenshots/pos.png)

**Products**

![Products](screenshots/products.png)

**Inventory**

![Inventory](screenshots/inventory.png)

**Reports**

![Reports](screenshots/reports.png)

**About & License**

![About](screenshots/about.png)

---

## Features

- **Point of Sale** — barcode scanning, fast product search (F2), category tiles, hold/resume bills, quantity & price controls, split payments (cash / card / credit), change calculation, thermal receipt printing
- **Products & Inventory** — products, categories, brands, barcodes, and a full stock ledger: every stock-in, sale, return and adjustment is recorded, so stock figures always have a history
- **Purchases & Suppliers** — purchase entries that add stock through the ledger, supplier accounts and balances
- **Customers & Credit** — customer accounts, credit sales, balances and ledger statements
- **Sales & Returns** — complete sales history, returns that restore stock correctly, cancelled-bill protection
- **Accounts & Expenses** — day-to-day expenses, cash book style tracking
- **20 Reports** — sales, profit, stock, purchases, customers, suppliers and more, with print and export
- **Multi-branch** — branch-aware records and permissions
- **Users & Roles (RBAC)** — Administrator / Manager / Cashier roles, enforced inside the software (not just hidden menus), with a full audit log of important actions
- **Backup & Restore** — built-in database backup and restore
- **Security** — BCrypt password hashing, login lockout after repeated failed attempts, idle session lock
- **Offline Licensing** — activation keys are Ed25519 digitally signed and locked to your PC's machine code; keys cannot be forged or moved to another computer
- **Auto-Update** — GitHub Releases based, SHA-256 verified, silent install and relaunch

---

## License & Activation

- **Free 15-day trial** on first run — full features, no card required.
- After the trial, a license key unlocks the software: **Monthly, Yearly or Lifetime** plans.
- Activation is **fully offline**: the activation screen shows your PC's machine code — send it to the owner (support hours below) and you will receive a key made for your PC only.
- An expired license never traps your data: the activation screen still lets an administrator take a full backup and export reports.

---

## Owner & Support

**Owner & Developer: Hassan Chand — Megainnovixa · Mon–Sat, 9am–9pm (PKT)**

Support is available during the hours above. License keys are issued personally by the owner.
