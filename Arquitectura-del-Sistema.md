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

## Estructura de las carpetas

<img width="755" height="412" alt="image" src="https://github.com/user-attachments/assets/87538da2-df12-4e07-83d8-7f1c324d8355" />

- app/ → Contiene la lógica principal del sistema (MVC).
- controllers/ → Manejan la lógica del sistema y peticiones del usuario.
- models/ → Manejan la interacción con la base de datos.
- views/ → Contienen la interfaz visual del sistema.
- config/ → Archivos de configuración del sistema.
- public/ → Punto de entrada del sistema y archivos públicos.

Nota: Esta estructura de carpetas es provisional mientras progresa el proyecto.

