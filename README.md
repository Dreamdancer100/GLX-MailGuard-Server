🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX MailGuard Server

### Email block and allow rules on your own server.

*Manage domains, mailboxes, blacklist and whitelist in a clear web interface.* ⚡

![Platform](https://img.shields.io/badge/Platform-PHP_8.2+-0078D6) ![License](https://img.shields.io/badge/License-14_day_trial-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Shop and licences: [glx-tools.de](https://glx-tools.de)

---

## 📖 About GLX MailGuard Server

### 🛡️ What it is

GLX MailGuard Server is a standalone web application for your own server. It manages the security rules of your email domains: which senders are blocked, which always get through and who has asked to be unblocked. No Nextcloud and no Node.js required.

### 📋 What it does

Domains, mailboxes and separate mail areas live in one place. Blacklist and whitelist apply to a single mailbox or a whole area, with rule priorities. Lists can be searched, imported and exported as CSV or JSON. The simulator shows in advance how your rules treat a sender address.

### ✉️ Unblock requests

Anyone blocked by mistake can request to be unblocked. The request is confirmed by email, you review it in the interface and the applicant is notified.

### 🧭 Guided installation

A Windows setup installs everything over SSH, with existing PPK or OpenSSH keys, an optional passphrase and help for every field. A PHP web installer is available as well. On Plesk servers the program reads domains and mailboxes by itself.

### 🎨 Look and feel

The interface runs in the browser on PC and phone, in German and English, with twelve designs from GLX Neon to Light.

### 🧪 Trial and licence

Try GLX MailGuard Server free for 14 days, then activate it with a licence token from glx-tools.de.

---

## 📸 Overview & Screenshots

### 1️⃣ Security overview with rule simulation

<p align="center"><img src="screenshots/01-overview.jpg" alt="Security overview with rule simulation" width="850"></p>

### 2️⃣ Blacklist for all mailboxes

<p align="center"><img src="screenshots/02-blacklist.jpg" alt="Blacklist for all mailboxes" width="850"></p>

### 3️⃣ Server connection and detected mailboxes (light design)

<p align="center"><img src="screenshots/03-server-connection.jpg" alt="Server connection and detected mailboxes (light design)" width="850"></p>

### 4️⃣ Interfaces and Postfix policy tokens

<p align="center"><img src="screenshots/04-interfaces.jpg" alt="Interfaces and Postfix policy tokens" width="850"></p>

### 5️⃣ Secure sign-in

<p align="center"><img src="screenshots/05-login.jpg" alt="Secure sign-in" width="850"></p>

### 6️⃣ Interface in English

<p align="center"><img src="screenshots/06-overview-english.jpg" alt="Interface in English" width="850"></p>

---

## ✨ Features

- 📂 Domains, mailboxes and mail areas in one place
- 🚫 Blacklist and whitelist per mailbox or area, with priorities
- 🔍 Search, import and export as CSV or JSON
- 🧪 Simulate a rule decision
- ✉️ Unblock requests with email confirmation
- 🔗 Server connection over SSH, Plesk sync, DNS details
- 🧩 Interface tokens for the Postfix connection
- 🌍 German and English, 12 designs

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🧭 Which of the four programs is right for you?

GLX Spam Guard, GLX MailGuard Server, GLX Mail Guard and GLX Mail Reload together make up the GLX spam protection. Each one runs in a different place:

| Program | Runs on | Made for | In short |
|---|---|---|---|
| 💠 **GLX Spam Guard** | Windows PC (Windows 10 or 11, 64-bit) | Anyone who wants to manage their own mail server (Plesk or Linux with Postfix) comfortably from a Windows PC | Blocks senders directly on the mail server via SSH, cleans up mailboxes, fetches the mail security report |
| 🖥️ **GLX MailGuard Server** | Your own mail server (Linux with Plesk and Postfix, PHP 8.2, MariaDB) | Anyone running their own mail server, also with customer domains, who wants to manage everything as a web app in the browser (GLX Browser, Chrome, Edge, Firefox or Safari, also on the phone) | Server blacklist and whitelist, domains and mailboxes from Plesk, rules, unblock requests, spam check and report |
| ☁️ **GLX Mail Guard** | Nextcloud 30 to 34 with the Nextcloud Mail app | Anyone who fetches accounts from Gmail, web.de, GMX or other providers in Nextcloud Mail | One block list for all accounts, mail from blocked senders goes to the trash |
| 🔄 **GLX Mail Reload** | Nextcloud 31 to 34 with the Nextcloud Mail app | Everyone using Nextcloud Mail | Shows new mail without reloading the page and copies the sender domain with a right-click |

### 🔗 How the four work together

- 💠 ⇄ ☁️ **Spam Guard and Mail Guard** sync their block lists in both directions. Whatever is blocked or released in one then shows up in the other.
- 💠 ⇄ 🖥️ **Spam Guard and MailGuard Server** work with the same block list on the mail server. Since MailGuard Server 0.2.6, Spam Guard can also connect to it directly: enter the address, sign in with the MailGuard account, allow access, no token needed.
- ☁️ ➜ 🖥️ **Mail Guard** can also block domains on the mail server via SSH. It uses the server script `spam-blacklist` that comes with Spam Guard. A block list from Nextcloud (TXT) can be imported into MailGuard Server.
- 🔄 ➜ 💠 **Mail Reload** puts the sender domain (`@example.com`) or the full address on the clipboard with a right-click in Nextcloud Mail. In Spam Guard you then block it with “Block from clipboard”.
- ✉️ **GLX Mail** (Windows and macOS): a right-click in the spam folder puts the sender on the server blacklist. It lands in Mail Guard and in MailGuard Server.

### 🗂️ 10 pages in the web app

| Page | What you do there |
|---|---|
| ℹ️ **Overview** | The status at a glance, with “Simulate rule decision” (enter domain, mailbox, sender and check) |
| 🚫 **Blacklist** | Blocked domains and addresses of the mail server, the same list as in GLX Spam Guard |
| ✅ **Whitelist** | Allowed IP addresses of the mail server |
| 📬 **Domains & mailboxes** | Everything from Plesk, each domain collapsed with its number of mailboxes, search, “Expand all” / “Collapse all”, “spam check on/off” switch |
| 📂 **Lists & rules** | MailGuard's own rules per mailbox or per mail group |
| ✉️ **Unblock requests** | Requests from senders who want to be unblocked |
| 📄 **Report** | Mail security report and server key |
| 🔗 **Server connection** | Connection to the mail server, programs & interfaces |
| ⚙️ **Settings** | Licence, updates, users, theme, uninstall |
| 🕒 **Audit log** | Who changed what and when |

Customer accounts only see Overview, Lists & rules and Settings, and there only their own mailboxes.

### 🚫 Blacklist, whitelist and rules

- 📋 **The server's lists:** exactly the entries your mail server evaluates, with date and note. Block, unblock, search and remove several entries at once.
- 🧱 **Rejected right at receipt:** by sender and by the From line, also for single addresses and subdomains. MailGuard sets this up on the mail server itself and repairs it if Plesk resets the setting.
- 🛡️ **Protected providers:** 49 large mail providers (e.g. gmail.com, gmx.de, web.de, t-online.de, outlook.com, icloud.com, posteo.de, proton.me) can only be blocked as a single address, never as a whole domain. Your own domains are protected.
- 🗂️ **Mail groups:** domains and mailboxes sit in areas of the type Private, Customers or Other.
- ⚖️ **Rules with priority:** blacklist or whitelist rule for a single mailbox or for the whole area, priority from 0 to 1000. At equal priority the personal rule wins, then the exact address, then the whitelist.
- 🧪 **Simulation:** shows beforehand how a sender address is treated by your rules.
- 💾 **List backup:** export and import as TXT (including the block list from GLX Mail Guard in Nextcloud), JSON or CSV up to 2 MB. The preview shows valid, invalid and duplicate entries before importing, existing rules are kept.

### ✉️ Unblock requests

Anyone blocked by mistake submits a request with name, address and reason. The request is confirmed by email and goes through the stages **Confirmation pending → Confirmed → Approved** or **Rejected**.

### 🧹 Spam check right in the mailboxes

Every hour and at the push of a button (“Search mailboxes now”) MailGuard searches the enabled mailboxes on the server, without any password. Mails from blocked senders go to the mailbox's trash, nothing is deleted.

### 📊 The mail security report

MailGuard creates the report itself via SSH, nothing extra is installed on the server for it.

| Part of the report | What you see |
|---|---|
| 📈 Tiles | Accepted, rejected and spam-flagged mails, plus “Blocked” |
| 🌐 Top domains today | The most frequent sender domains with count |
| ⛔ Latest blocks | Domain, count and time |
| 🧪 SpamAssassin | Mails detected as spam |
| 🦠 ClamAV | Viruses found and the age of the virus signatures |
| 🚫 Blacklist | The block list and its hits |
| 🔏 DNS | SPF, DKIM and DMARC per domain and subdomain, with number of mailboxes and hints on what is missing |
| 📨 DMARC reports | The reports from the DMARC mailbox |
| ⚙️ Services | State of Postfix, Dovecot, SpamAssassin and ClamAV |

If you like, it arrives by mail every day at the set time. You can also add up to 60 more domains, the DKIM selector and the DMARC mailbox.

### 👥 Users and sign-in

- 👤 Two roles: **Administrator** and **Customer**. Create customer accounts, assign mailboxes, change owners, set access active or locked.
- 🔒 Passwords with 14 to 72 characters, eye icon on every password field, “Forgot password?” with a link by mail.
- 🎨 MailGuard remembers language (German or English) and theme per user.

### 🔌 Interfaces

- 🧩 **Postfix policy tokens:** the mail server asks MailGuard for the rule decision for every mail. Mailboxes set to “spam check off” are left alone.
- 🔗 **Connect programs:** GLX Mail for Windows and macOS and GLX Spam Guard connect directly. Under “Programs & interfaces” you find the address to enter and all connected programs; “Disconnect” signs one off.

### 🧭 Setup and upkeep

- 🪟 **Windows wizard:** connects with an SSH key (PPK or OpenSSH, optional passphrase), creates the subdomain in Plesk, fetches a free HTTPS certificate from Let's Encrypt, creates the database, uploads the program and adds the restricted key for report and lists.
- 🌐 **Web installation** in PHP as an alternative.
- 📦 **One package:** a ZIP with Windows wizard, web installation, mail server connector and installation guide as RTF in German and English.
- ⬇️ **Updates** signed and verified with one click in the app. Uninstall via Settings › Uninstall.

### 🎨 Handling

- 🖥️ Runs in the browser, on PC and phone: in GLX Browser, Chrome, Edge, Firefox or Safari.
- 🧰 Header bar with coloured icons, button bar (Block, Unblock, Report, Unblock requests, Reload, Help, Settings), menu on the left, confirmations as GLX pop-ups.
- 🎨 12 themes: GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silver Shell and High contrast.
- 🌍 German and English, built-in help.
- 🧪 All functions free for 14 days, then activation with a GLX token.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- PHP 8.2 or newer
- MariaDB 10.6+ or MySQL 8.0+
- HTTPS
- For active filtering: a supported mail-server connection (e.g. Postfix on Plesk) with sufficient permissions

---

## 🧪 Trial & Licence

Free for 14 days, then activation with a licence token from [glx-tools.de](https://glx-tools.de).

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX MailGuard Server belongs to these GLX program groups:

**GLX Mail & spam protection** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Server](https://github.com/Dreamdancer100/GLX-Mail-Server) – high-end mail server for your external mail accounts
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – mail client for Windows with calendar and address book
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – your own GLX mailbox with calendar, address book and backup
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud app: one block list for all mail accounts
- [GLX Spam Guard](https://github.com/Dreamdancer100/GLX-Spam-Guard) – spam filter for Windows with block and allow lists
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Licence

GLX MailGuard Server is commercial software by **Dreamworld GLX Tools**, [glx-tools.de](https://glx-tools.de). The source code is not published.
