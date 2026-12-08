---
description: "Seguimiento de anuncios en Meta: píxel, API de conversiones, deduplicación, UTM y atribución 2026. Por qué no cuadran Ads Manager y el CRM."
---

# Seguimiento: cómo saber si los anuncios funcionan

## Para qué sirve
Imagina enseñar órdenes a un perro sin poder ver si obedece. Repartes premios al azar. El perro no aprende nada.

Lo mismo pasa con el robot de anuncios. Si no puede ver cuáles de las personas que vieron el anuncio compraron de verdad, no sabe a quién buscar después. El **seguimiento** es la forma de decirle al robot: «esta persona compró, encuéntrame más como ella».

## Dos imprescindibles
**Meta Pixel**
: un pequeño fragmento de código en tu web. Registra lo que hace la gente: abrir una página, añadir al carrito, comprar.

**Conversions API (CAPI)**
: lo mismo, pero los datos llegan directamente desde el servidor de tu web en lugar de desde el navegador.

¿Por qué los dos? Los navegadores pierden parte de la información: los iPhone limitan el seguimiento, mucha gente usa bloqueadores de anuncios y en Europa se pueden rechazar las cookies. El píxel y la CAPI juntos ven mucho más. Las webs en WordPress tienen plugins listos para usar (el oficial de Meta, Stape, PixelYourSite).

El ajuste del píxel "Measure conversions on customer devices" (medir conversiones en los dispositivos de los clientes, desde noviembre de 2026) no está activo para personas de la UE y el Reino Unido, así que no afecta a los anuncios en Hungría. (oficial)

!!! warning "Para que nada se cuente dos veces"
    Si tanto el píxel como el servidor informan de una compra, Meta tiene que saber que es una sola compra. Para ello, los dos mensajes deben llevar el mismo número de evento (`event_id`). Los plugins suelen encargarse de esto, pero vale la pena comprobarlo.

## Qué acciones seguir
Meta tiene un conjunto estándar de «eventos». Los más útiles:

- `PageView`: abrió una página;
- `ViewContent`: vio un producto;
- `AddToCart`: añadió al carrito;
- `InitiateCheckout`: empezó el pago;
- `Purchase`: compró (siempre con importe y divisa);
- `Lead`: dejó una solicitud;
- `Contact`: pulsó el número de teléfono o WhatsApp.

## Etiquetas UTM: una etiqueta en el enlace
Las etiquetas UTM son una pequeña cola en el enlace que dice de dónde vino la persona. Gracias a ellas, Google Analytics y tu CRM saben que fue este anuncio concreto el que trajo al cliente. El anuncio tiene un campo "URL parameters" (parámetros de URL) donde puedes pegar una línea ya preparada:

```
utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}
```

Meta sustituye automáticamente las llaves por los nombres de la campaña y del anuncio.

## Atribución: a quién se atribuye la venta
Alguien vio el anuncio, se acordó tres días después y compró. ¿Fue mérito del anuncio? Las reglas que lo deciden se llaman **atribución**.

Qué saber sobre Meta en 2026:

- **Una compra se atribuye al anuncio** si la persona compró en los 7 días siguientes a hacer clic en un enlace, o en el día siguiente a ver el anuncio.
- **Desde marzo de 2026 un «clic» significa solo un clic en el enlace.** Si alguien dio «me gusta» o guardó el anuncio y luego compró, eso va a una columna aparte, "engage-through", y solo cuenta dentro de 1 día. (oficial)
- Como resultado, los informes muestran menos compras «por clics». Eso no significa necesariamente que los anuncios hayan empeorado: simplemente el recuento es más estricto.

## Por qué los números nunca coinciden
Meta Ads Manager, Google Analytics y tu CRM casi nunca están de acuerdo. Cada uno cuenta con sus propias reglas, como tres testigos del mismo suceso.

!!! tip "A quién creer"
    Para tomar decisiones, fíate de las **ventas reales**: tu CRM, la caja, las reservas. Ads Manager sirve para comparar anuncios entre sí: cuál es mejor y cuál peor.

Formas sencillas de comprobar si los anuncios funcionan:

- pregunta a los clientes «¿cómo nos conociste?»;
- usa un código promocional aparte en los anuncios;
- pausa los anuncios una semana y mira si bajan las ventas (teniendo en cuenta la temporada).

## Una comprobación de 10 minutos
- [ ] En Events Manager abre "Test events" (eventos de prueba), recorre el camino del comprador en tu web y asegúrate de que aparece cada evento.
- [ ] Las compras no se duplican.
- [ ] El evento para el que optimizan tus anuncios llega y no está marcado como restringido.
- [ ] Una vez por semana compara los contactos en Ads Manager y en tu CRM. Una diferencia de más del 30 % es motivo para buscar un problema.

## Fuentes
- [Search Engine Land — click and engage-through attribution](https://searchengineland.com/meta-introduces-click-and-engage-through-attribution-updates-470629)
- [Jon Loomer — How Meta Ads attribution works in 2026](https://www.jonloomer.com/meta-ads-attribution-2026/)
- [Dataslayer — attribution window changes, January 2026](https://www.dataslayer.ai/blog/meta-ads-attribution-window-removed-january-2026)
- [Digital Applied — click-through attribution change 2026](https://www.digitalapplied.com/blog/meta-ads-click-through-attribution-change-2026-what-changed)
- [Meta Business Help — measuring conversions on customer devices](https://www.facebook.com/business/help/4237575203200036)

Revisado: diciembre 2026.

--8<-- "abbr-es.md"
