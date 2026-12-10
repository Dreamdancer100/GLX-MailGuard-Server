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

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

### 🧭 Welches der vier Programme ist für dich?

GLX Spam Guard, GLX MailGuard Server, GLX Mail Guard und GLX Mail Reload bilden zusammen den GLX Spamschutz. Jedes läuft an einer anderen Stelle:

| Programm | Läuft auf | Gedacht für | Kurz gesagt |
|---|---|---|---|
| 💠 **GLX Spam Guard** | Windows-PC (Windows 10 oder 11, 64 Bit) | Wer seinen eigenen Mailserver (Plesk oder Linux mit Postfix) bequem vom Windows-PC aus pflegen will | Sperrt Absender per SSH direkt auf dem Mailserver, räumt Postfächer auf, holt den Mail-Security-Bericht |
| 🖥️ **GLX MailGuard Server** | Eigener Mailserver (Linux mit Plesk und Postfix, PHP 8.2, MariaDB) | Wer einen eigenen Mailserver betreibt, auch mit Kunden-Domains, und alles als Web-App im Browser verwalten will (GLX Browser, Chrome, Edge, Firefox oder Safari, auch am Handy) | Blacklist und Whitelist des Servers, Domains und Postfächer aus Plesk, Regeln, Entsperranträge, Spam-Check und Bericht |
| ☁️ **GLX Mail Guard** | Nextcloud 30 bis 34 mit der App Nextcloud Mail | Wer in Nextcloud Mail Konten bei Gmail, web.de, GMX oder anderen Anbietern abruft | Eine Sperrliste für alle Konten, Mails gesperrter Absender wandern in den Papierkorb |
| 🔄 **GLX Mail Reload** | Nextcloud 31 bis 34 mit der App Nextcloud Mail | Alle, die Nextcloud Mail benutzen | Zeigt neue Mails ohne Neuladen der Seite und kopiert die Absender-Domain per Rechtsklick |

### 🔗 So spielen die vier zusammen

- 💠 ⇄ ☁️ **Spam Guard und Mail Guard** gleichen ihre Sperrlisten in beide Richtungen ab. Was in einem gesperrt oder freigegeben wird, steht danach auch im anderen.
- 💠 ⇄ 🖥️ **Spam Guard und MailGuard Server** arbeiten mit derselben Sperrliste auf dem Mailserver. Seit MailGuard Server 0.2.6 verbindet sich der Spam Guard auch direkt mit ihm: Adresse eintragen, mit dem MailGuard-Konto anmelden, Zugriff erlauben, ein Token ist nicht nötig.
- ☁️ ➜ 🖥️ **Mail Guard** sperrt Domains auf Wunsch per SSH auch auf dem Mailserver. Dafür nutzt er das Serverskript `spam-blacklist`, das mit dem Spam Guard kommt. Eine Sperrliste aus der Nextcloud (TXT) lässt sich im MailGuard Server importieren.
- 🔄 ➜ 💠 **Mail Reload** legt per Rechtsklick in Nextcloud Mail die Absender-Domain (`@beispiel.de`) oder die ganze Adresse in die Zwischenablage. Im Spam Guard sperrst du sie dann mit „Aus Zwischenablage sperren“.
- ✉️ **GLX Mail** (Windows und macOS): Ein Rechtsklick im Spam-Ordner setzt den Absender auf die Server-Blacklist. Das landet im Mail Guard und im MailGuard Server.

### 🗂️ 10 Seiten in der Web-App

| Seite | Was du dort machst |
|---|---|
| ℹ️ **Übersicht** | Die Lage auf einen Blick, mit „Regelentscheidung simulieren“ (Domain, Postfach, Absender eingeben und prüfen) |
| 🚫 **Blacklist** | Gesperrte Domains und Adressen des Mailservers, dieselbe Liste wie in GLX Spam Guard |
| ✅ **Whitelist** | Freigegebene IP-Adressen des Mailservers |
| 📬 **Domains & Postfächer** | Alles aus Plesk, jede Domain zugeklappt mit Zahl der Postfächer, Suche, „Alle aufklappen“ / „Alle zuklappen“, Schalter „Spam-Check an/aus“ |
| 📂 **Listen & Regeln** | Eigene Regeln von MailGuard je Postfach oder je Mailgruppe |
| ✉️ **Entsperranträge** | Anträge von Absendern, die entsperrt werden wollen |
| 📄 **Bericht** | Mail-Security-Bericht und Server-Schlüssel |
| 🔗 **Serververbindung** | Verbindung zum Mailserver, Programme & Schnittstellen |
| ⚙️ **Einstellungen** | Lizenz, Updates, Benutzer, Design, Deinstallation |
| 🕒 **Protokoll** | Wer hat wann was geändert |

Kundenkonten sehen nur Übersicht, Listen & Regeln und Einstellungen, und dort nur ihre eigenen Postfächer.

### 🚫 Blacklist, Whitelist und Regeln

