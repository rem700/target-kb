---
description: "Públicos templados y embudo: públicos personalizados de Meta (web, Instagram, vídeo), periodos de retención y cuándo tiene sentido el retargeting."
---

# Públicos templados y el embudo

No todo el mundo está igual de preparado para comprar. Unos te ven por primera vez y otros han visitado tu web tres veces. El embudo es una forma sencilla de pensar en esto.

```mermaid
flowchart TD
    A["Frío<br/>no te conocen"] -->|vieron un anuncio| B["Templado<br/>vieron un vídeo, visitaron el perfil"]
    B -->|visitaron la web| C["Caliente<br/>vieron un producto, lo añadieron al carrito"]
    C -->|compraron| D["Clientes"]
    D -->|compra repetida| D
```

## Qué ha cambiado en 2026
Antes, cada etapa tenía su propia campaña. Ahora el piloto automático Advantage+ muestra los anuncios tanto a gente nueva como a gente templada, así que **el retargeting separado hace falta con menos frecuencia**. (práctica)

Pero sigues necesitando tus propios públicos:

- **para exclusiones**: no muestres un anuncio de "¿es tu primera vez aquí?" a quien ya ha comprado;
- **como sugerencia** para el robot;
- **para una oferta aparte**: cuando tienes algo especial que contar a la gente templada;
- **para los informes**: los segmentos de público muestran cuánto dinero va a personas que ya te conocen ([Cosas poco evidentes](08-hidden.md)).

## Qué públicos personalizados puedes crear
"Audiences" (Públicos) en Ads Manager → "Create audience" (Crear público) → "Custom audience" (Público personalizado).

| Fuente | Quién está dentro | Cuánto tiempo se guarda |
|---|---|---|
| Web (píxel) | Visitantes de la web, páginas concretas, quienes añadieron al carrito | hasta 180 días; compradores hasta 730 días |
| Cuenta de Instagram | Visitaron el perfil, interactuaron, enviaron un mensaje directo | hasta 365 días |
| Página de Facebook | Interactuaron con la Página | hasta 365 días |
| Vídeo | Vieron el 25 %, 50 %, 75 % o 95 % de un vídeo | hasta 365 días |
| Formularios instantáneos | Abrieron o enviaron un formulario | hasta 90 días |
| Lista de clientes | Un archivo subido con correos y teléfonos | hasta que lo borres |

Sube listas de clientes solo de acuerdo con el RGPD: debe existir una base legal para ese tratamiento de datos.

## Conjuntos listos para usar
Ponles nombres claros, por ejemplo "WEB-carrito-14d" o "IG-interaccion-90d".

- **Carrito sin compra, 7–14 días**: los más calientes.
- **Vieron un producto, 30 días**.
- **Vieron el 50 %+ de un vídeo, 90 días**: templados.
- **Interactuaron con Instagram, 180 días**.
- **Compradores, 180 días**: para excluirlos o para ventas repetidas.

## Cuándo tiene sentido una campaña aparte para la gente templada
- Tienes una **oferta especial**: "vuelve: envío gratis", "miraste el set: aquí tienes sus reseñas".
- Un **ciclo de decisión largo**: un servicio caro, un evento. Necesitas recordatorios, respuestas a objeciones, reseñas.
- **Ventas repetidas**: consumibles, productos de temporada. A los compradores, a los 2–3 meses: "toca reponer".

Los públicos templados son pequeños. Mantén su presupuesto bajo; la frecuencia sube rápido. Asegúrate de que los anuncios no se conviertan en acoso: por encima de 3–4 impresiones por persona a la semana, la gente empieza a molestarse. (práctica)

## Qué mostrar en cada etapa
| Etapa | Qué necesita la persona | Ejemplo de Anya |
|---|---|---|
| Frío | Un gancho, mostrar el valor | "Esta vela dura 60 horas" |
| Templado | Confianza, detalles | El proceso de elaboración, reseñas |
| Caliente | Eliminar las últimas dudas | Envío, devoluciones, "quedan 5 sets" (si es verdad) |
| Clientes | Un motivo para volver | Nuevos aromas, un set de temporada |

## Fuentes
- [Meta for Developers: website custom audiences](https://developers.facebook.com/documentation/ads-commerce/marketing-api/audiences/guides/website-custom-audiences)
- [Common Thread: purchaser audience retention of 730 days](https://commonthreadco.com/blogs/coachs-corner/meta-purchase-audience-730-days-ecommerce)
- [Benly: custom audience types and retention](https://benly.ai/learn/meta-ads/custom-audiences-guide)
- [Shopify: retargeting and custom audiences](https://shopify.co.nz/guides/facebook-advertising/retargeting-and-custom-audiences)

Revisado: noviembre 2026.

--8<-- "abbr-es.md"
