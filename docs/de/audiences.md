---
description: "Warme Zielgruppen und Funnel: Meta Custom Audiences (Website, Instagram, Video), Speicherdauer und wann Retargeting noch sinnvoll ist."
---

# Warme Zielgruppen und der Funnel

Nicht alle sind gleich kaufbereit. Manche sehen Sie zum ersten Mal, andere waren schon dreimal auf Ihrer Website. Der Funnel ist eine einfache Art, darüber nachzudenken.

```mermaid
flowchart TD
    A["Kalt<br/>kennen Sie nicht"] -->|haben eine Anzeige gesehen| B["Warm<br/>Video angesehen, Profil besucht"]
    B -->|haben die Website besucht| C["Heiß<br/>Produkt angesehen, in den Warenkorb gelegt"]
    C -->|haben gekauft| D["Kunden"]
    D -->|Wiederholungskauf| D
```

## Was sich 2026 geändert hat
Früher bekam jede Stufe eine eigene Kampagne. Heute zeigt der Advantage+-Autopilot Anzeigen sowohl neuen als auch warmen Menschen, daher ist **separates Retargeting seltener nötig**. (Praxis)

Eigene Zielgruppen brauchen Sie trotzdem:

- **für Ausschlüsse** – zeigen Sie keine Anzeige „Zum ersten Mal hier?“ an Menschen, die bereits gekauft haben;
- **als Hinweis** für den Algorithmus;
- **für ein separates Angebot** – wenn Sie warmen Menschen etwas Besonderes zu sagen haben;
- **für Berichte** – Zielgruppensegmente zeigen, wie viel Geld an Menschen geht, die Sie bereits kennen ([Nicht offensichtliche Dinge](08-hidden.md)).

## Welche Custom Audiences Sie erstellen können
„Audiences“ im Ads Manager → „Create audience“ → „Custom audience“.

| Quelle | Wer darin ist | Wie lange gespeichert |
|---|---|---|
| Website (Pixel) | Website-Besucher, bestimmte Seiten, Personen mit Artikeln im Warenkorb | bis zu 180 Tage; Käufer bis zu 730 Tage |
| Instagram-Konto | Haben das Profil besucht, interagiert, eine DM geschickt | bis zu 365 Tage |
| Facebook-Seite | Haben mit der Seite interagiert | bis zu 365 Tage |
| Video | Haben 25 %, 50 %, 75 %, 95 % eines Videos angesehen | bis zu 365 Tage |
| Sofortformulare | Haben ein Formular geöffnet oder abgeschickt | bis zu 90 Tage |
| Kundenliste | Eine hochgeladene Datei mit E-Mails und Telefonnummern | bis Sie sie löschen |

Laden Sie Kundenlisten nur DSGVO-konform hoch: Für diese Datenverarbeitung muss eine Rechtsgrundlage vorliegen.

## Fertige Sets
Geben Sie ihnen klare Namen, z. B. „SITE-cart-14d“ oder „IG-engaged-90d“.

- **Warenkorb ohne Kauf, 7–14 Tage** – die heißeste Gruppe.
- **Produkt angesehen, 30 Tage**.
- **50 %+ eines Videos angesehen, 90 Tage** – warm.
- **Mit Instagram interagiert, 180 Tage**.
- **Käufer, 180 Tage** – zum Ausschließen oder für Wiederholungskäufe.

## Wann eine separate Kampagne für warme Menschen sinnvoll ist
- Sie haben ein **besonderes Angebot**: „Komm zurück – kostenlose Lieferung“, „Du hast dir das Set angesehen – hier sind die Bewertungen dazu“.
- Ein **langer Entscheidungszyklus**: eine teure Dienstleistung, eine Veranstaltung. Sie brauchen Erinnerungen, Antworten auf Einwände, Bewertungen.
- **Wiederholungskäufe**: Verbrauchsgüter, saisonale Waren. An Käufer nach 2–3 Monaten – „Zeit zum Nachfüllen“.

Warme Zielgruppen sind klein. Halten Sie ihr Budget klein; die Frequenz steigt schnell. Achten Sie darauf, dass Anzeigen nicht zum Verfolgen werden: Ab 3–4 Impressionen pro Person und Woche fühlen sich die Leute genervt. (Praxis)

## Was Sie in jeder Stufe zeigen
| Stufe | Was die Person braucht | Anyas Beispiel |
|---|---|---|
| Kalt | Einen Aufhänger, den Nutzen zeigen | „Diese Kerze brennt 60 Stunden“ |
| Warm | Vertrauen, Details | Der Herstellungsprozess, Bewertungen |
| Heiß | Letzte Zweifel ausräumen | Lieferung, Rückgabe, „noch 5 Sets übrig“ (wenn es stimmt) |
| Kunden | Einen Grund zurückzukommen | Neue Düfte, ein Feiertagsset |

## Quellen
- [Meta for Developers: website custom audiences](https://developers.facebook.com/documentation/ads-commerce/marketing-api/audiences/guides/website-custom-audiences)
- [Common Thread: purchaser audience retention of 730 days](https://commonthreadco.com/blogs/coachs-corner/meta-purchase-audience-730-days-ecommerce)
- [Benly: custom audience types and retention](https://benly.ai/learn/meta-ads/custom-audiences-guide)
- [Shopify: retargeting and custom audiences](https://shopify.co.nz/guides/facebook-advertising/retargeting-and-custom-audiences)

Geprüft: November 2026.

--8<-- "abbr-de.md"
