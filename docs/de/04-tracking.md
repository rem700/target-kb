---
description: "Tracking für Meta-Anzeigen: Pixel, Conversions API, Deduplizierung, UTM-Parameter und Attribution 2026. Warum Ads Manager und CRM abweichen."
---

# Tracking: Woran Sie erkennen, dass die Anzeigen wirken

## Wozu das Ganze
Stellen Sie sich vor, Sie bringen einem Hund Kommandos bei, ohne sehen zu können, ob er gehorcht hat. Sie verteilen Leckerlis aufs Geratewohl. Der Hund lernt nichts.

Genauso ist es mit dem Werbe-Roboter. Wenn er nicht sieht, wer von den Leuten, die die Anzeige gesehen haben, tatsächlich gekauft hat, weiß er nicht, wen er als Nächstes suchen soll. **Tracking** ist die Art, wie Sie dem Roboter sagen: „Diese Person hat gekauft — finde mehr wie sie".

## Zwei Pflichtbausteine
**Meta Pixel**
: ein kleines Stück Code auf Ihrer Website. Es bemerkt, was Leute tun: eine Seite öffnen, etwas in den Warenkorb legen, kaufen.

**Conversions API (CAPI)**
: dasselbe, aber die Daten kommen direkt vom Server Ihrer Website statt aus dem Browser.

Warum beides? Browser verlieren einen Teil der Informationen: iPhones schränken Tracking ein, viele Leute nutzen Werbeblocker, und in Europa können Menschen Cookies ablehnen. Pixel und CAPI zusammen sehen viel mehr. Für WordPress-Seiten gibt es fertige Plugins (das offizielle von Meta, Stape, PixelYourSite).

Die Pixel-Einstellung „Measure conversions on customer devices" (seit November 2026) ist für Menschen in der EU und in Großbritannien nicht aktiv und wirkt sich daher nicht auf Anzeigen in Ungarn aus. (offiziell)

!!! warning "Damit nichts doppelt gezählt wird"
    Wenn sowohl der Pixel als auch der Server einen Kauf melden, muss Meta wissen, dass es ein einziger Kauf ist. Dafür müssen beide Meldungen dieselbe Event-Nummer (`event_id`) tragen. Plugins erledigen das meist, aber es lohnt sich, es zu prüfen.

## Welche Aktionen Sie tracken sollten
Meta hat einen Standardsatz an „Events". Die nützlichsten:

- `PageView` — hat eine Seite geöffnet;
- `ViewContent` — hat ein Produkt angesehen;
- `AddToCart` — hat etwas in den Warenkorb gelegt;
- `InitiateCheckout` — hat den Bestellvorgang begonnen;
- `Purchase` — hat gekauft (immer mit Betrag und Währung);
- `Lead` — hat eine Anfrage hinterlassen;
- `Contact` — hat auf die Telefonnummer oder WhatsApp getippt.

## UTM-Tags: ein Etikett am Link
UTM-Tags sind ein kleiner Anhang an einem Link, der verrät, woher die Person kam. Dank ihnen wissen Google Analytics und Ihr CRM, dass genau diese Anzeige den Kunden gebracht hat. Die Anzeige hat ein Feld „URL parameters", in das Sie eine fertige Zeile einfügen können:

```
utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}
```

Meta ersetzt die geschweiften Klammern automatisch durch die Namen von Kampagne und Anzeige.

## Attribution: Wer bekommt die Anerkennung für den Verkauf
Jemand hat die Anzeige gesehen, sich drei Tage später daran erinnert und gekauft. War das der Verdienst der Anzeige? Die Regeln, die das entscheiden, heißen **Attribution**.

Was Sie 2026 über Meta wissen sollten:

- **Ein Kauf wird der Anzeige zugerechnet**, wenn die Person innerhalb von 7 Tagen nach einem Linkklick oder innerhalb von 1 Tag nach dem Ansehen der Anzeige gekauft hat.
- **Seit März 2026 zählt als „Klick" nur noch ein Linkklick.** Wenn jemand die Anzeige geliked oder gespeichert und dann gekauft hat, landet das in einer separaten Spalte „engage-through" und zählt nur innerhalb von 1 Tag. (offiziell)
- Dadurch zeigen Berichte weniger Käufe „aus Klicks". Das heißt nicht unbedingt, dass die Anzeigen schlechter geworden sind — es wird nur strenger gezählt.

## Warum die Zahlen nie übereinstimmen
Meta Ads Manager, Google Analytics und Ihr CRM stimmen fast nie überein. Jedes zählt nach eigenen Regeln, wie drei Zeugen desselben Ereignisses.

!!! tip "Wem Sie glauben sollten"
    Für Entscheidungen vertrauen Sie **echten Verkäufen**: Ihrem CRM, der Kasse, den Buchungen. Der Ads Manager eignet sich gut, um Anzeigen untereinander zu vergleichen: welche besser, welche schlechter ist.

Einfache Wege, um zu prüfen, ob Anzeigen wirken:

- Kunden fragen: „Wie sind Sie auf uns aufmerksam geworden?";
- einen eigenen Gutscheincode in den Anzeigen verwenden;
- Anzeigen eine Woche pausieren und schauen, ob die Verkäufe sinken (unter Berücksichtigung der Saison).

## Ein 10-Minuten-Check
- [ ] Öffnen Sie im Events Manager „Test events", gehen Sie den Weg eines Käufers auf Ihrer Website durch und prüfen Sie, ob jedes Event erscheint.
- [ ] Käufe werden nicht doppelt gezählt.
- [ ] Das Event, auf das Ihre Anzeigen optimieren, kommt an und ist nicht als eingeschränkt markiert.
- [ ] Vergleichen Sie einmal pro Woche die Leads im Ads Manager und in Ihrem CRM. Eine Abweichung über 30 % ist ein Grund, nach einem Problem zu suchen.

## Quellen
- [Search Engine Land — click and engage-through attribution](https://searchengineland.com/meta-introduces-click-and-engage-through-attribution-updates-470629)
- [Jon Loomer — How Meta Ads attribution works in 2026](https://www.jonloomer.com/meta-ads-attribution-2026/)
- [Dataslayer — attribution window changes, January 2026](https://www.dataslayer.ai/blog/meta-ads-attribution-window-removed-january-2026)
- [Digital Applied — click-through attribution change 2026](https://www.digitalapplied.com/blog/meta-ads-click-through-attribution-change-2026-what-changed)
- [Meta Business Help — measuring conversions on customer devices](https://www.facebook.com/business/help/4237575203200036)

Geprüft: Dezember 2026.

--8<-- "abbr-de.md"
