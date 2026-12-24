---
description: "Základy reklamy Meta: jak je kampaň postavená, hlavní pojmy, CPM, CTR, CPA a ROAS a jak spočítat, kolik můžete zaplatit za zákazníka."
---

# Základy a čísla

## Jak je reklama postavená: tři patra
Každá reklama Meta je jako matrjoška se třemi vrstvami:

- **Kampaň**: proč to vůbec děláme. Třeba „chci prodeje“.
- **Sada reklam**: komu to ukazujeme, kde a kolik utrácíme.
- **Reklama**: co lidé skutečně uvidí. Obrázek nebo video plus text.

!!! example "Příklad Aňi"
    Kampaň „Vánoční prodej svíček“ → sada reklam „Maďarsko, věk 22–55, 20 € denně“ → tři reklamy: video zapalování svíčky; fotka dárkové krabičky; recenze zákaznice.


```mermaid
flowchart LR
    K["Kampaň<br/>cíl"] --> G1["Sada reklam<br/>publikum, rozpočet, umístění"]
    K --> G2["Sada reklam"]
    G1 --> A1["Reklama<br/>video + text"]
    G1 --> A2["Reklama"]
    G1 --> A3["Reklama"]
```

## Mini slovníček: 10 slov, bez kterých to nejde
**Optimalizace**
: co má robot hledat. Kliknutí? Poptávky? Nákupy? Bude hledat přesně to.

**Učení**
: první dny po spuštění, kdy robot zjišťuje, komu reklamu ukazovat. Potřebuje zhruba 50 cílových akcí týdně. Během učení výsledky skáčou — to je normální.

**Studení, teplí, horcí**
: studení o vás nikdy neslyšeli, teplí navštívili váš profil nebo web, horcí skoro nakoupili.

**Retargeting**
: reklama, která sleduje lidi, kteří už u vás byli. Proto vás ty tenisky „pronásledují“ po celém internetu.

**Podobné publikum (lookalike)**
: „najdi mi lidi podobné mým zákazníkům“. Robot to teď dělá i tak, takže samostatně ho potřebujete jen zřídka.

**Umístění**
: kde se reklama zobrazí: feed, Reels, Stories, Threads.

**Frekvence**
: kolikrát v průměru jeden člověk vaši reklamu viděl.

**Únava**
: když lidé viděli stejnou reklamu příliš často a přestali reagovat. Jako písnička, kterou rádio dnes hraje podesáté.

**Kreativa**
: obrázek nebo video v reklamě.

**Nabídka**
: samotná nabídka. „Ručně dělaná svíčka“ je produkt; „Svíčka + dárkové balení zdarma do 20. prosince“ je nabídka.

## Čísla, kterým stojí za to rozumět
Zkratek se nebojte — za každou je jednoduchá otázka.

| Číslo | Jednoduchá otázka | Jak se počítá |
|---|---|---|
| **CPM** | Kolik stojí ukázat reklamu 1000krát? | útraty / zobrazení × 1000 |
| **CTR** | Jaký podíl lidí klikl? | kliknutí / zobrazení × 100 % |
| **CPC** | Kolik stojí jedno kliknutí? | útraty / kliknutí |
| **CR** | Jaký podíl návštěvníků webu nakoupil nebo nechal poptávku? | poptávky / kliknutí × 100 % |
| **CPA / CPL** | Kolik stojí jeden zákazník / jedna poptávka? | útraty / nákupy (poptávky) |
| **ROAS** | Kolik eur tržeb přineslo každé euro za reklamu? | tržby / útraty |
| **Frekvence** | Kolikrát člověk reklamu viděl? | zobrazení / dosah |

Další dvě pro video:

- **Hook rate**: kolik lidí zhlédlo první 3 sekundy. Odpovídá na „zaujal je začátek?“
- **Hold rate**: kolik z nich koukalo dál. Odpovídá na „bylo to zajímavé?“

## Řetězec pro hledání problémů
Člověk projde: viděl → klikl → přišel na web → nakoupil. Každý krok má své číslo: **CPM → CTR → CR → CPA**. Když jsou výsledky špatné, najděte krok, kde lidé „odpadají“.

- **Zobrazení jsou drahá (vysoké CPM)**: sezóna (v prosinci inzeruje každý), příliš úzké publikum, nebo nudná reklama.
- **Vidí, ale neklikají (nízké CTR)**: reklama nezaujme nebo nabídka není zajímavá.
- **Klikají, ale nenakupují**: něco je špatně na webu. Pomalu se načítá, je nepohodlný na telefonu, cena lidi straší, nebo je rozbitý formulář.
- **Nechávají poptávky, ale nenakupují**: poptávky jsou odpad. Lidé třeba klepli omylem.

```mermaid
flowchart LR
    S["Viděl<br/>CPM"] --> C["Klikl<br/>CTR"] --> V["Přišel na web<br/>CR"] --> B["Nakoupil<br/>CPA"]
```

## Kolik můžete utratit za zákazníka
Spočítejte si to před spuštěním, jinak nebudete vědět, jestli se reklamě daří, nebo ne.

!!! example "Počítáme pro Aňu"
    Svíčka stojí 30 €, výroba 12 €, takže Aňa na svíčce vydělá 18 €. Polovinu z toho je ochotná dát do reklamy: **jeden zákazník smí stát nejvýš 9 €.** Když reklama přivádí zákazníky za 6 € — skvělé. Za 15 € — Aňa prodělává.

Pokud sbíráte poptávky a prodáváte později: max. cena za poptávku = max. cena za zákazníka × podíl poptávek, ze kterých se stanou nákupy.

## Kolik peněz potřebujete na start
Robot potřebuje k učení zhruba 50 akcí týdně. Odtud rychlý odhad:

**denní rozpočet ≥ cena jednoho výsledku × 50 / 7**

Pro Aňu: 9 € × 50 / 7 ≈ 64 € denně. Moc? Pak chtějte po robotovi častější akci, třeba „přidal do košíku“ místo „nakoupil“. Těch je víc, takže se robot učí rychleji.

## Zdroje
- [PPC Land — Meta: ad sets under 50 weekly conversions](https://ppc.land/meta-says-ad-sets-under-50-weekly-conversions-cost-28-more-per-purchase/)
- [Lebesgue — Facebook Ads learning phase](https://lebesgue.io/blog/facebook-ads-learning-phase/)
- [WordStream — Facebook Ads Benchmarks 2026](https://www.wordstream.com/blog/facebook-ads-benchmarks-2026)

Ověřeno: listopad 2026.

--8<-- "abbr-cs.md"
