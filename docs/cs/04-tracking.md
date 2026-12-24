---
description: "Měření reklam Meta: pixel, Conversions API, deduplikace, UTM parametry a atribuce 2026. Proč se čísla ve Správci reklam a v CRM liší."
---

# Měření: jak poznat, že reklama funguje

## Proč se tím trápit
Představte si, že učíte psa povely, ale nevidíte, jestli poslechl. Pamlsky rozdáváte náhodně. Pes se nic nenaučí.

Stejné je to s reklamním robotem. Když nevidí, kdo z lidí, kteří reklamu viděli, opravdu nakoupil, neví, koho hledat dál. **Měření** je způsob, jak robotovi říct: „tenhle člověk nakoupil — najdi víc takových“.

## Dvě nutnosti
**Meta Pixel**
: malý kus kódu na webu. Všímá si, co lidé dělají: otevřou stránku, přidají do košíku, nakoupí.

**Conversions API (CAPI)**
: totéž, ale data jdou přímo ze serveru vašeho webu, ne z prohlížeče.

Proč obojí? Prohlížeče část informací ztrácejí: iPhony omezují sledování, mnoho lidí používá blokátory reklam a v Evropě mohou lidé odmítnout cookies. Pixel a CAPI dohromady vidí mnohem víc. Pro weby na WordPressu existují hotové pluginy (oficiální od Mety, Stape, PixelYourSite).

Nastavení pixelu „Měřit konverze na zařízeních zákazníků“ (od listopadu 2026) není pro lidi v EU a Velké Británii aktivní, takže reklamu v Česku ani Maďarsku neovlivňuje. (oficiálně)

!!! warning "Aby se nic nepočítalo dvakrát"
    Když nákup nahlásí pixel i server, Meta musí vědět, že jde o jeden nákup. Proto musí obě zprávy nést stejné číslo události (`event_id`). Pluginy to obvykle řeší samy, ale vyplatí se to zkontrolovat.

## Které akce sledovat
Meta má standardní sadu „událostí“. Nejužitečnější:

- `PageView` — otevřel stránku;
- `ViewContent` — prohlédl si produkt;
- `AddToCart` — přidal do košíku;
- `InitiateCheckout` — začal objednávku;
- `Purchase` — nakoupil (vždy s částkou a měnou);
- `Lead` — nechal poptávku;
- `Contact` — klepl na telefonní číslo nebo WhatsApp.

## UTM značky: štítek na odkazu
UTM značky jsou malý ocásek na odkazu, který říká, odkud člověk přišel. Díky nim Google Analytics i vaše CRM vědí, že zákazníka přivedla právě tahle reklama. V reklamě je pole „Parametry URL“, kam můžete vložit hotový řádek:

```
utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}
```

Meta složené závorky automaticky nahradí názvy kampaně a reklamy.

## Atribuce: komu připsat prodej
Někdo viděl reklamu, za tři dny si na ni vzpomněl a nakoupil. Byla to zásluha reklamy? Pravidla, která o tom rozhodují, se jmenují **atribuce**.

Co vědět o Metě v roce 2026:

- **Nákup se připíše reklamě**, pokud člověk nakoupil do 7 dní po kliknutí na odkaz, nebo do 1 dne po zhlédnutí reklamy.
- **Od března 2026 je „kliknutí“ jen kliknutí na odkaz.** Když někdo dal reklamě To se mi líbí nebo si ji uložil a pak nakoupil, jde to do samostatného sloupce „engage-through“ a počítá se jen do 1 dne. (oficiálně)
- Proto přehledy ukazují méně nákupů „z kliknutí“. Neznamená to nutně, že se reklama zhoršila — jen se přísněji počítá.

## Proč čísla nikdy nesedí
Správce reklam Meta, Google Analytics a vaše CRM se skoro nikdy neshodnou. Každý počítá podle svých pravidel, jako tři svědci stejné události.

!!! tip "Komu věřit"
    Při rozhodování věřte **skutečným prodejům**: CRM, pokladně, rezervacím. Správce reklam je dobrý na porovnání reklam mezi sebou: která je lepší, která horší.

Jednoduché způsoby, jak ověřit, že reklama funguje:

- ptejte se zákazníků „jak jste se o nás dozvěděli?“;
- použijte v reklamě samostatný promo kód;
- na týden reklamu zastavte a sledujte, jestli prodeje klesnou (s ohledem na sezónu).

## Kontrola za 10 minut
- [ ] Ve Správci událostí otevřete „Testovací události“, projděte na webu cestu kupujícího a ověřte, že se každá událost ukáže.
- [ ] Nákupy nejsou zdvojené.
- [ ] Událost, na kterou reklama optimalizuje, přichází a není označená jako omezená.
- [ ] Jednou týdně porovnejte poptávky ve Správci reklam a v CRM. Rozdíl nad 30 % je důvod hledat problém.

## Zdroje
- [Search Engine Land — click and engage-through attribution](https://searchengineland.com/meta-introduces-click-and-engage-through-attribution-updates-470629)
- [Jon Loomer — How Meta Ads attribution works in 2026](https://www.jonloomer.com/meta-ads-attribution-2026/)
- [Dataslayer — attribution window changes, January 2026](https://www.dataslayer.ai/blog/meta-ads-attribution-window-removed-january-2026)
- [Digital Applied — click-through attribution change 2026](https://www.digitalapplied.com/blog/meta-ads-click-through-attribution-change-2026-what-changed)
- [Meta Business Help — measuring conversions on customer devices](https://www.facebook.com/business/help/4237575203200036)

Ověřeno: prosinec 2026.

--8<-- "abbr-cs.md"
