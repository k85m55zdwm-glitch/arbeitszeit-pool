ARBEITSZEIT & POOL – persönliche Web-App

INHALT
- START/STOP mit Datum und Uhrzeit
- Stempelungen dauerhaft lokal im Browser speichern (localStorage)
- Pausen werden nur abgezogen, wenn sie in der gestempelten Arbeitszeit liegen
- Sollstunden je Wochentag einstellbar
- POOL bis zur eingestellten Grenze (Standard 40 Stunden); Plus darüber wird als Auszahlung vorgemerkt; Minusstunden reduzieren den POOL
- Urlaubskalender, Jahresanspruch plus Vorjahresübertrag
- Monats-/Jahresauswertung, Brutto-/Netto-Stundenlohn, JSON-Sicherung und CSV-Export
- Offline-App-Shell nach erstmaligem Laden (Service Worker)

WICHTIG ZUR NUTZUNG
Eine installierbare PWA benötigt eine HTTPS-Adresse. Diese Dateien müssen auf einen Webhost gelegt werden, z. B. GitHub Pages oder Netlify. Danach die HTTPS-Adresse auf dem iPhone in Safari öffnen und „Teilen“ > „Zum Home-Bildschirm“ wählen. Auf dem iPad genauso.

DATENSPEICHERUNG
Arbeitsdaten werden lokal im Browser auf dem jeweiligen Gerät gespeichert. Sie werden nicht automatisch zwischen iPhone und iPad synchronisiert und sind nicht automatisch in einer Cloud gesichert. Regelmäßig in der App unter „Auswertung“ eine JSON-Sicherung exportieren und sicher ablegen. Browserdaten nicht löschen, bevor eine Sicherung vorhanden ist.

HINWEISE / VOREINSTELLUNGEN
- Sollstunden: Mo–Do 8 h, Fr 6 h, Sa/So 0 h (bitte unter Einstellungen anpassen).
- Vormittagspause Mo–Fr 09:00–09:15 ist aktiv.
- Mittagspause Mo–Do 12:00–12:30 ist standardmäßig deaktiviert und kann aktiviert werden.
- Urlaubsanspruch: 30 Tage plus manuell eingetragener Vorjahresübertrag.
- POOL-Obergrenze: 40 Stunden.
- Urlaub wird als Montag bis Freitag gezählt; Feiertage werden nicht automatisch herausgerechnet.
- Nettoverdienst ist eine einfache Schätzung anhand des eingegebenen Nettostundenlohns, keine Steuer-/Lohnabrechnung.
- Die App ist ein persönliches Hilfsmittel und keine zertifizierte Zeiterfassung.

HINWEIS ZUM POOL
Der POOL wird aus der Tagesdifferenz Ist minus Soll fortgeschrieben. Ein negativer Tag reduziert den vorhandenen POOL. Plusstunden, die den Pool über die Grenze heben, werden zur Auszahlung vorgemerkt.
