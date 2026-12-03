# Example 5: Same chatbot question, different answers, different verdict

This is the same question as [Example 1](01-support-chatbot.md). Only the answers to the skill's questions are different. The first verdict was "Go, aber kleiner" (Go, but smaller). After the answers, the skill changed it to **Go** and said why.

Test run in German.

## The question

> Wir sind ein Berliner Startup mit 40 Leuten und bekommen pro Woche rund 600 Support-Tickets, viele davon zu denselben 20 Themen. Unser CEO will einen KI-Chatbot. Lohnt sich das?

## First reply: provisional verdict plus questions

> **Erster Eindruck: Go, aber kleiner – vorläufig, deine Antworten können das noch ändern.** 600 Tickets pro Woche mit 20 wiederkehrenden Themen sind ein guter Ausgangspunkt. Der wichtigste Punkt: Ein Chatbot ist nur so gut wie die Antworten, auf die er zugreift. Ohne aktuelle, saubere Hilfeartikel beantwortet er Fragen nur schneller falsch. Wahrscheinlich bringt ein besseres Help Center plus Antwortvorlagen schon einen großen Teil der Ersparnis, und KI baut dann darauf auf.
>
> Ein paar Fragen, die das Urteil ändern könnten:
>
> 1. **Brauchen die Antworten Kundendaten?** Zum Beispiel: „Nein, meist allgemeine Fragen wie ‚Wie ändere ich mein Passwort?‘“ oder „Ja, oft Bestellstatus, Rechnungen, Vertragsdetails“.
> 2. **Gibt es die Antworten schon schriftlich?** Zum Beispiel: „Ja, aktuelles Help Center“, „Teilweise, verstreut in Notion/Makros“ oder „Nein, steckt in den Köpfen des Support-Teams“.
> 3. **Welches Ticket-Tool nutzt ihr, und wie viel Zeit kostet der Support heute?** Zum Beispiel: „Zendesk, 3 Leute in Vollzeit“ oder „Intercom, alle machen nebenbei mit“.
> 4. **Was will der CEO eigentlich erreichen?** Zum Beispiel: „Support-Kosten senken“, „schnellere Antworten auch nachts“ oder „Wir wollen ‚was mit KI‘ zeigen“.

## The answers

> Meist allgemeine Fragen wie Passwort zurücksetzen, Funktionen erklären und Preise. Keine Kundendaten nötig. Wir haben ein gepflegtes Help Center, das jeden Monat aktualisiert wird, und nutzen Zendesk. Ziel: schnellere Antworten, auch nachts und am Wochenende.

## The scoping document

**Das Urteil ändert sich von „Go, aber kleiner“ zu „Go“.** Der Grund: Ihr braucht keine Kundendaten, und es gibt ein gepflegtes Help Center. Das sind die beiden größten Risiken, und beide fallen weg.

# KI-Chatbot für den Kundensupport

## In einem Satz
Kundinnen und Kunden bekommen auf häufige Fragen sofort eine Antwort, auch nachts und am Wochenende. Wir messen das an der Zahl der Fragen, die ohne Ticket gelöst werden, und an der Antwortzeit.

## Das Problem heute
Pro Woche kommen rund 600 Tickets in Zendesk an, viele davon zu denselben rund 20 Themen. Außerhalb der Arbeitszeit wartet man bis zum nächsten Werktag auf eine Antwort, obwohl die Antwort meist schon im Help Center steht.

## Nutzer und Aufgabe
- **Wer nutzt ihn:** Kundinnen und Kunden über das Chat-Widget, das Support-Team bei Übergaben.
- **Was besser wird:** Standardfragen wie Passwort, Funktionen und Preise werden sofort beantwortet. Das Team konzentriert sich auf die schwierigen Fälle.
- **Wie oft:** 600 Tickets pro Woche, davon schätzungsweise 50–60 % zu den Top-20-Themen (Annahme, in Zendesk prüfen).

## Daten
- **Vorhanden:** Help Center (monatlich aktualisiert), Ticketverlauf in Zendesk.
- **Fehlt:** eine Auswertung, welcher Anteil der Tickets wirklich auf die Top-20-Themen entfällt.
- **Sensible Daten:** keine nötig. Kundinnen und Kunden tippen aber trotzdem E-Mails oder Namen in den Chat. Das muss die DSGVO-Prüfung abdecken.

## Brauchen wir KI?
Ja, hier bringt sie echten Mehrwert. Das Help Center gibt es bereits, aber Leute suchen nicht, sondern schreiben ein Ticket. KI beantwortet frei formulierte Fragen mit dem passenden Artikel, rund um die Uhr. Eine einfache Vorstufe, die sich trotzdem lohnt: Artikelvorschläge im Kontaktformular, bevor ein Ticket abgeschickt wird.

## Vorgeschlagener Ansatz
Ein Chatbot, der ausschließlich aus dem Help Center antwortet (Fachbegriff: RAG, also Suche plus Formulierung durch ein Sprachmodell). Wenn er unsicher ist, übergibt er an ein Ticket. Zuerst prüfen, was Zendesks eigene KI-Funktionen abdecken, bevor ihr etwas selbst baut.

## Erfolgskennzahlen
- **Hauptkennzahl:** Anteil der Chats, die ohne Ticket gelöst werden. Ziel im Pilot: 30 % (Annahme). Ausgangswert ist heute 0 %.
- **Leitplanke:** Die Kundenzufriedenheit (CSAT) darf nicht sinken, und es dürfen keine falschen Preisangaben vorkommen.

## Risiken und Kontrollen
| Risiko | Warum hier relevant | Kontrolle |
|---|---|---|
| Falsche Antworten, vor allem zu Preisen | Falsche Preise kosten Vertrauen und können zu Streit führen | Bot antwortet nur aus dem Help Center und verlinkt die Quelle. Wöchentlich 50 Chats stichprobenartig prüfen. |
| Kundschaft hängt ohne Ausweg fest | Frust ist schlimmer als eine langsame Antwort | Immer sichtbarer Button „Mit Mensch sprechen“, Übergabe mit dem bisherigen Chatverlauf |
| Transparenzpflicht und Datenschutz | Der EU AI Act verlangt, dass ein Chatbot als KI erkennbar ist. Im Chat landen außerdem personenbezogene Daten. | Hinweis „Du sprichst mit einer KI“ einblenden, Auftragsverarbeitungsvertrag mit dem Anbieter abschließen, Speicherdauer festlegen |

## Erster Pilot (3–4 Wochen)
Den Bot für die 5 häufigsten Themen freischalten, zunächst nur abends und am Wochenende. Gemessen werden die Lösungsquote, CSAT und die Fehlerquote aus den Stichproben. **Abbruch**, wenn falsche Preisangaben auftauchen oder CSAT spürbar sinkt.

## Offene Fragen
- Wie viele Tickets entfallen wirklich auf die Top-20-Themen? Das lässt sich in Zendesk nach Tags auswerten.
- Werden die Preise im Help Center sofort aktualisiert, wenn sie sich ändern, und nicht erst beim monatlichen Update?
- Welches Budget ist pro gelöster Konversation vertretbar? Die Anbieter rechnen oft pro Lösung ab.

**Empfehlung: Go.** Das Problem ist klar, die Wissensbasis existiert, es werden keine Kundendaten gebraucht, und mit Stichproben und Übergabe an Menschen bleibt das Risiko gering.
