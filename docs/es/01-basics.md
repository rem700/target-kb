---
description: "Lo básico de los anuncios de Meta: estructura de campañas, términos clave, CPM, CTR, CPA y ROAS, y cuánto puedes pagar por cliente."
---

# Lo básico y las cifras

## Cómo se construye un anuncio: tres pisos
Todo anuncio de Meta es como una matrioska de tres capas:

- **Campaña**: para qué hacemos todo esto. Por ejemplo, «quiero ventas».
- **Conjunto de anuncios**: a quién se lo mostramos, dónde y cuánto gastamos.
- **Anuncio**: lo que la gente ve realmente. Una imagen o un vídeo más texto.

!!! example "El ejemplo de Anya"
    Campaña «Venta de velas de Navidad» → conjunto de anuncios «Hungría, 22–55 años, 20 € al día» → tres anuncios: un vídeo encendiendo una vela; una foto de la caja de regalo; la opinión de una clienta.


```mermaid
flowchart LR
    K["Campaña<br/>objetivo"] --> G1["Conjunto de anuncios<br/>público, presupuesto, ubicaciones"]
    K --> G2["Conjunto de anuncios"]
    G1 --> A1["Anuncio<br/>vídeo + texto"]
    G1 --> A2["Anuncio"]
    G1 --> A3["Anuncio"]
```

## Minidiccionario: 10 palabras imprescindibles
**Optimización**
: lo que le pides al robot que encuentre. ¿Clics? ¿Leads? ¿Compras? Buscará exactamente eso.

**Aprendizaje**
: los primeros días tras el lanzamiento, mientras el robot averigua a quién mostrar los anuncios. Necesita unas 50 acciones objetivo por semana. Mientras aprende, los resultados suben y bajan: es normal.

**Frío, templado, caliente**
: el público frío nunca ha oído hablar de ti, el templado ha visitado tu perfil o tu web, el caliente casi ha comprado.

**Retargeting**
: anuncios que siguen a las personas que ya te visitaron. El motivo por el que esas zapatillas te «persiguen» por internet.

**Público similar (Lookalike)**
: «búscame personas parecidas a mis clientes». Ahora el robot lo hace de todos modos, así que rara vez lo necesitas por separado.

**Ubicación**
: dónde aparece el anuncio: feed, Reels, Stories, Threads.

**Frecuencia**
: cuántas veces, de media, una persona ha visto tu anuncio.

**Fatiga**
: cuando la gente ha visto el mismo anuncio demasiadas veces y deja de reaccionar. Como una canción que suena en la radio por décima vez en el día.

**Creatividad**
: la imagen o el vídeo del anuncio.

**Oferta**
: el trato en sí. «Vela artesanal» es un producto; «Vela + envoltorio de regalo gratis hasta el 20 de diciembre» es una oferta.

## Cifras que conviene entender
No te asustes con las siglas: cada una esconde una pregunta sencilla.

| Cifra | Pregunta sencilla | Cómo se calcula |
|---|---|---|
| **CPM** | ¿Cuánto cuesta mostrar el anuncio 1000 veces? | gasto / impresiones × 1000 |
| **CTR** | ¿Qué parte de la gente hizo clic? | clics / impresiones × 100 % |
| **CPC** | ¿Cuánto cuesta un clic? | gasto / clics |
| **CR** | ¿Qué parte de los visitantes de la web compró o dejó una solicitud? | leads / clics × 100 % |
| **CPA / CPL** | ¿Cuánto cuesta un cliente / un lead? | gasto / compras (leads) |
| **ROAS** | ¿Cuántos euros de ingresos trajo cada euro de publicidad? | ingresos / gasto |
| **Frecuencia** | ¿Cuántas veces ha visto una persona el anuncio? | impresiones / alcance |

Dos más para vídeo:

- **Hook rate**: cuántas personas vieron los 3 primeros segundos. Responde a «¿les enganchó el inicio?».
- **Hold rate**: cuántas de ellas siguieron viendo. Responde a «¿era interesante?».

## La cadena para encontrar problemas
Una persona pasa por: lo vio → hizo clic → visitó la web → compró. Cada paso tiene su cifra: **CPM → CTR → CR → CPA**. Si los resultados son malos, busca el paso en el que la gente «se cae».

- **Las impresiones son caras (CPM alto)**: la temporada (en diciembre todo el mundo se anuncia), un público demasiado estrecho o un anuncio aburrido.
- **Lo ven pero no hacen clic (CTR bajo)**: el anuncio no llama la atención o la oferta no interesa.
- **Hacen clic pero no compran**: algo falla en la web. Carga lenta, es incómoda en el móvil, el precio asusta o el formulario no funciona.
- **Dejan solicitudes pero no compran**: los leads son basura. Por ejemplo, gente que pulsó sin querer.

```mermaid
flowchart LR
    S["Lo vio<br/>CPM"] --> C["Hizo clic<br/>CTR"] --> V["Visitó la web<br/>CR"] --> B["Compró<br/>CPA"]
```

## Cuánto puedes gastar por cliente
Calcúlalo antes del lanzamiento; si no, no sabrás si los anuncios van bien o mal.

!!! example "Las cuentas de Anya"
    Una vela cuesta 30 €, fabricarla cuesta 12 €, así que Anya gana 18 € por vela. Está dispuesta a gastar la mitad en publicidad: **un cliente no debe costar más de 9 €.** Si los anuncios traen clientes a 6 €, genial. A 15 €, Anya pierde dinero.

Si recoges leads y vendes después: coste máximo por lead = coste máximo por cliente × la parte de los leads que acaban comprando.

## Cuánto dinero necesitas para empezar
El robot necesita unas 50 acciones a la semana para aprender. De ahí una estimación rápida:

**presupuesto diario ≥ coste de un resultado × 50 / 7**

Para Anya: 9 € × 50 / 7 ≈ 64 € al día. ¿Demasiado? Entonces pide al robot que busque una acción más frecuente, como «añadió al carrito» en lugar de «compró». Hay más acciones de ese tipo, así que el robot aprende más rápido.

## Fuentes
- [PPC Land — Meta: ad sets under 50 weekly conversions](https://ppc.land/meta-says-ad-sets-under-50-weekly-conversions-cost-28-more-per-purchase/)
- [Lebesgue — Facebook Ads learning phase](https://lebesgue.io/blog/facebook-ads-learning-phase/)
- [WordStream — Facebook Ads Benchmarks 2026](https://www.wordstream.com/blog/facebook-ads-benchmarks-2026)

Revisado: noviembre 2026.

--8<-- "abbr-es.md"
