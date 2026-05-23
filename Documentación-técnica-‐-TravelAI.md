# Documentación técnica:

# Librerías usadas 1

## Backend (Laravel 11)

El backend está construido con **Laravel 11**, un framework PHP que nos
permite montar una API REST de forma bastante ordenada. Aquí van las
principales librerías y herramientas que he usado:

### Laravel Sanctum
Para la autenticación. Sanctum genera tokens de tipo Bearer que el
frontend guarda en localStorage y adjunta en cada petición que requiere
estar logueado. Es el sistema oficial de Laravel para APIs desacopladas
y funciona muy bien con React.

### Laravel Socialite
Para el login con Google. Socialite gestiona todo el flujo OAuth2 con
Google sin tener que hacerlo a mano. El frontend recibe el token de
Google y se lo manda al backend, que lo verifica y devuelve el token
de la aplicación.

### Stripe PHP SDK
Para los pagos. El backend crea un PaymentIntent con el importe de la
reserva y lo devuelve al frontend, que se encarga de mostrar el
formulario de tarjeta y confirmar el pago con Stripe directamente.
El backend nunca toca los datos de la tarjeta.

### Resend
Para el envío de correos transaccionales. Cuando una reserva queda
confirmada, el backend manda automáticamente un email al cliente con
el resumen de la reserva y los datos de los acompañantes.

### Groq SDK (llama-3.1-8b-instant)
Para el asistente de IA. En lugar de usar ChatGPT, usé Groq porque
es más rápido y tiene un plan gratuito. El modelo recibe
el historial del chat del usuario y el contexto de los servicios
disponibles en la plataforma, y responde solo sobre temas de viajes.
