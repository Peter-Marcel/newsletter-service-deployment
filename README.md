# Einführung eines Newsletter-Dienstes – Evaluierung und Implementierung eines Newsletter-Systems

**IHK-Abschlussprojekt – Fachinformatiker für Systemintegration (Winter 2024)**  
**Auftraggeber:** DiscVision Solutions GmbH, Paderborn

---

## Ausgangssituation
Die DiscVision Solutions GmbH (spezialisiert auf sprachgesteuerte Smart-Home-Systeme) stand vor der Notwendigkeit, ihre Marketing-Kommunikation effizienter und zielgerichteter zu gestalten. Vor Projektbeginn übernahm die Geschäftsführung die Erstellung und Versendung der Newsletter persönlich (5 Newsletter pro Jahr à 4 Stunden = 20 Stunden/Jahr bzw. 780,00 € Personalkosten).

Zudem fehlten entscheidende Funktionen wie die Segmentierung von Empfängern und eine detaillierte Auswertung der Kampagnen-Ergebnisse.

## Projektziel
Die Geschäftsführung sollte den manuellen Aufwand für die Newsletter-Erstellung abgeben, während Microsoft Office 365 weiterhin der zentrale Ort für alle Kontakte bleibt. Gesucht war ein benutzerfreundliches, DSGVO-konformes Newsletter-System mit drei klaren Aufgaben:

* **Automatisierte Abläufe & Sprach-Logik:** Empfänger nach Sprache (Deutsch / Englisch) automatisch aufteilen und Kampagnen-Ergebnisse strukturiert auswerten können.
* **Kontinuierliche Microsoft-365-Anbindung:** Aktuelle, freigegebene Kontakte aus Microsoft Office 365 zuverlässig und regelmäßig ohne händisches Exportieren mit dem Newsletter-System abgleichen.
* **Datenschutz & Zustellbarkeit sichern:** Umsetzung aller DSGVO-Vorgaben (Double-Opt-In-Verfahren, AV-Vertrag, automatisches Löschkonzept) sowie DNS-Authentifizierung via SPF, DKIM und DMARC.

## Vorgehensweise & Umsetzung
1. **Analysephase (Evaluierung & Wirtschaftlichkeit):**
   * Bewertung verschiedener Newsletter-Dienste (ActiveCampaign, GetResponse, MailerLite) anhand einer Entscheidungsmatrix. **ActiveCampaign** setzte sich dabei als optimale Lösung durch.
   * Durchführung einer Wirtschaftlichkeitsanalyse (Kosten-Nutzen-Abwägung, Vergleich zwischen manueller und automatisierter Erstellung, Amortisationsrechnung und Ermittlung der Kostensenkungsquote).
2. **Entwurfs- & Implementierungsphase:**
   * Einrichtung und Prüfung von ActiveCampaign in einer Testumgebung sowie Integration in die bestehende Cloud-Infrastruktur.
   * Entwicklung einer Schnittstellen-Lösung über **Make (Integromat)** für die zuverlässige Übertragung und automatische Synchronisation der Kontakte aus Microsoft Office 365 (da keine direkte Standard-Integration vorhanden war). Über einen Filter werden freigegebene Kontakte alle 15 Minuten automatisiert synchronisiert.
   * Erstellung eines Anmeldeformulars für die Unternehmenswebsite mit Double-Opt-In-Verfahren.
   * Einrichtung regelbasierter Workflows zur Segmentierung und Bereinigung der Kontaktlisten: Abonnenten werden anhand von Tags und Listen automatisch in die richtige Sprachliste eingeordnet und erhalten eine Willkommens-E-Mail in ihrer gewählten Sprache.

## Abschluss & Ergebnis
Nach Abschluss des Projekts verfügt die DiscVision Solutions GmbH über ein vollständig integriertes, automatisiertes Newsletter-System. Microsoft Office 365 bleibt als zentrale Kontaktverwaltung bestehen und synchronisiert sich kontinuierlich mit ActiveCampaign.

| Kennzahl | Vorher (Manuell) | Nachher (Automatisiert) | Veränderung |
| :--- | :--- | :--- | :--- |
| **Zeitaufwand pro Jahr** | 20,00 Std. | 8,00 Std. | **-12,00 Std. (-60 %)** |
| **Personalkosten / Jahr** | 780,00 € | 312,00 € | -468,00 € |
| **Lizenzkosten / Jahr** | 0,00 € | 165,48 € | +165,48 € |
| **Gesamtkosten / Jahr** | **780,00 €** | **477,48 €** | **-302,52 €/Jahr (-38,78 %)** |

* **Projektumfang:** 40 Stunden (Durchführungszeitraum: 30.09.2024 – 18.11.2024)
* **Investitionskosten:** 475,11 € | **Amortisationszeit:** 1,57 Jahre

## Eingesetzte Systeme & Technologien
* **Plattformen:** Microsoft Office 365, ActiveCampaign, Make (Integromat)
* **Standards & Sicherheit:** DSGVO (Double-Opt-In, Löschkonzept), DNS-Konfiguration (SPF, DKIM, DMARC)
