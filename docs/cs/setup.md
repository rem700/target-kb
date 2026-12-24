---
description: "Jak nastavit reklamu Meta od nuly: firemní portfolio, stránka, Instagram, reklamní účet, pixel, Conversions API a ověření domény krok za krokem."
---

# Nastavení od nuly

Před první reklamou musíte poskládat „sadu“: firemní účet, stránku, Instagram, reklamní účet, platbu a pixel. Na pořadí záleží: přeskočte krok a později se věci „nepropojí“. Zabere to 30–60 minut.

!!! tip "Proč tak složitě"
    Tlačítko Propagovat (Boost) v Instagramu funguje i bez tohohle všeho. Ale bez firemního portfolia nemáte pořádného Správce reklam, pixel, přístupy pro pomocníky ani ochranu před ztrátou účtu. Jednou to nastavit správně je levnější než to pak zachraňovat.

## Co budete potřebovat
- Osobní profil na Facebooku (skutečný, na vaše jméno, ne úplně nový — čerstvé „prázdné“ profily se blokují častěji).
- Pracovní e-mail, ke kterému máte jistý přístup.
- Instagram přepnutý na profesionální účet (Firma nebo Autor).
- Web (pokud na něj reklama povede) a přístup k jeho nastavení.
- Platební kartu na firmu nebo na vaše jméno.

## Krok 1. Firemní portfolio
Je to „složka“, ve které je všechno: stránky, Instagram, reklamní účty, pixely, lidé s přístupem.

1. Jděte na business.facebook.com a vytvořte firemní portfolio.
2. Zadejte název firmy, své jméno a pracovní e-mail.
3. Potvrďte e-mail odkazem ve zprávě — dokud to neuděláte, portfolio není plně aktivní.

## Krok 2. Stránka na Facebooku
Reklama na Instagramu se také zobrazuje „jménem“ stránky na Facebooku, takže ji potřebujete.

- Vytvořte stránku uvnitř portfolia (pak mu od začátku patří) nebo přidejte existující.
- Ověřte, že stránku **vlastní** vaše portfolio a nevisí na osobním profilu nebo u bývalého dodavatele.

## Krok 3. Instagram
1. V aplikaci Instagram přepněte na profesionální účet, pokud jste to ještě neudělali.
2. Propojte Instagram se stránkou na Facebooku (nastavení stránky → Propojené účty → Instagram).
3. Zkontrolujte, že se Instagram objevil ve firemním portfoliu v „Účtech na Instagramu“.

!!! warning "Častá past"
    Přidat Instagram do portfolia a propojit ho se stránkou jsou dvě různé akce. Potřebujete obě.

## Krok 4. Reklamní účet
1. V nastavení portfolia vytvořte reklamní účet.
2. Pečlivě zvolte **měnu a časové pásmo**: později je změnit nejde a museli byste založit nový účet. Pro Česko dávají smysl koruny nebo eura a pražské časové pásmo.
3. Nastavte se jako správce reklamního účtu.

## Krok 5. Platba
Přidejte do reklamního účtu platební metodu. Jak Meta účtuje, jaké jsou možnosti a jak získat faktury na firmu, popisuje sekce [Platby, faktury a daně](billing.md).

## Krok 6. Pixel a CAPI
1. Ve Správci událostí vytvořte datovou sadu (pixel).
2. Nainstalujte ho na web: u WordPressu je nejjednodušší plugin (oficiální od Mety, PixelYourSite, Stape).
3. Připojte Conversions API (často stejným pluginem).
4. V „Testovacích událostech“ ověřte, že události přicházejí. Více v sekci [Měření](04-tracking.md).

## Krok 7. Ověření domény
Ověření řekne Metě, že web je váš. Jsou tři způsoby: TXT záznam v DNS, meta tag na webu, nebo nahrání HTML souboru do kořene webu. Nejjednodušší je DNS záznam nebo meta tag přes SEO plugin.

## Krok 8. Zabezpečení a přístupy
- Dvoufázové ověření pro vás i každého s přístupem.
- **Druhý správce portfolia** — někdo, komu věříte. Když vám zablokují nebo hacknou profil, bez druhého správce můžete přijít o všechno.
- Dodavatelům dávejte přístup jako **partnerům** s právy jen k potřebnému reklamnímu účtu, ne jako správcům portfolia.
- Ověření firmy není ke startu nutné, ale může být potřeba pro některé funkce a vyšší limity.

## Závěrečný kontrolní seznam
- [ ] Firemní portfolio vytvořené, e-mail potvrzený
- [ ] Stránku na Facebooku vlastní portfolio
- [ ] Instagram je profesionální, propojený se stránkou i s portfoliem
- [ ] Reklamní účet vytvořený se správnou měnou a časovým pásmem
- [ ] Platební metoda přidaná, firemní údaje a DIČ zadané (pokud ho máte)
- [ ] Pixel a CAPI fungují, události jsou vidět v „Testovacích událostech“
- [ ] Doména ověřená
- [ ] Dvoufázové ověření zapnuté, druhý správce přidaný

## Zdroje
- [Meta for Developers: domain verification](https://developers.facebook.com/documentation/sharing/domain-verification/verifying-your-domain)
- [Shopify: setting up a Meta business portfolio step by step](https://www.shopify.com/au/blog/business-manager-facebook)
- [Leadsie: what you need to run Meta ads](https://www.leadsie.com/blog/meta-ads-prerequisites)

Ověřeno: listopad 2026.

--8<-- "abbr-cs.md"