- 📋 **Die Listen des Servers:** genau die Einträge, die dein Mailserver auswertet, mit Datum und Vermerk. Sperren, freigeben, suchen und mehrere Einträge auf einmal entfernen.
- 🧱 **Abweisung schon beim Empfang:** über den Absender und die Absenderzeile (From), auch für einzelne Adressen und Unterdomains. MailGuard richtet das auf dem Mailserver selbst ein und repariert es, wenn Plesk die Einstellung zurücksetzt.
- 🛡️ **Geschützte Anbieter:** 49 große Mailanbieter (z. B. gmail.com, gmx.de, web.de, t-online.de, outlook.com, icloud.com, posteo.de, proton.me) lassen sich nur als einzelne Adresse sperren, nie als ganze Domain. Eigene Domains sind geschützt.
- 🗂️ **Mailgruppen:** Domains und Postfächer liegen in Bereichen der Art Privat, Kunden oder Weitere.
- ⚖️ **Regeln mit Vorrang:** Blacklist- oder Whitelist-Regel für ein einzelnes Postfach oder bereichsweit, Vorrang von 0 bis 1000. Bei gleichem Vorrang gewinnt die persönliche Regel, dann die genaue Adresse, dann die Whitelist.
- 🧪 **Simulation:** zeigt vorher, wie eine Absenderadresse von deinen Regeln behandelt wird.
- 💾 **Listensicherung:** Export und Import als TXT (auch die Sperrliste aus GLX Mail Guard in der Nextcloud), JSON oder CSV bis 2 MB. Die Vorschau zeigt gültige, ungültige und doppelte Einträge vor der Übernahme, bestehende Regeln bleiben erhalten.

### ✉️ Entsperranträge

Wer versehentlich gesperrt wurde, stellt einen Antrag mit Name, Adresse und Grund. Der Antrag wird per E-Mail bestätigt und durchläuft die Stufen **Bestätigung ausstehend → Bestätigt → Genehmigt** oder **Abgelehnt**.

### 🧹 Spam-Check direkt in den Postfächern

Jede Stunde und auf Knopfdruck („Postfächer jetzt durchsuchen“) durchsucht MailGuard die eingeschalteten Postfächer auf dem Server, ganz ohne Passwort. Mails von gesperrten Absendern wandern in den Papierkorb des Postfachs, gelöscht wird nichts.

### 📊 Der Mail-Security-Bericht

MailGuard erstellt den Bericht selbst per SSH, auf dem Server wird dafür nichts zusätzlich installiert.

| Teil des Berichts | Was du siehst |
|---|---|
| 📈 Kacheln | Angenommene, abgewiesene und als Spam erkannte Mails, dazu „Geblockt“ |
| 🌐 Top-Domains heute | Die häufigsten Absender-Domains mit Anzahl |
| ⛔ Letzte Blockierungen | Domain, Anzahl und Uhrzeit |
| 🧪 SpamAssassin | Als Spam erkannte Mails |
| 🦠 ClamAV | Gefundene Viren und das Alter der Virensignaturen |
| 🚫 Blacklist | Die Sperrliste und ihre Treffer |
| 🔏 DNS | SPF, DKIM und DMARC je Domain und Subdomain, mit Zahl der Postfächer und Hinweisen, was fehlt |
| 📨 DMARC-Reports | Die Auswertungen aus dem DMARC-Postfach |
| ⚙️ Dienste | Zustand von Postfix, Dovecot, SpamAssassin und ClamAV |

Auf Wunsch kommt er jeden Tag zur eingestellten Uhrzeit per Mail. Zusätzlich lassen sich bis zu 60 weitere Domains, der DKIM-Selektor und das DMARC-Postfach einstellen.

### 👥 Benutzer und Anmeldung

- 👤 Zwei Rollen: **Administrator** und **Kunde**. Kundenkonten anlegen, Postfächer zuordnen, Inhaber ändern, Zugang aktiv schalten oder sperren.
- 🔒 Passwörter mit 14 bis 72 Zeichen, Augen-Symbol an jedem Passwortfeld, „Passwort vergessen?“ mit Link per Mail.
- 🎨 Sprache (Deutsch oder Englisch) und Design merkt sich MailGuard je Benutzer.

### 🔌 Schnittstellen

- 🧩 **Postfix-Policy-Tokens:** Der Mailserver fragt MailGuard bei jeder Mail nach der Regelentscheidung. Postfächer mit „Spam-Check aus“ bleiben unberührt.
- 🔗 **Programme verbinden:** GLX Mail für Windows und macOS und GLX Spam Guard verbinden sich direkt. Unter „Programme & Schnittstellen“ stehen die Adresse zum Eintragen und alle verbundenen Programme, „Verbindung trennen“ meldet eines ab.

### 🧭 Einrichtung und Pflege

- 🪟 **Windows-Assistent:** verbindet sich per SSH-Schlüssel (PPK oder OpenSSH, optional mit Passphrase) und legt die Subdomain in Plesk an, holt ein kostenloses HTTPS-Zertifikat von Let's Encrypt, legt die Datenbank an, lädt das Programm hoch und trägt den eingeschränkten Schlüssel für Bericht und Listen ein.
- 🌐 **Webinstallation** in PHP als Alternative.
- 📦 **Ein Paket:** eine ZIP mit Windows-Assistent, Webinstallation, Mailserver-Anbindung und Installationsanleitung als RTF auf Deutsch und Englisch.
- ⬇️ **Updates** signiert und geprüft mit einem Klick in der App. Deinstallation über Einstellungen › Deinstallation.

### 🎨 Bedienung

- 🖥️ Läuft im Browser, am PC und am Handy: im GLX Browser, Chrome, Edge, Firefox oder Safari.
- 🧰 Kopfleiste mit farbigen Symbolen, Knopfleiste (Sperren, Freigeben, Bericht, Entsperranträge, Neu laden, Hilfe, Einstellungen), Menü links, Rückfragen als GLX-Pop-up.
- 🎨 12 Designs: GLX Neon, Dunkel, Hell, Schwarz, Ozean, Wald, Abendrot, Rubin, Sand, Lavendel, Silbermuschel und Hoher Kontrast.
- 🌍 Deutsch und Englisch, eingebaute Hilfe.
- 🧪 14 Tage alle Funktionen kostenlos, danach Freischaltung mit GLX-Token.
<!-- glx-inhalt:end -->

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
