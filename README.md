# Autostrom (LadeCheck)

Kleines, komplett lokal im Browser laufendes WebTool zur Analyse von E-Auto-Ladevorgängen und zum Tarifvergleich.

## Funktionen

- **PDF-Rechnungsimport (100 % lokal):** PDF-Rechnungen (sowie CSV oder kopierten Rechnungstext) direkt im Browser auslesen — es werden keine Daten an Server übertragen.
- **Visualisierung:** Aufschlüsselung nach Ladeanbieter (MSP), Ladesäulenbetreiber (CPO), monatlichem Verlauf (AC vs. DC) und häufigsten Ladestandorten.
- **Anbieter & Tarife:** Aktuelle Ladeanbieter inkl. Grundgebühr, Freimenge, Eigennetz-/Roaming-Preisen, Ionity-Sonderpreis und Blockiergebühr hinterlegen und beliebige Vergleichstarife hinzufügen.
- **Was-wäre-wenn Vergleich:** Vergleicht deine realen Ladevorgänge gegen alle Einzeltarife sowie den **optimalen 2-Anbieter-Mix**, inkl. 12-Monats-Hochrechnung und Eigennetz-Simulationsregler.
- **Lokale Speicherung & Backup:** Automatische Speicherung im `localStorage`, plus JSON-Backup und CSV-Export.

## Nutzung

Einfach über GitHub Pages öffnen: `https://dkf2010.github.io/Autostrom/` — oder `index.html` direkt lokal im Browser öffnen.
