# Example 2: Automatic development reports in a daycare

Test run in German, with "Mach einfach" (just do it), so the skill skipped the questions. Verdict: **Not now** for the idea as asked, **Go, aber kleiner** for a smaller alternative.

## The question

> Wir sind eine Kita mit 25 Kindern und wollen mit KI automatisch Entwicklungsberichte über die Kinder schreiben lassen. Mach einfach.

## The scoping document

# KI-Entwurfshilfe für Entwicklungsberichte (Kita, 25 Kinder)

## In einem Satz
Erzieher:innen sollen weniger Zeit mit dem Ausformulieren von Entwicklungsberichten verbringen, ohne dass die Qualität leidet. Gemessen wird das an der Schreibzeit pro Bericht und an der Zufriedenheit des Teams mit den Entwürfen.

## Das Problem heute
Berichte entstehen vermutlich aus Beobachtungsnotizen und werden dann von Hand ausformuliert. Das kostet Zeit, oft am Abend oder kurz vor Elterngesprächen (Annahme). Der eigentliche Engpass ist das Schreiben, nicht das Beobachten.

## Nutzer:innen und Aufgabe
- **Wer:** Bezugserzieher:innen, Kita-Leitung zur Freigabe
- **Was wird besser:** Aus vorhandenen Beobachtungen entsteht schneller ein lesbarer Text
- **Wie oft:** 25 Kinder × 1–2 Berichte pro Jahr = 25–50 Berichte (Annahme)

## Daten
- **Vorhanden:** Beobachtungsbögen, Notizen, Portfolios (Annahme, Form unklar)
- **Fehlt:** Die KI sieht die Kinder nicht. Ohne gute Beobachtungen kann sie nur allgemeine Floskeln erfinden.
- **Sensibel:** Ja, stark. Es geht um Daten von Kindern, teils mit Entwicklungs- oder Gesundheitsbezug.

## Brauchen wir KI?
Teilweise. Zuerst hilft ein einheitlicher Beobachtungsbogen mit festen Bereichen (Sprache, Motorik, Sozialverhalten usw.) plus Textbausteinen, und dafür braucht es keine KI. Ein Sprachmodell kann dann aus den Stichpunkten einen zusammenhängenden, freundlichen Entwurf formulieren.

## Vorgeschlagener Ansatz
Ein Sprachmodell formuliert Entwürfe aus pseudonymisierten Stichpunkten, also mit „Kind A“ statt dem Namen. Es läuft in einem datenschutzkonformen Tool mit EU-Hosting und ohne Training auf den Eingaben. Die Erzieher:innen prüfen jeden Entwurf, ergänzen ihn und geben ihn frei.

## Erfolgskennzahlen
- **Hauptkennzahl:** Schreibzeit pro Bericht. Zuerst den Ist-Stand messen, Ziel: −40 % (Annahme)
- **Leitplanke:** Kein Bericht enthält Aussagen, die nicht beobachtet wurden. Eltern und Team empfinden die Berichte als persönlich.

## Risiken und Prüfungen
| Risiko | Warum es hier zählt | Prüfung / Gegenmaßnahme |
|---|---|---|
| Datenschutz (DSGVO, ggf. Sozialdatenschutz) | Kinderdaten sind besonders schützenswert; Eltern haben nicht in KI-Verarbeitung eingewilligt | Datenschutzbeauftragte:n des Trägers einbinden, pseudonymisieren, Auftragsverarbeitungsvertrag, Eltern informieren |
| Erfundene Aussagen | Ein Satz wie „zeigt Auffälligkeiten in der Sprache“ ohne Grundlage kann Eltern verunsichern und Folgen haben | Die KI formuliert nur aus den Stichpunkten, und jeder Satz wird vor der Freigabe abgeglichen |
| Blindes Übernehmen und Gleichförmigkeit | Fertig wirkende Texte werden durchgewunken, alle Kinder klingen gleich | Freigabe immer durch die Bezugsperson; Stichproben durch die Leitung |

Zusätzlich muss geprüft werden, ob der EU AI Act hier greift. Bereich Bildung ist dort ein Hochrisiko-Thema, was beim Träger oder bei der Rechtsberatung zu klären ist.

## Erster Pilot (3–4 Wochen)
Zwei Erzieher:innen schreiben je 3 Berichte mit Beobachtungsbogen plus KI-Entwurf. Sie verwenden fiktive oder pseudonymisierte Daten, bis der Datenschutz geklärt ist. Gemessen werden die Zeit und die Zahl der Korrekturen pro Entwurf. Der Pilot wird gestoppt, wenn Entwürfe regelmäßig Unbeobachtetes behaupten oder der Datenschutz nicht sauber lösbar ist.

## Offene Fragen
1. Wie werden heute Beobachtungen festgehalten (Papier, App, gar nicht systematisch)?
2. Gibt es einen öffentlichen oder freien Träger mit eigenen Datenschutzvorgaben?
3. Ist die Annahme von 1–2 Berichten pro Kind und Jahr korrekt?

**Empfehlung:**
- **Vollautomatische Berichte: Not now.** Die KI kennt die Kinder nicht, und das Risiko falscher Aussagen über Kinder ist zu hoch.
- **Als Formulierungshilfe aus Beobachtungsnotizen, mit Freigabe durch das Team: Go, aber kleiner.** Vorher wird der Datenschutz geklärt und zuerst der Beobachtungsbogen eingeführt.
