# Esquema Entidad–Relación de la Base de Datos:

### Esquema:

<img width="962" height="673" alt="TravelAI-EntidadRelacion" src="https://github.com/user-attachments/assets/409e71db-5faf-4bf5-b1af-97fb25f79a78" />



### Atributos:

<img width="1009" height="701" alt="TravelAI-AtributosTablas" src="https://github.com/user-attachments/assets/3056921c-f178-4373-b81b-56eb038e248c" />



### Relaciones:

| Tabla Origen | Tabla destino | Relación |
| ------------- | ------------- | ------------- |
| Roles | Users | 1:N |
| Users | UsersPreferences | 1:1 |
| Users | AIChatLogs | 1:1 |
| Users | Reservations | 1:N |
| Users | Favorites | 1:N |
| Locations | Hotels | 1:1 |
| Locations | Flights | 1:1 |
| Locations | Activities | 1:1 |
| Hotels | Package | N:1 |
| Flights | Package | N:1 |
| Activities | Package | N:1 |
| Package | Reservations | 1:N |
| Reservations | Passengers| 1:N |
| Hotels | Hotels_rooms| 1:N |