## Architecture

"Sistema_Muscle" uses an architecture based on the MVC pattern (Model–View–Controller), allowing the separation of business logic, data management, and the user interface. This improves system maintainability, organization, and scalability.

***

## Model

Responsible for data management and communication with the database.
It handles queries, insertions, updates, and deletions of information.

***

## View

Responsible for the system’s visual interface.
It manages the presentation of information to the user using HTML, Tailwind CSS, React and Javascript.

***

## Controller

Responsible for processing user requests, applying system logic, and coordinating communication between the Model and the View.

## Folder Structure

System_Muscle/
│
├── src/                                    ← SvelteKit (frontend principal)
│   ├── routes/                             ← páginas y navegación
│   │   ├── (auth)/                         ← grupo: login, register
│   │   ├── (app)/                          ← grupo: dashboard, módulos
│   │   └── +layout.svelte
│   │
│   └── lib/                                ← todo lo importable con $lib/
│       ├── components/
│       │   ├── ui/                         ← Button, Input, Modal, Card...
│       │   └── layout/                     ← Sidebar, Navbar, Footer...
│       ├── features/                       ← módulos por funcionalidad
│       │   ├── workouts/
│       │   ├── nutrition/
│       │   └── progress/
│       ├── stores/                         ← estado global (writable, derived)
│       ├── services/                       ← llamadas a Rust via invoke()
│       ├── utils/                          ← funciones helper
│       ├── constants/                      ← valores fijos de la app
│       ├── types/                          ← interfaces TypeScript
│       └── assets/
│           ├── images/
│           ├── icons/
│           └── fonts/
│
├── src-tauri/                              ← Rust (obligatorio de Tauri)
│   ├── src/
│   │   ├── commands/                       ← funciones que llama el frontend
│   │   │   ├── workout_commands.rs
│   │   │   ├── nutrition_commands.rs
│   │   │   └── mod.rs
│   │   ├── models/                         ← structs de base de datos
│   │   ├── services/                       ← lógica de negocio en Rust
│   │   ├── database/                       ← SQLite, migraciones
│   │   │   ├── migrations/
│   │   │   └── db.rs
│   │   ├── config/                         ← configuración de la app
│   │   ├── utils/                          ← helpers en Rust
│   │   ├── errors/                         ← tipos de error personalizados
│   │   ├── lib.rs                          ← registro de comandos
│   │   └── main.rs                         ← punto de entrada
│   ├── icons/                              ← ícono de la app (todos los tamaños)
│   ├── capabilities/                       ← permisos de seguridad Tauri 2
│   └── tauri.conf.json                     ← config nombre, versión, ventana
│
├── static/                                 ← archivos públicos estáticos
│
├── tests/
│   ├── unit/
│   └── e2e/
│
├── docs/
│   ├── architecture/
│   └── api/                               ← documentación de comandos Rust
│
├── scripts/                               ← automatización: build, release
│
├── .github/
│   └── workflows/                         ← CI/CD automático
│
├── package.json
├── svelte.config.js
├── vite.config.js
├── tsconfig.json
└── .gitignore

Note: This folder structure is provisional while the project is under development.
