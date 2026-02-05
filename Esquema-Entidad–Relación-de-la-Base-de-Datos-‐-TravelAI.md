# Esquema Entidad–Relación de la Base de Datos:

### Esquema:

<img width="876" height="758" alt="TravelAI-EntidadRelacion" src="https://github.com/user-attachments/assets/fcbb6965-93c6-4dec-9330-480cca7d55b2" />


### Atributos:

<img width="985" height="745" alt="TravelAI-AtributosTablas" src="https://github.com/user-attachments/assets/72c65680-b504-4fe9-84f3-aabdc5dde9ca" />


### Relaciones:

| Tabla Origen | Tabla destino | Relación |
| ------------- | ------------- | ------------- |
| Roles | Users | 1:N |
| Users | UsersPreferences | 1:1 |
| Users | AIChatLogs | 1:1 |
| Users | Reservations | 1:N |
| Locations | Hotels | 1:1 |
| Locations | Flights | 1:1 |
| Locations | Activities | 1:1 |
| Hotels | Package | N:1 |
| Flights | Package | N:1 |
| Activities | Package | N:1 |
| Package | Reservations | 1:N |