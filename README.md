# Podcast Plus Website

Website für das Podcast-Studio in Langwiesen (Feuerthalen) bei Schaffhausen mit drei Paketen: Aufnahme, Produktion, Rundum.

- `index.html`: responsive Studio-Website mit unverbindlichem Anfrageformular
- `impressum.html`/ `datenschutz.html`: Betreiberin und Hinweise zur Datenbearbeitung
- `robots.txt`, `sitemap.xml`: Suchmaschinen
- `media/`: vorhandene Studioaufnahmen; `fonts/`: lokale Schriftdateien

## Lokal ansehen

`python -m http.server 8765` starten und http://localhost:8765/ öffnen.

## Mailversand

Das Formular verwendet [FormSubmit.co](https://formsubmit.co/documentation) über einen eigenen Endpunkt an die Studio-Adresse (kein Brevo oder LebenPlus). Bei nicht bestätigtem Versand bleiben Angaben als E-Mail-Entwurf erhalten. Keine automatische E-Mail-Weiterleitung nach einem Fehler. Nach erstmaligem echten, klar gekennzeichnetem Test muss die Aktivierungsmail bestätigt und der Eingang einer erfolgreichen Testanfrage geprüft werden. Der Anbieter speichert Einsendungen laut FAQ bis zu 30 Tage. Die rechtlichen Bedingungen, Auftragsbearbeitung und Verarbeitungsorte des Versand- und Hostingdienstes vor der produktiven Freischaltung bestätigen.

## Veröffentlichung

Hauptdomain `https://dein-podcastplus.ch/`. Canonical, Social-Media-Vorschau, strukturierte Daten und Sitemap sind vorbereitet; Hosting und DNS/HTTPS getrennt verifizieren. Preise bleiben auf Anfrage; keine verbindliche Buchung über die Website.
