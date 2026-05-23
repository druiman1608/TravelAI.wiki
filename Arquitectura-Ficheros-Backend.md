## Backend (Laravel)

```bash

backend/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/   → Un controlador por cada entidad
│   │   │                        (HotelApiController, FlightApiController, etc.)
│   │   ├── Requests/          → Validaciones de los formularios del backend,
│   │   │                        organizadas por entidad
│   │   └── Resources/         → Transforman los modelos en JSON para la API
│   ├── Models/                → Un modelo por tabla de la base de datos
│   └── Services/              → Lógica de negocio separada del controlador
│       ├── ReservationService.php  → Calcula precios con descuento premium
│       └── AIChatService.php       → Gestiona el historial y contexto del chat IA
├── config/
│   └── services.php           → Claves de Stripe, Resend, Groq y Google
├── routes/
│   └── api.php                → Todas las rutas de la API, con sus middlewares
└── database/
└── migrations/            → Historial de cambios de la base de datos

```

La idea es separar responsabilidades: el controlador recibe la petición
y devuelve la respuesta, el Service hace los cálculos complejos, y el
Request valida los datos. Así el código no se mezcla y es más fácil
de mantener.