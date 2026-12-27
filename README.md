# Autostrom (LadeCheck)

Kleines, komplett lokal im Browser laufendes WebTool zur Analyse von E-Auto-Ladevorgängen und zum Tarifvergleich.

**Live-App (GitHub Pages):** https://dkf2010.github.io/Autostrom/

## Funktionen

- **PDF-Rechnungsimport (100 % lokal):** PDF-Rechnungen (sowie CSV oder kopierten Rechnungstext) direkt im Browser auslesen — es werden keine Daten an Server übertragen.
- **Visualisierung:** Aufschlüsselung nach Ladeanbieter (MSP), Ladesäulenbetreiber (CPO), monatlichem Verlauf (AC vs. DC) und häufigsten Ladestandorten.
- **Anbieter & Tarife:** Aktuelle Ladeanbieter inkl. Grundgebühr, Freimenge, Eigennetz-/Roaming-Preisen, Ionity-Sonderpreis und Blockiergebühr hinterlegen und beliebige Vergleichstarife hinzufügen.
- **Was-wäre-wenn Vergleich:** Vergleicht deine realen Ladevorgänge gegen alle Einzeltarife sowie den **optimalen 2-Anbieter-Mix**, inkl. 12-Monats-Hochrechnung und Eigennetz-Simulationsregler.
- **Lokale Speicherung & Backup:** Automatische Speicherung im `localStorage`, plus JSON-Backup und CSV-Export.

## Unterstützte Ladeanbieter & Rechnungsformate

Alle Rechnungen werden vor dem Speichern in einer **editierbaren Vorschau** angezeigt, sodass einzelne Werte jederzeit kontrolliert oder angepasst werden können.

| Kategorie | Unterstützte Anbieter | Unterstütztes Format / Hinweise |
| :--- | :--- | :--- |
| **Spezial-Parser (verifiziert)** | **Digital Charging Solutions (DCS):**<br>• **MB.CHARGE Public** (Mercedes-Benz)<br>• **BMW Charging**<br>• **MINI Charging**<br>• **Charge myHyundai**<br>• **Kia Charge** | Liest die Detailtabelle *„Übersicht der Ladevorgänge“* inkl. 2-Byte-CID-Schriften, Datum, CPO (Ladesäulenbetreiber), Adresse, kWh, Ladedauer, AC/DC und rechnet Netto-Einzelpreise automatisch inkl. MwSt. (z. B. 19 %) in Brutto um. |
| **Standard-Erkennung (Text-PDF)** | • **EnBW mobility+**<br>• **EWE Go**<br>• **Ionity**<br>• **Tesla Supercharger**<br>• **Aral pulse** / **ADAC e-Charge**<br>• **Maingau EinfachStromLaden**<br>• **Shell Recharge**<br>• **Fastned**<br>• **Allego**<br>• **Electra**<br>• **Pfalzwerke**<br>• **Electroverse** (Octopus)<br>• **Vattenfall InCharge**<br>• **Elli** (VW Group Charging)<br>• **Stadtwerke / Ladenetz / HEnW** | Automatische Erkennung mehrzeiliger Ladelisten (Datum, kWh, Betrag in `€`/`EUR`, AC/DC, Dauer) sowie von Einzelbelegen (z. B. Tesla/Ionity). |
| **Universeller Fallback** | Alle weiteren Anbieter | Funktioniert für beliebige digitale Text-PDFs (sofern Datum, kWh und Betrag als Text enthalten sind), per **CSV-Import** oder über **„Rechnungstext einfügen“** (Copy & Paste). |

### Bekannte Grenzen
- **Scan- / Bild-PDFs** ohne eingebettete Textschicht können ohne OCR nicht automatisch ausgelesen werden.
- **Passwortgeschützte / verschlüsselte PDFs** müssen vor dem Upload entsperrt werden.

## Datenschutz

Alle hochgeladenen Rechnungen, Tarife und Auswertungen bleiben zu **100 % lokal in deinem Browser** (`localStorage`). Es gibt keinen Server und kein Tracking.
