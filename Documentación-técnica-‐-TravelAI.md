# Documentación técnica:

# Librerías usadas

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

## Frontend (React + Vite)

El frontend es una SPA (Single Page Application) construida con React 19
y Vite como bundler. Estas son las principales librerías:

### Axios
Para hacer las peticiones HTTP al backend. Tengo un fichero central
`api/axios.js` donde configuro la URL base (que viene de una variable
de entorno) y los interceptores, que se encargan de adjuntar el token
en cada petición automáticamente. Así no tengo que acordarme de
poner el Authorization header en cada sitio.

### @tanstack/react-query
Para la gestión del estado del servidor. React Query cachea las
respuestas de la API, gestiona los estados de carga y error, y refresca
los datos automáticamente cada cierto tiempo. Esto me evitó tener
que usar useEffect + useState para cada llamada al backend.

### React Router DOM
Para la navegación entre páginas. Gestiona las rutas de la SPA y
tiene el sistema de rutas protegidas que redirige al login si el
usuario intenta acceder a una página sin estar autenticado.

### Context API (React)
Para el estado global de autenticación. Tengo un `AuthContext` que
guarda el usuario, el token y los métodos de login/logout. Cualquier
componente puede acceder al usuario actual sin tener que pasar props
por todos los niveles.

### Stripe.js + @stripe/react-stripe-js
Para el formulario de pago. Stripe proporciona componentes de React
para los campos de tarjeta que nunca envían los datos al backend
directamente — todo va cifrado a los servidores de Stripe.

### React Toastify
Para las notificaciones. Todas las validaciones de formularios y
confirmaciones de acciones muestran toasts en lugar de alerts
del navegador, lo que da una experiencia mucho más limpia.

### React Icons
Para los iconos. Usé principalmente los paquetes HeroIcons, React
Icons y otros incluidos en la librería. Permite usar miles de
iconos como componentes React sin necesidad de SVGs sueltos.

### CSS Modules
Para los estilos. Cada componente tiene su propio fichero `.module.css`
lo que evita conflictos de nombres entre componentes y hace que
el CSS sea más fácil de mantener.
