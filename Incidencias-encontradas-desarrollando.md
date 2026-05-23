# Incidencias

Aquí recojo las incidencias más relevantes que surgieron durante el
desarrollo y cómo las resolví.

## Error en producción: `t.map is not a function`

**Problema:** Al desplegar por primera vez, todas las vistas de listados
(hoteles, vuelos, actividades, paquetes) dejaban de funcionar en
producción aunque en local iban bien. En consola aparecía el error
`TypeError: t.map is not a function`.

**Causa:** El hook `useLiveResource` devolvía `data || []` para asegurarse
de que siempre hubiera un array. El problema es que cuando la API
devuelve un objeto (por ejemplo en respuestas de error), `data || []`
dejaba pasar ese objeto, y luego `.map()` sobre un
objeto no funciona.

**Solución:** Cambié la condición a `Array.isArray(data) ? data : []`
en todos los hooks de datos. También añadí la misma comprobación en
`useFilter.js` y en los useMemo de cada hook de datos.

## `useItemDetail` devolvía array vacío

**Problema:** Después de arreglar el error anterior, las vistas de
detalle (hotel, vuelo, actividad) dejaban de mostrar información.

**Causa:** `useItemDetail` usaba `useLiveResource` internamente, y el
cambio que hice para que siempre devolviera un array rompía las
respuestas de detalle, que son objetos individuales, no arrays.

**Solución:** Reescribí `useItemDetail` usando `useQuery` directamente
de React Query, sin pasar por `useLiveResource`.

## CORS bloqueando peticiones desde Vercel

**Problema:** Al desplegar el frontend en Vercel, las peticiones al
backend en Railway eran bloqueadas por CORS. El problema es que
Vercel genera una URL de preview diferente para cada commit, que no estaba
en la lista de orígenes permitidos.

**Solución:** En lugar de añadir cada URL manualmente, configuré `config/cors.php` de Laravel
para permitir todos los subdominios de `vercel.app`.

## Las imágenes apuntaban a localhost en producción

**Problema:** Las imágenes de los servicios no cargaban en producción.
En la consola se veía que las URLs de las imágenes empezaban por
`http://localhost:8080/storage/...`.

**Causa:** La variable `APP_URL` no estaba configurada en Railway,
así que Laravel usaba el valor por defecto (`http://localhost:8080`).

**Solución:** Añadí `APP_URL=https://travelai-production-21d9.up.railway.app`
a las variables de entorno de Railway.

## Stripe: clave publishable undefined

**Problema:** El formulario de pago no cargaba porque Stripe no
recibía la clave pública.

**Causa:** La variable de entorno en Vercel estaba guardada como
`VITE_STRIPE_PUBLISHABLE_KEY` pero en el código se leía
como `VITE_STRIPE_KEY`.

**Solución:** Corregí el nombre de la variable en Vercel para que
coincidiera con el que usa el código.

## La IA respondía a preguntas no relacionadas con viajes

**Problema:** El asistente de TravelAI respondía cualquier tipo de
pregunta (recetas, videojuegos, etc.) como si fuera un asistente
de propósito general.

**Solución:** Mejoré el prompt del sistema añadiendo reglas estrictas
que obligan al modelo a responder únicamente sobre viajes, turismo
y los servicios de la plataforma. Si detecta una pregunta fuera
de ese contexto, responde con un mensaje fijo indicando que solo
puede ayudar con temas de viajes.

## El admin no podía dejar reseñas

**Problema:** Al intentar publicar una reseña con una cuenta de
administrador, el backend devolvía un error 422 indicando que
el campo `status` era obligatorio.

**Causa:** En el `ReviewRequest` había una condición que añadía
la validación de `status` como requerido para admins y moderadores.
Pero el controlador siempre asigna `status = 'pending'`
automáticamente, así que esa validación no tenía sentido y
encima rompía el caso del admin.

**Solución:** Eliminé esa condición del `ReviewRequest`. El status
lo asigna siempre el backend — los admins lo cambian desde
el panel de moderación, no desde el formulario de reseña.