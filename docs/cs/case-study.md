---
description: "Příklad reklamní kampaně od začátku do konce: příprava, spuštění, chyby, testy a výsledky za dva měsíce s čísly."
---

# Aňina kampaň od začátku do konce

Jeden příklad od nastavení po výsledky za dva měsíce. Aňa a její dílna na svíčky jsou vymyšlené a čísla jsou ilustrační, ale chyby a rozhodnutí jsou typické. Jde o to ukázat, jak se sekce této báze skládají do skutečné práce.

## Výchozí bod
- Ručně dělané svíčky, web na WordPressu + WooCommerce, doručení po celém Maďarsku.
- Průměrná objednávka 35 €, náklady včetně dopravy 14 €, zisk z objednávky 21 €.
- Aňa je ochotná dát do reklamy až polovinu zisku: **zákazník smí stát nejvýš ~10 €**.
- Testovací rozpočet: 900 € na měsíc (30 € denně).

## Týden 0. Příprava
Aňa projde [nastavením od nuly](setup.md): portfolio, stránka, Instagram, reklamní účet v eurech, pixel přes plugin, CAPI, ověření domény.

**Chyba č. 1.** Pixel byl nainstalovaný, ale cookie lišta ho blokovala u všech, kdo neklikli na „Přijmout“. V „Testovacích událostech“ se nákup ukázal jen u Aňi samotné. Po připojení CAPI začaly události chodit.

**Vstupní stránka.** Místo hlavní stránky udělala stránku „Dárkové sady“ s cenou a dopravou na první obrazovce.

## Týden 1. Spuštění
- Kampaň „Prodeje“, Advantage+, široké publikum: Maďarsko, 22–60 let.
- Jedna sada reklam, 30 € denně, optimalizace na nákupy.
- Čtyři různé koncepty: „útulný večer“, „dárek pro kolegu do 40 €“, „jak vyrábím svíčky“ (proces), recenze zákaznice.

**Chyba č. 2.** Nechala zapnuté rozšíření lokality — část zobrazení odešla do Rakouska, kam nedoručuje. Odškrtla to a zkontrolovala rozpad podle regionu.

**Výsledek týdne:** utraceno 210 €, 14 nákupů → 15 € za zákazníka. Nad cílem, stav „Učení“.

## Týden 2. Trpělivost
Aňa nechá kampaň na pokoji. Vidí, že „dárek pro kolegu“ dostává nejvíc rozpočtu a nákupů, zatímco „proces“ skoro neutrácí.

**Výsledek:** 210 €, 19 nákupů → 11 €. Stav „Omezené učení“ — 50 nákupů týdně s tímto rozpočtem nedosáhne. Cena je přijatelná, takže se Aňa rozhodne s tímto stavem žít (viz [situace 6](09-problem-cases.md)).

## Týden 3. Nové nápady
V komentářích Aňa pořád vidí jednu otázku: „Jak dlouho hoří?“ Natočí nové video: „Tahle svíčka hoří 60 hodin. Ověřila jsem to“ — časosběr hořící svíčky.

Spustí ho v **samostatné testovací kampani** za 10 € denně, aby nerušila tu hlavní.

**Chyba č. 3.** Málem udělala 5 verzí stejného videa s různou barvou textu. Vzpomněla si, jak se podobné reklamy slučují ([nečekané věci](08-hidden.md)), a místo toho udělala jiný koncept — „rozbalování dárku“.

**Výsledek:** „60 hodin“ — zákazníci za 8 €. Přesune ho do hlavní kampaně pomocí ID příspěvku.

## Týden 4. Souhrn prvního měsíce
| | Hodnota |
|---|---|
| Utraceno | 900 € |
| Nákupy (Správce reklam) | 78 |
| Nákupy (WooCommerce, s UTM z reklamy) | 71 |
| Cena za zákazníka (podle dat obchodu) | 12,7 € |
| Tržby | 2 485 € |

Cena za zákazníka je trochu nad cílem. Ale 12 zákazníků si během měsíce objednalo znovu — zákazník tedy časem přinese víc než jedna objednávka.

## Měsíc 2. Růst
- Rozpočet hlavní kampaně: +20 % každé 3 dny, z 30 na 50 € denně.
- Každé 2 týdny — 2 nové koncepty. Jeden natočí místní tvůrkyně a běží jako **partnerská reklama**.
- V listopadu zdražila zobrazení ([situace 10](09-problem-cases.md)). Aňa nepanikaří a přidá nabídku: „dárkové balení zdarma do 20. prosince“.

**Výsledek druhého měsíce:** 1 400 €, 128 nákupů podle dat obchodu → 10,9 € za zákazníka.

## Poučení
1. Měření kontrolujte před spuštěním, ne potom.
2. První týden na kampaň nesahejte, i když jste nervózní.
3. Nápady na videa leží v komentářích zákazníků.
4. Nové nápady testujte zvlášť, ne úpravami fungující kampaně.
5. Věřte datům svého obchodu, ne jen Správci reklam.

## Zdroje
Jde o vymyšlený příklad. Pravidla, na kterých stojí, i se zdroji, jsou popsaná v příslušných sekcích báze.

Ověřeno: listopad 2026.

--8<-- "abbr-cs.md"
