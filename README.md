# Slowine-Tech Website

Unternehmenswebsite für Slowine-Tech. Gebaut mit HTML, CSS und JavaScript — kein Framework, kein Build-Tool.

## Struktur

```
slowinetech/
├── index.html          # Startseite
├── contact.html        # Kontaktformular
├── slider-demo.html    # Bild-Slider Komponente
├── style.css           # Globale Styles
├── mail.php            # Server-seitiger E-Mail-Versand (PHP)
└── assets/
    ├── images/         # Produktfotos, Hintergrundbilder
    └── logo/           # Logo-Varianten
```

## Lokale Entwicklung

Einfach `index.html` im Browser öffnen — kein Build-Prozess nötig.

Für das Kontaktformular via `mail.php` wird ein PHP-fähiger Webserver benötigt (z. B. XAMPP, MAMP oder ein klassisches Webhosting).

## Kontaktformular

Das Kontaktformular in `contact.html` nutzt [SMTP.js](https://smtpjs.com/). 

**Vor dem Deployment:**
- SMTP-Zugangsdaten in `contact.html` eintragen (`YOUR_EMAIL`, `YOUR_APP_PASSWORD`)
- Für Gmail: [App-Passwort](https://support.google.com/accounts/answer/185833) verwenden, **niemals** das echte Passwort
- Alternativ: `mail.php` für serverseitigen Versand nutzen
