# Example 1: "Our CEO wants an AI chatbot"

Test run in German. Verdict: **Go, aber kleiner** (Go, but smaller).

## The question

> Wir sind ein Berliner Startup mit 40 Leuten und bekommen pro Woche rund 600 Support-Tickets, viele davon zu denselben 20 Themen. Unser CEO will einen KI-Chatbot. Lohnt sich das?

## First reply: short verdict plus questions

> **Erster Eindruck: Go, aber kleiner.** 600 Tickets pro Woche, viele zu denselben 20 Themen – das ist ein guter Ausgangspunkt, weil genau diese wiederkehrenden Fragen gut automatisierbar sind. Aber ein Chatbot ist nur so gut wie die Antworten, auf die er zugreift: Ein Bot auf veralteten Hilfeartikeln liefert falsche Antworten nur schneller. Oft lässt sich schon ein großer Teil ohne KI lösen, z. B. mit besseren Hilfeseiten, Formularen oder automatischen Statusmails. Die KI kommt dann für den Rest obendrauf.
>
> Ein paar Fragen, die das Urteil noch verändern können:
>
> 1. **Was sind die Top-Themen?** z. B. „Passwort zurücksetzen, Rechnungen, Kündigung“ oder „Fehlermeldungen in der App, Integrationen“
> 2. **Braucht die Antwort Kundendaten?** z. B. Bestellstatus, Vertragsdetails, Rechnungen – oder reichen allgemeine Infos?
> 3. **Gibt es schon gepflegte Antworten?** z. B. ein Help Center, Makros/Textbausteine im Ticketsystem (Zendesk, Freshdesk …), oder nur Wissen in den Köpfen des Teams?
> 4. **Was ist das eigentliche Ziel?** z. B. Support-Team entlasten, schnellere Antwortzeiten, oder kein zusätzliches Personal einstellen müssen?

## The answers

> Rechnungen und Kündigungen · Vertragsdetails, Rechnungen und Bestellstatus · Zendesk · Schnellere Antwortzeiten und Supportteam entlasten

## The scoping document

The answers showed that replies need customer data, so the skill moved away from a customer-facing FAQ bot.

# KI-Unterstützung im Kundensupport

## In einem Satz
Das Support-Team soll Tickets zu Rechnungen, Kündigungen und Bestellstatus schneller beantworten. Gemessen wird das an der Zeit bis zur ersten Antwort und an der Bearbeitungszeit pro Ticket.

## Das Problem heute
Pro Woche kommen rund 600 Tickets über Zendesk, viele davon zu denselben 20 Themen. Für die häufigsten Anliegen braucht das Team Kundendaten wie Vertrag, Rechnung oder Bestellung. Jede Antwort heißt also: nachschlagen, kopieren, formulieren.

## Nutzer und Aufgabe
- **Wer nutzt es:** zuerst das Support-Team, später Kund:innen direkt
- **Was wird besser:** Antworten auf wiederkehrende Fragen
- **Wie oft:** ca. 600 Tickets pro Woche; der Anteil der Top-Themen ist noch unbekannt

## Daten
- **Vorhanden:** Ticket-Historie in Zendesk, Vertrags-, Rechnungs- und Bestelldaten (vermutlich in getrennten Systemen, Annahme)
- **Fehlt:** saubere Tags pro Thema und eine geprüfte Wissensbasis
- **Sensibel:** ja, personenbezogene und finanzielle Daten (DSGVO)

## Brauchen wir KI?
Für einen großen Teil wahrscheinlich nicht. Diese drei Schritte zuerst:
- Rechnungen zum Download im Kundenkonto
- automatische Bestellstatus-Mails
- ein klarer Kündigungsweg im Konto; für Online-Verträge ist ein Kündigungsbutton in Deutschland ohnehin gesetzlich vorgeschrieben

KI lohnt sich danach für die Fälle, die übrig bleiben und unterschiedlich formuliert sind.

## Vorgeschlagener Ansatz
Ein Sprachmodell in Zendesk erstellt **Antwortentwürfe**. Es nutzt dafür freigegebene Textbausteine und die Kundendaten zum Ticket. Ein Mensch prüft jede Antwort und schickt sie ab. Einen Chatbot direkt für Kund:innen gibt es erst, wenn die Entwürfe zuverlässig sind.

## Erfolgskennzahlen
- **Hauptmetrik:** Zeit bis zur ersten Antwort und Bearbeitungszeit pro Ticket. Den aktuellen Wert aus Zendesk ziehen und z. B. 30 % Verbesserung anpeilen (Annahme, nach dem Pilot anpassen).
- **Leitplanke:** Kundenzufriedenheit (CSAT), Anteil wieder eröffneter Tickets, falsche Antworten

## Risiken und Kontrollen
| Risiko | Warum es hier zählt | Kontrolle |
|---|---|---|
| Falsche Beträge oder Vertragsdaten | Rechnungsfragen sind heikel, Fehler kosten Vertrauen | Daten kommen aus dem System, nicht vom Modell; Mensch gibt frei |
| Datenschutz | Finanz- und Vertragsdaten gehen an einen KI-Anbieter | Auftragsverarbeitungsvertrag (AVV), EU-Hosting, nur nötige Felder übergeben |
| Kündigung wird erschwert | Ein Bot, der Kündigungen „wegverhandelt“, ist rechtlich und für die Marke riskant | Kündigungsanfragen nie blockieren, nur bestätigen und weiterleiten |

## Erster Pilot (4 Wochen)
- **Woche 1:** Tickets der letzten drei Monate nach Thema auszählen
- **Woche 2–4:** KI-Entwürfe für Rechnungstickets, das Team gibt jede Antwort frei
- **Messen:** Bearbeitungszeit, Anteil der Entwürfe, die unverändert gesendet werden, CSAT
- **Abbruch, wenn:** viele Entwürfe stark korrigiert werden müssen oder der CSAT sinkt

## Offene Fragen
- Wie groß ist der Anteil der Top-Themen tatsächlich?
- Sind die Kundendaten über eine Schnittstelle (API) aus Zendesk erreichbar?
- Wer im Team pflegt künftig die Wissensbasis?

**Empfehlung: Go, aber kleiner.** Erst die Self-Service-Lösungen ohne KI und KI-Entwürfe mit menschlicher Freigabe. Ein Chatbot für Kund:innen kommt erst, wenn der Pilot zeigt, dass die Antworten stimmen.
