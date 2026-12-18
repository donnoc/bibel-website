# bibel-website

Website der App „Vers & Verstand: Bibel lesen“: Hilfe und Kontakt, Datenschutzerklärung. Reines HTML und CSS, ohne Cookies, Skripte oder fremde Schriften. Veröffentlicht über GitHub Pages unter **https://vers-und-verstand.systemsart.de** (Datei `CNAME`).

Feste Adressen (stehen im App Store und in der App, `Data/AppLinks.swift` in `../bibel-ios`):
- Hilfe und Kontakt (Support-URL): https://vers-und-verstand.systemsart.de/
- Datenschutz: https://vers-und-verstand.systemsart.de/datenschutz/

**Diese Adressen nie umbenennen.** Ändert sich etwas am Datenschutz der App, Seite und `PrivacyView` der App gemeinsam anpassen.

```
index.html               Hilfe und Kontakt (Support-URL im App Store)
datenschutz/index.html   Datenschutzerklärung (Datenschutz-URL im App Store und in der App)
style.css                Aussehen (hell und dunkel)
icon.png                 App-Symbol
favicon.ico, icon-192.png  Icon im Browser-Tab (aus dem App-Icon, abgerundet)
apple-touch-icon.png     Icon für den Homebildschirm (180 × 180, quadratisch)
CNAME                    eigene Domain für GitHub Pages
.nojekyll                Dateien unverändert ausliefern
```

Entstanden am 18.12.2026 aus dem Ordner `vers-und-verstand/` des früheren Repositorys `systemsart-website` (gemeinsame Website aller Apps, nie veröffentlicht, am selben Tag gelöscht). Grund: GitHub Pages erlaubt nur eine eigene Domain pro Repository, und die App soll eine eigene Adresse ohne Weiterleitung haben.

## Einmal einrichten

1. Auf GitHub ein **öffentliches**, leeres Repository `bibel-website` anlegen (Pages ist für öffentliche Repositories kostenlos).
2. Hochladen:
   ```
   git remote add origin https://github.com/<konto>/bibel-website.git
   git push -u origin main
   ```
3. Im Repository **Settings › Pages**: *Source* „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Unter **Custom domain** `vers-und-verstand.systemsart.de` eintragen und speichern.
5. Bei IONOS unter **Domains & SSL › systemsart.de › DNS**: Typ **CNAME**, Hostname `vers-und-verstand`, Ziel `<konto>.github.io`. MX-Einträge für die E-Mail **nicht** anfassen.
6. Sobald GitHub die Domain erkennt (Minuten bis Stunden): **Enforce HTTPS** anhaken.
7. Empfohlen: im GitHub-Profil unter **Settings › Pages › Add a domain** `systemsart.de` verifizieren (TXT-Eintrag bei IONOS), damit niemand sonst die Domain für eine Seite nutzen kann.

Zieht das Repository später zu einem anderen Konto oder einer Organisation um (Settings › Transfer), nur das CNAME-Ziel bei IONOS ändern. Die Adressen bleiben gleich.

## Lokal ansehen

```
python3 -m http.server 8765
```
dann http://127.0.0.1:8765/ öffnen.
