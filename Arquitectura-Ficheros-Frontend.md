## Frontend (React)

frontend/src/
├── api/
│   └── axios.js               → Instancia de Axios con la URL base (variable
│                                 de entorno) e interceptores del token
├── context/
│   └── AuthContext.jsx        → Estado global: usuario, token, login, logout
├── hooks/
│   ├── Data/                  → Un hook por entidad (useHotelsData,
│   │                            useFlightsData...) que gestiona filtros,
│   │                            paginación y llamadas al backend
│   ├── Checkout/
│   │   └── useCheckout.js     → Lógica del proceso de reserva y cálculo
│   │                            de precios con descuento premium
│   └── LiveResource/
│       └── useLiveResource.js → Hook genérico que refresca datos cada X segundos
├── pages/                     → Una carpeta por página/sección
│   ├── auth/                  → Login y Register
│   ├── Hotels/                → Listado con filtros
│   ├── Details/               → Vista detalle de cada servicio
│   ├── Checkout/              → Proceso de reserva y pago
│   ├── Profile/               → Perfil, preferencias, mis reservas
│   ├── CRUD/                  → Panel de administración y moderación
│   └── Ai/                    → Chat con el asistente de viajes
├── components/                → Componentes reutilizables (cards, filtros,
│                                 formularios de reseña, paginación, etc.)
└── layouts/                   → Estructuras base de página (MainLayout
para listados con sidebar, DetailsLayout
para vistas de detalle)



Separar los hooks de los componentes fue una de las mejores decisiones
del proyecto. Cada hook encapsula toda la lógica de una sección
(filtros, paginación, llamadas al backend) y el componente solo
se preocupa de renderizar lo que el hook le devuelve.
Wiki — Bitácora