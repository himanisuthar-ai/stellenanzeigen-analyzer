# Stellenanzeigen-Analyzer

**Demo:** https://himanisuthar-ai.github.io/stellenanzeigen-analyzer/

Ein kleines Werkzeug für Jobsuchende in Deutschland. Man fügt eine Stellenanzeige ein und bekommt:

- gefundene Kenntnisse (z. B. Python, SQL, Microsoft 365, Active Directory), gruppiert nach Bereich
- das geforderte Deutschniveau (z. B. „gute Deutschkenntnisse“ → B2)
- Arbeitszeit, Berufserfahrung und Arbeitsort (Homeoffice/Hybrid)
- einen Profil-Match in Prozent im Vergleich zu den eigenen Kenntnissen

*A small tool for job seekers in Germany: paste a German job ad and see required skills, German level, working hours and how well your profile matches.*

## Wie es funktioniert

1. **Wörterbuch:** `analyzer.js` enthält eine Liste typischer IT- und Bürokenntnisse mit Schreibvarianten (z. B. „Office 365“ = „Microsoft 365“).
2. **Reguläre Ausdrücke** finden Begriffe als ganze Wörter und erkennen Muster wie „mind. B2“, „30 Stunden/Woche“ oder „3 Jahre Berufserfahrung“.
3. **Match:** Anteil der gefundenen Kenntnisse, die im eigenen Profil stehen. Liegt das geforderte Deutschniveau über dem eigenen, wird der Wert gesenkt.
4. **KI-Modus (optional):** Mit eigenem Anthropic-API-Schlüssel sendet die Seite die Anzeige an die Claude-API und bekommt Aufgaben, Muss-/Kann-Anforderungen und Tipps für das Anschreiben zurück.

Alles läuft im Browser. Ohne KI-Modus verlässt kein Text den Rechner.

## Technik
HTML · CSS · JavaScript (ES-Module) · reguläre Ausdrücke · Claude API (`fetch`)

## Was ich gelernt habe
- Unicode-sichere reguläre Ausdrücke für deutsche Wörter (`\p{L}`)
- Grenzen von Regeln: „befristet“ steckt auch in „unbefristet“
- Eine API sicher aus dem Browser aufrufen (Schlüssel nur in `sessionStorage`)

## Ideen für später
- Mehr Kenntnisse und Branchen im Wörterbuch
- Export als PDF-Checkliste für die Bewerbung
