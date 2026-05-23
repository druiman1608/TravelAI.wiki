# Esquema Entidad–Relación de la Base de Datos:

### Esquema:

<img width="962" height="673" alt="TravelAI-EntidadRelacion" src="https://github.com/user-attachments/assets/409e71db-5faf-4bf5-b1af-97fb25f79a78" />



### Atributos:

<img width="1009" height="701" alt="TravelAI-AtributosTablas" src="https://github.com/user-attachments/assets/3056921c-f178-4373-b81b-56eb038e248c" />



### Tablas principales y sus atributos clave:

| Tabla | Atributos principales |
|---|---|
| `roles` | id, name |
| `users` | id, role_id, name, email, password, phone_number, status |
| `user_preferences` | id, user_id, travel_type, max_budget, fav_weather |
| `locations` | id, city, country, continent |
| `flights` | id, flight_number, origin_loc_id, destination_loc_id, airline, departure, arrival, price, extras |
| `flight_offers` | id, type (one_way/round_trip), outbound_flight_id, return_flight_id, total_price |
| `hotels` | id, location_id, name, description, stars, services, price_per_night, images |
| `hotel_rooms` | id, hotel_id, type, price, capacity, stock |
| `activities` | id, location_id, name, description, duration, price, extras |
| `packages` | id, hotel_id, flight_id, activity_id, name, total_price, discount_price |
| `reservations` | id, user_id, package_id, hotel_id, hotel_room_id, flight_id, activity_id, total_price, contact_name, contact_dni, contact_email, contact_phone, passengers_data, extras, status |
| `reviews` | id, user_id, hotel_id, activity_id, flight_id, package_id, rating, comment, status |
| `ai_chat_logs` | id, user_id, message, response, context_data |

### Relaciones:

| Tabla origen | Tabla destino | Relación |
|---|---|---|
| roles | users | 1:N |
| users | user_preferences | 1:1 |
| users | ai_chat_logs | 1:N |
| users | reservations | 1:N |
| users | reviews | 1:N |
| locations | hotels | 1:N |
| locations | flights | 1:N |
| locations | activities | 1:N |
| flights | flight_offers (ida) | 1:1 |
| flights | flight_offers (vuelta) | 1:1 (nullable) |
| hotels | hotel_rooms | 1:N |
| hotels | packages | N:1 |
| flights | packages | N:1 |
| activities | packages | N:1 |
| packages | reservations | 1:N |
| hotels | reservations | 1:N |
| flights | reservations | 1:N |
| activities | reservations | 1:N |
| hotel_rooms | reservations | 1:N |
| hotels | reviews | 1:N |
| flights | reviews | 1:N |
| activities | reviews | 1:N |
| packages | reviews | 1:N |

### Cambios respecto al anteproyecto inicial:
- Se añadió la tabla `reviews` para el sistema de reseñas con moderación
- Se añadió la tabla `flight_offers` para agrupar vuelos de ida y vuelta
- La tabla `passengers` del diseño original se integró como campo JSON
  `passengers_data` dentro de `reservations`, simplificando el modelo
- La relación `Users → AIChatLogs` es 1:N (varios logs por usuario),
  no 1:1 como estaba en el diseño inicial