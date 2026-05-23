# Incidencias

Aquí recojo las incidencias más relevantes que surgieron durante el
desarrollo y cómo las resolví.

### Error en producción: `t.map is not a function`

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

### `useItemDetail` devolvía array vacío

**Problema:** Después de arreglar el error anterior, las vistas de
detalle (hotel, vuelo, actividad) dejaban de mostrar información.

**Causa:** `useItemDetail` usaba `useLiveResource` internamente, y el
cambio que hice para que siempre devolviera un array rompía las
respuestas de detalle, que son objetos individuales, no arrays.

**Solución:** Reescribí `useItemDetail` usando `useQuery` directamente
de React Query, sin pasar por `useLiveResource`.

### CORS bloqueando peticiones desde Vercel

**Problema:** Al desplegar el frontend en Vercel, las peticiones al
backend en Railway eran bloqueadas por CORS. El problema es que
Vercel genera una URL de preview diferente para cada commit, que no estaba
en la lista de orígenes permitidos.

**Solución:** En lugar de añadir cada URL manualmente, configuré `config/cors.php` de Laravel
para permitir todos los subdominios de `vercel.app`.