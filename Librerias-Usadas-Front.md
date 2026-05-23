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