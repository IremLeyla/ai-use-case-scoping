# Example 3: Finding the most common complaints in customer reviews

Test run in German. First reply only. Verdict: **Go**.

## The question

> Wir sind ein Onlineshop und bekommen jeden Monat rund 3.000 Kundenbewertungen. Wir wollen automatisch sehen, worüber sich Leute am häufigsten beschweren, damit das Produktteam weiß, was es verbessern soll. Die Bewertungen liegen als Export vor.

## First reply: short verdict plus questions

> **Erster Eindruck: Go, gut geeignet.** 3.000 Bewertungen im Monat sind zu viele zum Lesen, aber für ein Sprachmodell wenig. Das Modell kann jede Bewertung einem Beschwerdethema zuordnen, zum Beispiel „Größe fällt klein aus“ oder „Naht reißt“. Entscheidend ist dabei nicht die KI, sondern das Ergebnis. Das Produktteam braucht konkrete Themen pro Produkt und keine Wortwolke. Ein einfacher Filter auf 1–2 Sterne kann schon vorher die Menge stark verkleinern.
>
> Vier Fragen, bevor ich das einseitige Scoping schreibe:
>
> 1. **Was steckt im Export?** Nur Text und Sterne, oder auch Produkt-ID, Kategorie, Datum und Sprache?
> 2. **Was passiert heute mit den Bewertungen?** Liest niemand sie, schaut jemand Stichproben an, oder gibt es schon manuelle Tags?
> 3. **Gibt es feste Kategorien, oder sollen die Themen sich aus den Daten ergeben?** Und sollen Beschwerden, die das Produktteam nicht lösen kann (Lieferung, Kundenservice), drin sein oder getrennt laufen?
> 4. **Wie soll das Produktteam das Ergebnis bekommen?** Zum Beispiel als monatlichen Report, als Dashboard, als Tickets in Jira, oder einfach als Top-10-Liste per Mail.
