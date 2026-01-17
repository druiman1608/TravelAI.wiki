# Esquema Entidad–Relación de la Base de Datos:

### Esquema:

<img width="735" height="598" alt="TravelAI-ER" src="https://github.com/user-attachments/assets/ce59f7dc-13cb-4399-b33b-06b963c3c0b0" />


### Atributos:

<img width="672" height="509" alt="TravelAI-ERAT" src="https://github.com/user-attachments/assets/04a5f0af-0cc3-41b9-b008-7b40cbc40ff4" />


### Relaciones:

| Tabla Origen | Tabla destino | Relación |
| ------------- | ------------- | ------------- |
| Usuarios | Reservas | 1:N |
| Destinos | Hoteles | 1:N |
| Destinos | Vuelos | 1:N |
| Hoteles | Paquetes | 1:N |
| Vuelos | Paquetes | 1:N |
| Paquetes | Reservas | 1:N |
| Hoteles | Reservas | 1:N |
| Vuelos | Reservas | 1:N |