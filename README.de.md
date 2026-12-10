🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX MailGuard Server

### Sperr- und Freigaberegeln für E-Mails auf deinem eigenen Server.

*Domains, Postfächer, Blacklist und Whitelist in einer übersichtlichen Weboberfläche verwalten.* ⚡

![Platform](https://img.shields.io/badge/Platform-PHP_8.2+-0078D6) ![License](https://img.shields.io/badge/License-Test_14_Tage-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de)

---

## 📖 Über GLX MailGuard Server

### 🛡️ Was es ist

GLX MailGuard Server ist eine eigenständige Webanwendung für deinen eigenen Server. Du verwaltest damit die Sicherheitsregeln für deine E-Mail-Domains: welche Absender gesperrt sind, welche immer durchkommen und wer eine Entsperrung beantragt hat. Nextcloud und Node.js brauchst du dafür nicht.

### 📋 Was es kann

Domains, Postfächer und getrennte Mailbereiche liegen an einem Ort. Blacklist und Whitelist gelten wahlweise für ein einzelnes Postfach oder für einen ganzen Bereich, mit Vorrang-Regeln. Listen lassen sich durchsuchen und als CSV oder JSON ein- und ausspielen. Mit der Simulation prüfst du vorher, wie eine Absenderadresse von deinen Regeln behandelt wird.

### ✉️ Entsperranträge

Wer versehentlich gesperrt wurde, kann eine Entsperrung beantragen. Der Antrag wird per E-Mail bestätigt, du prüfst ihn in der Oberfläche und der Antragsteller bekommt Bescheid.

### 🧭 Geführte Installation

Ein Windows-Setup richtet alles über SSH ein, mit vorhandenen PPK- oder OpenSSH-Schlüsseln, optionaler Passphrase und Hilfe an jedem Feld. Alternativ gibt es eine PHP-Webinstallation. Auf Plesk-Servern liest das Programm Domains und Postfächer selbst ein.

### 🎨 Bedienung

Die Oberfläche läuft im Browser am PC und am Handy, auf Deutsch und Englisch, mit zwölf Designs von GLX Neon bis Hell.

### 🧪 Testen und Lizenz

Du kannst GLX MailGuard Server 14 Tage kostenlos testen. Danach schaltest du ihn mit einem Lizenz-Token von glx-tools.de frei.

---

## 📸 Überblick & Screenshots

### 1️⃣ Sicherheitsübersicht mit Regel-Simulation

<p align="center"><img src="screenshots/01-overview.jpg" alt="Sicherheitsübersicht mit Regel-Simulation" width="850"></p>

### 2️⃣ Blacklist für alle Postfächer

<p align="center"><img src="screenshots/02-blacklist.jpg" alt="Blacklist für alle Postfächer" width="850"></p>

### 3️⃣ Serververbindung und erkannte Postfächer (helles Design)

<p align="center"><img src="screenshots/03-server-connection.jpg" alt="Serververbindung und erkannte Postfächer (helles Design)" width="850"></p>

### 4️⃣ Schnittstellen und Postfix-Policy-Tokens

<p align="center"><img src="screenshots/04-interfaces.jpg" alt="Schnittstellen und Postfix-Policy-Tokens" width="850"></p>

### 5️⃣ Sichere Anmeldung

<p align="center"><img src="screenshots/05-login.jpg" alt="Sichere Anmeldung" width="850"></p>

### 6️⃣ Oberfläche auf Englisch

<p align="center"><img src="screenshots/06-overview-english.jpg" alt="Oberfläche auf Englisch" width="850"></p>

---

## ✨ Funktionen

- 📂 Domains, Postfächer und Mailbereiche an einem Ort
- 🚫 Blacklist und Whitelist je Postfach oder Bereich, mit Vorrang
- 🔍 Suche, Import und Export als CSV oder JSON
- 🧪 Regelentscheidung simulieren
- ✉️ Entsperranträge mit E-Mail-Bestätigung
- 🔗 Serververbindung über SSH, Plesk-Abgleich, DNS-Details
- 🧩 Schnittstellen-Tokens für die Postfix-Anbindung
- 🌍 Deutsch und Englisch, 12 Designs

---

## 🧩 Systemanforderungen

- PHP 8.2 oder neuer
- MariaDB 10.6+ oder MySQL 8.0+
- HTTPS
- Für aktives Filtern: eine unterstützte Mailserver-Anbindung (z. B. Postfix auf Plesk) mit passenden Rechten

---

## 🧪 Testzeitraum & Lizenz

14 Tage kostenlos testen, danach Freischaltung mit Lizenz-Token von [glx-tools.de](https://glx-tools.de).

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX MailGuard Server gehört zu diesen GLX Programmgruppen:

**GLX Mail & Spamschutz** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Server](https://github.com/Dreamdancer100/GLX-Mail-Server) – Mailserver für deine externen E-Mail-Konten
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – E-Mail-Programm für Windows mit Kalender und Adressbuch
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – dein eigenes GLX Postfach mit Kalender, Adressbuch und Sicherung
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud-App: eine Sperrliste für alle Mailkonten
- [GLX Spam Guard](https://github.com/Dreamdancer100/GLX-Spam-Guard) – Spamfilter für Windows mit Sperr- und Erlaubt-Listen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud-App, die Nextcloud Mail aktuell hält

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

GLX MailGuard Server ist kommerzielle Software von **Dreamworld GLX Tools**, [glx-tools.de](https://glx-tools.de). Der Quellcode wird nicht veröffentlicht.
