# Übergabe-Trainer

**Strukturierte Patientenübergabe üben — wähle zwischen SBAR, ISBAR und iSoBAR**

[![Code: MIT](https://img.shields.io/badge/Code-MIT-green.svg)](LICENSE) [![Inhalte: CC BY-SA 4.0](https://img.shields.io/badge/Inhalte-CC%20BY--SA%204.0-blue.svg)](LICENSE-CONTENT.md)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue)](https://florianloyns.github.io/isbar-trainer/index.html)
![Keine Abhängigkeiten](https://img.shields.io/badge/Abh%C3%A4ngigkeiten-keine-brightgreen)
![Schema](https://img.shields.io/badge/Schema-SBAR%20%C2%B7%20ISBAR%20%C2%B7%20iSoBAR-teal)

Dieses Repository enthält einen interaktiven Trainer für die strukturierte Patientenübergabe in der Pflege. Du wählst am Anfang selbst, welches Schema du üben möchtest:

- **SBAR** (4 Schritte): Das Grundschema. Die DGAI empfiehlt es seit 2016 für Übergaben rund um Operationen.
- **ISBAR** (5 Schritte): SBAR mit Vorstellung am Anfang: Wer spricht, von wo, über wen. Am Telefon unverzichtbar.
- **iSoBAR** (6 Schritte): Mit eigenem Schritt für Messwerte, einem vereinbarten Plan und Rückbestätigung am Ende.

Der Trainer richtet sich an Auszubildende in der generalistischen Pflegeausbildung, die typische Übergabesituationen üben möchten: Anruf bei der diensthabenden Ärztin, Schichtwechsel und plötzliche Unruhe in der Nacht.

**[Hier klicken, um den Übergabe-Trainer direkt online auszuprobieren!](https://FlorianLoyns.github.io/isbar-trainer/)**

## Beschreibung

Die **drei Szenarien** dauern jeweils ca. 3 Minuten:

- **Verschlechterung nach Operation**: Anruf bei der diensthabenden Ärztin
- **Schichtwechsel**: Übergabe an den Spätdienst
- **Plötzliche Unruhe in der Nacht**: Anruf beim diensthabenden Arzt

Pro Schritt wählst du aus vier Formulierungen die passende. Danach siehst du sofort eine Rückmeldung („Passt“ oder „Passt hier nicht“) mit Begründung. Bei einer falschen Wahl zeigt der Trainer unter „Besser so:“ die passende Formulierung. Nach jedem Szenario erscheint die **Musterübergabe** im gewählten Schema. Sie wird aus den jeweils richtigen Antworten zusammengesetzt.

## Die Schritte

- **I** Identify: Wer spricht, über wen
- **S** Situation: Was ist jetzt los
- **O** Observations (nur iSoBAR): Aktuelle Werte und Beobachtungen
- **B** Background: Was muss man zur Vorgeschichte wissen
- **A** Assessment (SBAR, ISBAR): Meine Einschätzung
- **R** Recommendation (SBAR, ISBAR): Was ich brauche oder vorschlage
- **A** Agreed plan (iSoBAR): Was wir vereinbaren
- **R** Read back (iSoBAR): Wiederholen und bestätigen lassen

Read back heißt: Wer eine Information oder Anordnung bekommt, wiederholt sie, und die andere Seite bestätigt.

Der Trainer ist als **Übungsimpuls** gedacht, nicht als Prüfungsinstrument. Die Fälle sind erfunden. Sie ersetzen keine Anleitung in der Praxis.

## Verwendung

1. Öffne die Webseite über den [Link oben](https://FlorianLoyns.github.io/isbar-trainer/).
2. Wähle dein Schema (SBAR, ISBAR oder iSoBAR).
3. Wähle ein Szenario oder „Alle drei nacheinander“.
4. Beantworte Schritt für Schritt, was du sagen würdest. Mit „Zurück“ kannst du frühere Schritte noch einmal ansehen.
5. Nach jedem Szenario siehst du die Musterübergabe und dein Ergebnis. Erledigte Szenarien sind in der Übersicht markiert.
6. Am Ende bekommst du eine Auswertung mit Tipp, Ergebnis je Szenario und Merkhilfe zum Schema.

## Quellen

- SBAR: von Dossow V, Zwißler B. Empfehlung der DGAI zur strukturierten Patientenübergabe in der perioperativen Phase – Das SBAR-Konzept. 2016, 2. Auflage 2022.
- ISBAR: Hunter New England Health. ISBAR revisited: Identifying and Solving BARriers to effective clinical handover. 2009 (Australian Commission on Safety and Quality in Health Care).
- iSoBAR: Porteous JM, Stewart-Wynne EG, Connolly M, Crommelin PF. iSoBAR – a concept and handover checklist. Med J Aust 2009; 190 (11): S152–S156.
- Freiheitsentziehende Maßnahmen: § 1831 BGB.
- Demenz und Delir: S3-Leitlinie Demenzen (DGN, DGPPN), AWMF-Register 038-013.

## Anforderungen

Aktueller Webbrowser (Chrome, Firefox, Safari, Edge). Keine zusätzliche Software nötig.

## Technische Hinweise

- Erstellt mit HTML, CSS und JavaScript — keine Build-Tools, keine Abhängigkeiten.
- Antwortoptionen werden pro Frage zufällig gemischt (Fisher-Yates).
- Die Auswertung erfolgt ausschließlich im Browser. Ergebnisse bleiben nur während der Sitzung im Speicher; gespeichert wird lokal nur die Wahl hell/dunkel. Es werden keine Daten übertragen.

## Impressum

Verantwortlich: Florian Loyns. Pflichtangaben nach § 5 DDG und Kontakt: [Impressum](https://florianloyns.com/Impressum/)

## Lizenz

[MIT](LICENSE) für den Quelltext · [CC BY-SA 4.0](LICENSE-CONTENT.md) für die didaktischen Inhalte (Fälle, Fragen, Texte, Grafiken).

Nutzen, anpassen und weitergeben ist ausdrücklich erwünscht — auch im kommerziellen Kontext. Bei den Inhalten gilt: Namensnennung und Weitergabe bearbeiteter Fassungen unter denselben Bedingungen.
