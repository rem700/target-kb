---
description: "Cómo configurar anuncios de Meta desde cero: portfolio comercial, página, Instagram, cuenta publicitaria, píxel, CAPI y verificación de dominio."
---

# Configuración desde cero

Antes de tu primer anuncio necesitas montar el «kit»: una cuenta comercial, una página, Instagram, una cuenta publicitaria, el pago y un píxel. El orden importa: si te saltas un paso, luego las cosas empiezan a «no conectarse». Lleva 30–60 minutos.

!!! tip "Por qué tan complicado"
    El botón Boost (Promocionar) de Instagram funciona sin nada de esto. Pero sin un portfolio comercial no tienes un Ads Manager completo, ni píxel, ni acceso para quien te ayuda, ni protección contra perder la cuenta. Configurarlo bien una vez sale más barato que rescatarlo después.

## Qué necesitarás
- Un perfil personal de Facebook (real, a tu nombre, no recién creado: los perfiles nuevos «vacíos» se bloquean con más frecuencia).
- Un correo de trabajo al que tengas acceso seguro.
- Instagram cambiado a cuenta profesional (Business o Creator).
- Una web (si los anuncios llevarán allí) y acceso a su configuración.
- Una tarjeta bancaria a nombre de la empresa o al tuyo.

## Paso 1. Portfolio comercial
Es la «carpeta» que lo contiene todo: páginas, Instagram, cuentas publicitarias, píxeles y personas con acceso.

1. Entra en business.facebook.com y crea un portfolio comercial.
2. Introduce el nombre del negocio, tu nombre y tu correo de trabajo.
3. Confirma el correo con el enlace del mensaje: el portfolio no está activo del todo hasta que lo hagas.

## Paso 2. Página de Facebook
Los anuncios de Instagram también se muestran «en nombre de» una página de Facebook, así que necesitas una.

- Crea la página dentro del portfolio (así le pertenece desde el principio) o añade una que ya exista.
- Asegúrate de que la página es **propiedad** de tu portfolio y no está atascada en un perfil personal o con un antiguo colaborador externo.

## Paso 3. Instagram
1. En la app de Instagram, cambia a cuenta profesional si aún no lo has hecho.
2. Conecta Instagram a la página de Facebook (configuración de la página → Cuentas vinculadas → Instagram).
3. Comprueba que Instagram aparece en el portfolio comercial en "Instagram accounts" (cuentas de Instagram).

!!! warning "Una trampa habitual"
    Añadir Instagram al portfolio y conectarlo a la página son dos acciones distintas. Necesitas las dos.

## Paso 4. Cuenta publicitaria
1. En la configuración del portfolio, crea una cuenta publicitaria.
2. Elige con cuidado la **divisa y la zona horaria**: no se pueden cambiar después y tendrías que crear una cuenta nueva. Para Hungría tienen sentido los euros o los forintos y la zona horaria de Budapest.
3. Hazte administrador de la cuenta publicitaria.

## Paso 5. Pago
Añade un método de pago a la cuenta publicitaria. Cómo cobra Meta, qué opciones hay y cómo obtener facturas para tu empresa se explica en [Pagos, facturas e impuestos](billing.md).

## Paso 6. Píxel y CAPI
1. En Events Manager, crea un conjunto de datos (píxel).
2. Instálalo en tu web: en WordPress lo más fácil es un plugin (el oficial de Meta, PixelYourSite, Stape).
3. Conecta la Conversions API (a menudo con el mismo plugin).
4. Comprueba en "Test events" (eventos de prueba) que llegan los eventos. Más en [Seguimiento](04-tracking.md).

## Paso 7. Verificación del dominio
La verificación le dice a Meta que la web es tuya. Hay tres métodos: un registro DNS TXT, una metaetiqueta en la web o subir un archivo HTML a la raíz de la web. Lo más fácil es un registro DNS o una metaetiqueta mediante un plugin de SEO.

## Paso 8. Seguridad y accesos
- Autenticación en dos pasos para ti y para todos los que tengan acceso.
- Un **segundo administrador del portfolio**, alguien de confianza. Si tu perfil se bloquea o lo hackean, sin un segundo administrador puedes perderlo todo.
- Da acceso a los colaboradores externos como **socios**, con permisos solo para la cuenta publicitaria que necesitan, en lugar de hacerlos administradores del portfolio.
- La verificación del negocio no es obligatoria para empezar, pero puede ser necesaria para algunas funciones y límites más altos.

## Checklist final
- [ ] Portfolio comercial creado, correo confirmado
- [ ] Página de Facebook propiedad del portfolio
- [ ] Instagram profesional, conectado a la página y al portfolio
- [ ] Cuenta publicitaria creada con la divisa y la zona horaria correctas
- [ ] Método de pago añadido, datos de la empresa y número de IVA introducidos (si lo tienes)
- [ ] Píxel y CAPI funcionando, eventos visibles en "Test events"
- [ ] Dominio verificado
- [ ] Autenticación en dos pasos activada, segundo administrador añadido

## Fuentes
- [Meta for Developers: domain verification](https://developers.facebook.com/documentation/sharing/domain-verification/verifying-your-domain)
- [Shopify: setting up a Meta business portfolio step by step](https://www.shopify.com/au/blog/business-manager-facebook)
- [Leadsie: what you need to run Meta ads](https://www.leadsie.com/blog/meta-ads-prerequisites)

Revisado: noviembre 2026.

--8<-- "abbr-es.md"
