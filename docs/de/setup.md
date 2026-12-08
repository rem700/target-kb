---
description: "Meta-Werbung von null einrichten: Business-Portfolio, Seite, Instagram, Werbekonto, Pixel, Conversions API, Domain-Verifizierung Schritt für Schritt."
---

# Einrichtung von null

Vor Ihrer ersten Anzeige müssen Sie das „Set" zusammenstellen: ein Business-Konto, eine Seite, Instagram, ein Werbekonto, eine Zahlungsmethode und einen Pixel. Die Reihenfolge ist wichtig: Wenn Sie einen Schritt überspringen, „verbindet sich" später etwas nicht. Das dauert 30–60 Minuten.

!!! tip "Warum so kompliziert"
    Der Boost-Button in Instagram funktioniert auch ohne all das. Aber ohne Business-Portfolio haben Sie keinen richtigen Ads Manager, keinen Pixel, keinen Zugang für Helfer und keinen Schutz vor dem Verlust des Kontos. Es einmal richtig einzurichten ist günstiger, als es später zu retten.

## Was Sie brauchen
- Ein persönliches Facebook-Profil (echt, auf Ihren Namen, nicht ganz neu — frische „leere" Profile werden öfter gesperrt).
- Eine geschäftliche E-Mail-Adresse, auf die Sie sicher Zugriff haben.
- Instagram auf ein professionelles Konto umgestellt (Business oder Creator).
- Eine Website (falls die Anzeigen dorthin führen) und Zugriff auf ihre Einstellungen.
- Eine Bankkarte auf den Namen der Firma oder auf Ihren Namen.

## Schritt 1. Business-Portfolio
Das ist der „Ordner", der alles enthält: Seiten, Instagram, Werbekonten, Pixel, Personen mit Zugriff.

1. Gehen Sie auf business.facebook.com und erstellen Sie ein Business-Portfolio.
2. Geben Sie den Unternehmensnamen, Ihren Namen und Ihre geschäftliche E-Mail-Adresse ein.
3. Bestätigen Sie die E-Mail-Adresse über den Link in der Nachricht — vorher ist das Portfolio nicht vollständig aktiv.

## Schritt 2. Facebook-Seite
Instagram-Anzeigen werden ebenfalls „im Namen" einer Facebook-Seite ausgespielt, deshalb brauchen Sie eine.

- Erstellen Sie die Seite innerhalb des Portfolios (dann gehört sie ihm von Anfang an) oder fügen Sie eine bestehende hinzu.
- Achten Sie darauf, dass die Seite Ihrem Portfolio **gehört** und nicht an einem persönlichen Profil oder bei einem ehemaligen Dienstleister hängt.

## Schritt 3. Instagram
1. Stellen Sie in der Instagram-App auf ein professionelles Konto um, falls noch nicht geschehen.
2. Verbinden Sie Instagram mit der Facebook-Seite (Seiteneinstellungen → Verknüpfte Konten → Instagram).
3. Prüfen Sie, ob Instagram im Business-Portfolio unter „Instagram accounts" erscheint.

!!! warning "Eine häufige Falle"
    Instagram zum Portfolio hinzufügen und es mit der Seite verbinden sind zwei verschiedene Schritte. Sie brauchen beide.

## Schritt 4. Werbekonto
1. Erstellen Sie in den Portfolio-Einstellungen ein Werbekonto.
2. Wählen Sie **Währung und Zeitzone** sorgfältig: Sie lassen sich später nicht ändern, und Sie müssten ein neues Konto anlegen. Für Ungarn sind Euro oder Forint und die Zeitzone Budapest sinnvoll.
3. Machen Sie sich selbst zum Admin des Werbekontos.

## Schritt 5. Zahlung
Fügen Sie dem Werbekonto eine Zahlungsmethode hinzu. Wie Meta abbucht, welche Optionen es gibt und wie Sie Rechnungen für Ihre Firma bekommen, steht in [Zahlung, Rechnungen und Steuern](billing.md).

## Schritt 6. Pixel und CAPI
1. Erstellen Sie im Events Manager ein Dataset (Pixel).
2. Installieren Sie es auf Ihrer Website: Bei WordPress geht das am einfachsten mit einem Plugin (das offizielle von Meta, PixelYourSite, Stape).
3. Verbinden Sie die Conversions API (oft mit demselben Plugin).
4. Prüfen Sie unter „Test events", ob Events ankommen. Mehr dazu in [Tracking](04-tracking.md).

## Schritt 7. Domain-Verifizierung
Die Verifizierung zeigt Meta, dass die Website Ihnen gehört. Es gibt drei Methoden: einen DNS-TXT-Eintrag, ein Meta-Tag auf der Website oder das Hochladen einer HTML-Datei in das Stammverzeichnis der Website. Ein DNS-Eintrag oder ein Meta-Tag über ein SEO-Plugin ist am einfachsten.

## Schritt 8. Sicherheit und Zugriff
- Zwei-Faktor-Authentifizierung für Sie und alle mit Zugriff.
- Ein **zweiter Portfolio-Admin** — jemand, dem Sie vertrauen. Wird Ihr Profil gesperrt oder gehackt, können Sie ohne zweiten Admin alles verlieren.
- Geben Sie Dienstleistern Zugriff als **Partner** mit Rechten nur für das Werbekonto, das sie brauchen, statt sie zu Portfolio-Admins zu machen.
- Eine Unternehmensverifizierung ist für den Start nicht nötig, kann aber für manche Funktionen und höhere Limits erforderlich sein.

## Abschließende Checkliste
- [ ] Business-Portfolio erstellt, E-Mail-Adresse bestätigt
- [ ] Facebook-Seite gehört dem Portfolio
- [ ] Instagram ist professionell, mit der Seite und dem Portfolio verbunden
- [ ] Werbekonto mit richtiger Währung und Zeitzone erstellt
- [ ] Zahlungsmethode hinzugefügt, Firmendaten und USt-IdNr. eingetragen (falls vorhanden)
- [ ] Pixel und CAPI funktionieren, Events sind unter „Test events" sichtbar
- [ ] Domain verifiziert
- [ ] Zwei-Faktor-Authentifizierung an, zweiter Admin hinzugefügt

## Quellen
- [Meta for Developers: domain verification](https://developers.facebook.com/documentation/sharing/domain-verification/verifying-your-domain)
- [Shopify: setting up a Meta business portfolio step by step](https://www.shopify.com/au/blog/business-manager-facebook)
- [Leadsie: what you need to run Meta ads](https://www.leadsie.com/blog/meta-ads-prerequisites)

Geprüft: November 2026.

--8<-- "abbr-de.md"
