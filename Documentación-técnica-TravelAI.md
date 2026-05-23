## Índice

- [Librerias Backend](Librerias-Usadas-Backend-TravelAI)
- [Librerias Frontend](Librerias-Usadas-Frontend-TravelAI)

## Arquitectura de ficheros

El proyecto está dividido en dos carpetas principales en el repositorio:
`/frontend` para React y `/backend` para Laravel.

- [Arquitectura ficheros Backend](Arquitectura-Ficheros-Backend-TravelAI)
- [Arquitectura ficheros Frontend](Arquitectura-Ficheros-Frontend-TravelAI)

## Escalabilidad y reusabilidad del código

- Componentes reutilizables:
Se han creado componentes genéricos que se usan en múltiples partes de la aplicación. Por ejemplo, ReviewForm se utiliza tanto en la vista de detalles de hoteles como en la de vuelos, actividades y paquetes sin modificaciones. Lo mismo ocurre con StarRating, LoadingSpinner o NoResults, que aparecen en todas las páginas de listado. Esto reduce la duplicación de código y hace que los cambios visuales o de comportamiento se propaguen automáticamente a toda la app.

- Separación de capas con React Query:
Toda la lógica de obtención de datos se gestiona con @tanstack/react-query, lo que separa claramente la capa de datos de la capa de presentación. Los componentes no saben de dónde vienen los datos ni cómo se cachean, simplemente consumen un hook. Esto hace que sea muy sencillo cambiar el endpoint de un recurso o añadir paginación sin tocar el componente visual.

- Variables de entorno:
Tanto el backend como el frontend utilizan variables de entorno para toda configuración sensible o dependiente del entorno (URLs de API, claves de Stripe, claves de Groq, etc...) En el frontend se usa el sistema de Vite (import.meta.env.VITE_*) y en el backend el .env de Laravel. Esto permite desplegar la misma base de código en local o producción simplemente cambiando el fichero de variables, sin tocar el código.

- CSS Modules:
Cada componente tiene su propio fichero .module.css, lo que evita colisiones de estilos entre componentes y permite modificar el diseño de uno sin riesgo de afectar al resto. Este enfoque también facilita la escalabilidad: añadir un nuevo componente no requiere gestionar un fichero CSS global.

- Escalabilidad del backend:
El backend sigue el patrón MVC de Laravel con una capa adicional de Resources y Form Requests. Esto significa que añadir un nuevo tipo de servicio seguiría exactamente el mismo patrón: modelo → migración → controller → resource → request → ruta, sin necesidad de modificar la arquitectura existente.