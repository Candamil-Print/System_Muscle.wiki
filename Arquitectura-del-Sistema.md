## Arquitectura 

"Sistema_Muscle" utiliza una arquitectura basada en el patrón MVC (Modelo – Vista – Controlador), permitiendo separar la lógica de negocio, la gestión de datos y la interfaz de usuario, facilitando el mantenimiento, organización y escalabilidad del sistema.

***

## Modelo (Model)

Encargado de la gestión de datos y la comunicación con la base de datos.
Aquí se manejarán las consultas, inserciones, actualizaciones y eliminación de información.

***

## Vista (View)

Encargada de la interfaz visual del sistema.
Maneja la presentación de la información al usuario utilizando HTML, Tailwind CSS y JavaScript.

***

## Controlador (Controller)

Encargado de procesar las solicitudes del usuario, aplicar la lógica del sistema y coordinar la comunicación entre el Modelo y la Vista.

- - [[Estructura de las carpetas]]
Sistema_Muscle/
│
├── app/
│   ├── controllers/
│   ├── models/
│   └── views/
│
├── config/
│
├── public/
│   └── assets/
│       ├── css/
│       ├── js/
│       └── img/
│
│
└── docs/