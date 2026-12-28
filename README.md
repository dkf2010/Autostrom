# Autostrom (LadeCheck)

Kleines, komplett lokal im Browser laufendes WebTool zur Analyse von E-Auto-Ladevorgängen und zum Tarifvergleich.

**Live-App (GitHub Pages):** https://dkf2010.github.io/Autostrom/

## Funktionen

- **PDF-Rechnungsimport (100 % lokal):** PDF-Rechnungen (sowie CSV oder kopierten Rechnungstext) direkt im Browser auslesen — inklusive PDF 1.7 Objektstreams (`/ObjStm`, z. B. aus Paperless-ngx / `pikepdf`) und Multi-Font-`ToUnicode`-CMaps. Es werden keine Daten an Server übertragen.
- **Visualisierung:** Aufschlüsselung nach Ladeanbieter (MSP), Ladesäulenbetreiber (CPO), monatlichem Verlauf (AC vs. DC) und häufigsten Ladestandorten.
- **Anbieter & Tarife:** Aktuelle Ladeanbieter inkl. Grundgebühr, Freimenge, Startgebühr, Eigennetz-/Roaming-Preisen, Ionity-Sonderpreis und getrennter AC-/DC-Blockiergebühr hinterlegen und beliebige Vergleichstarife hinzufügen.
- **Was-wäre-wenn Vergleich:** Vergleicht deine realen Ladevorgänge gegen alle Einzeltarife sowie den **optimalen 2-Anbieter-Mix**, inkl. 12-Monats-Hochrechnung und Eigennetz-Simulationsregler.
- **Lokale Speicherung & Backup:** Automatische Speicherung im `localStorage`, plus JSON-Backup und CSV-Export.

## Getestete & verifizierte Rechnungen

Die folgenden Rechnungstypen wurden mit **echten Beispiel-PDFs** getestet und verfügen über einen dedizierten Spezial-Parser:

| Anbieter / Rechnungssteller | Getestetes Rechnungsformat | Extrahierte Felder & Besonderheiten | Status |
| :--- | :--- | :--- | :---: |
| **MB.CHARGE Public** *(Mercedes-Benz / Digital Charging Solutions GmbH — gleiches Layout für BMW Charging, MINI Charging, Charge myHyundai, Kia Charge)* | Monatsrechnung (4 Seiten, 10 Ladevorgänge AC & DC) | Liest *„Übersicht der Ladevorgänge“* (2-Byte-CID-Schriften), erkennt Datum, CPO (z. B. HEnW Mobil GmbH, Electra, Aral pulse), Adresse, kWh, Dauer (`hh:mm`), AC/DC und rechnet Netto-Einzelpreise automatisch inkl. 19 % MwSt. in Brutto um. | ✅ Getestet |
| **Tesla Supercharger** *(Tesla Germany GmbH)* | Einzelrechnung — **Original-PDF** (Glyph-`Td`-Layout, mehrzeilige Tabelle) **& Paperless-ngx** (`ocrmypdf` + `pikepdf`, PDF 1.7 `/ObjStm` & Multi-Font-CMaps) | Erkennt `Ladestation` (Standort/Adresse), `Event-Datum` (`YYYY/MM/DD`), Energie (`kWh`), DC-Ladeart sowie den exakten Brutto-`Gesamtbetrag (EUR)` inkl. MwSt. | ✅ Getestet |
| **EnBW mobility+** *(EnBW Energie Baden-Württemberg AG)* | Monatsrechnung (*„Ihre Einzelladevorgänge im Detail“*) | Erkennt Datum, Adresse, AC/DC, kWh, Bruttobetrag, Dauer (`HH:MM:SS`) sowie den genauen CPO automatisch aus der `Ladepunkt-ID` (z. B. `DE*EBW*...` → EnBW); weist kostenlose 0-kWh-Abbrüche (< 60 Sek.) gesondert aus. | ✅ Getestet |

## Weitere unterstützte Anbieter (Standard-Erkennung)

Für folgende Anbieter existiert eine automatische Marken- und Standard-Tabellen-/Einzelbeleg-Erkennung *(noch nicht mit einer echten Beispiel-PDF gegengeprüft — alle Werte sind vor dem Speichern in der Vorschau editierbar)*:

- **EWE Go**, **Ionity**, **Aral pulse**, **Maingau EinfachStromLaden**, **Shell Recharge**, **Fastned**, **Allego**, **Electra**, **Pfalzwerke**, **Electroverse** (Octopus), **Vattenfall InCharge**, **Elli** (VW Group Charging), **SWM / Stadtwerke / Ladenetz**, **Entega**, **ChargeNow**, **Pump**, **Lidl / Kaufland**.
- **Universeller Fallback:** Beliebige weitere digitale Text-PDFs (sofern Datum, kWh und Betrag im Text enthalten sind), **CSV-Import** sowie **„Rechnungstext einfügen“** (Copy & Paste).

### Bekannte Grenzen
- **Reine Bild- / Scan-PDFs** ohne eingebettete Textschicht können ohne OCR nicht automatisch ausgelesen werden *(Tipp: PDFs aus Paperless-ngx mit OCR-Textschicht funktionieren hingegen direkt)*.
- **Passwortgeschützte / verschlüsselte PDFs** müssen vor dem Upload entsperrt werden.

## Datenschutz

Alle hochgeladenen Rechnungen, Tarife und Auswertungen bleiben zu **100 % lokal in deinem Browser** (`localStorage`). Es gibt keinen Server und kein Tracking.
