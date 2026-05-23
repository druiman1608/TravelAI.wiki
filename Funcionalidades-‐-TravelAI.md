# Funcionalidades de TravelAI

TravelAI cubre el ciclo de vida completo de una plataforma de reservas
de viajes, desde que un usuario anónimo navega el catálogo hasta que
un administrador gestiona el contenido.

## Usuario Anónimo

- Navegar el catálogo completo de hoteles, vuelos, actividades y paquetes
- Filtrar servicios por precio, destino, estrellas, servicios incluidos, etc.
- Ver el detalle de cada servicio con descripción, imágenes y reseñas aprobadas
- Acceder a la página de contacto e inicio
- Registrarse o iniciar sesión (también con Google)

## Usuario Registrado

- Todo lo anterior
- Realizar reservas de servicios individuales o paquetes combinados
- Pagar de forma segura con tarjeta mediante Stripe
- Recibir un email de confirmación de reserva con todos los detalles
- Consultar y cancelar sus reservas desde el perfil
- Dejar reseñas en hoteles, vuelos, actividades y paquetes
- Usar el asistente de IA para recibir recomendaciones de viajes (10 usos)
- Editar su perfil y preferencias de viaje
- Eliminar su cuenta

## Usuario Premium

- Todo lo anterior
- Descuento automático del 10% en el total de cada reserva,
  visible en el resumen de pago antes de confirmar
- Uso ilimitado de la IA

## Moderador

- Todo lo anterior
- Ver todas las reseñas pendientes de aprobación
- Aprobar o rechazar reseñas individualmente
- Solo las reseñas aprobadas son visibles para los usuarios

## Administrador

- Todo lo anterior
- Control total del sistema mediante un panel CRUD completo
- Gestión de usuarios: crear, editar, cambiar rol, suspender
- Gestión de hoteles, vuelos, actividades, paquetes, localizaciones y ofertas de vuelo
- Gestión de reseñas
- Las mismas capacidades de moderación que el moderador

## Servicios disponibles para reserva

| Tipo | Descripción |
|---|---|
| **Hoteles** | Con habitaciones, servicios, imágenes y reseñas |
| **Vuelos** | Agrupados en ofertas de ida o ida y vuelta |
| **Actividades** | Excursiones y experiencias con precio y duración |
| **Paquetes** | Combinación de hotel + vuelo + actividad con precio especial |

Todos los servicios permiten añadir **extras** durante el proceso
de reserva y seleccionar el número de acompañantes.
