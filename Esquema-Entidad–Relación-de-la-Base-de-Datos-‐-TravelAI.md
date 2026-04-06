# Esquema Entidad–Relación de la Base de Datos:

### Esquema:

<img width="1020" height="713" alt="TravelAI-EntidadRelacion" src="https://github.com/user-attachments/assets/69c13497-d579-470e-915b-f1acdf4d9bba" />



### Atributos:

<img width="1007" height="700" alt="TravelAI-AtributosTablas" src="https://github.com/user-attachments/assets/3ab8e0d5-573c-4eba-a3ea-64ffa3f553c9" />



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