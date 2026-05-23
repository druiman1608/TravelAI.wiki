Estas son las funcionalidades que me hubiera gustado implementar
pero que no me han dado tiempo:

### Verificación de dominio en Resend
Actualmente los emails de confirmación de reserva se envían desde
el dominio de prueba de Resend (`onboarding@resend.dev`), lo que
limita la entrega a ciertos destinatarios. Con un dominio propio
verificado, los emails llegarían a cualquier dirección sin restricciones.

### Recuperación de contraseña por email
No hay opción de recuperar la contraseña si el usuario la olvida.
Implementarlo requeriría generar un token temporal, enviarlo por
email y crear una vista para que el usuario establezca una nueva
contraseña.

### Notificaciones en tiempo real
Podría ser útil que el moderador recibiera una notificación cuando
llega una nueva reseña pendiente de aprobar, o que el usuario vea
en tiempo real si su reseña ha sido aprobada. Esto se podría
implementar con WebSockets o un sistema de polling mejor al implementado actualmente.

### Gestión de disponibilidad
Actualmente no hay control de plazas ni disponibilidad real de los
servicios (solo visual). En una versión más completa, cada hotel tendría habitaciones
con número limitado de plazas y los vuelos tendrían asientos disponibles
que se irían reduciendo con cada reserva.

### Aplicación móvil (React Native)
El frontend está hecho en React, lo que facilitaría bastante la
migración a React Native para tener una app móvil nativa que
consuma la misma API del backend.

### Testing
No se han implementado tests automatizados. En una versión más
avanzada del proyecto añadiría pruebas unitarias con Jest para
los hooks y componentes más críticos, y pruebas con Cypress
para los flujos principales (registro, reserva, pago) (Lo intenté pero no funcionó).

### Historial y estadísticas para el admin
El panel de administración actual permite gestionar todos los
datos pero no muestra estadísticas ni métricas. Estaría bien tener
un dashboard con gráficos de reservas por mes, usuarios activos,
servicios más reservados, etc.