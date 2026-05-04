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

text'''
System_Muscle/
│
├── src/
│   ├── routes/
│   │   ├── (auth)/
│   │   ├── (app)/
│   │   └── +layout.svelte
│   │
│   └── lib/
│       ├── components/
│       │   ├── ui/
│       │   └── layout/
│       ├── features/
│       │   ├── workouts/
│       │   ├── nutrition/
│       │   └── progress/
│       ├── stores/
│       ├── services/
│       ├── utils/
│       ├── constants/
│       ├── types/
│       └── assets/
│           ├── images/
│           ├── icons/
│           └── fonts/
│
├── src-tauri/
│   ├── src/
│   │   ├── commands/
│   │   │   ├── workout_commands.rs
│   │   │   ├── nutrition_commands.rs
│   │   │   └── mod.rs
│   │   ├── models/
│   │   ├── services/
│   │   ├── database/
│   │   │   ├── migrations/
│   │   │   └── db.rs
│   │   ├── config/
│   │   ├── utils/
│   │   ├── errors/
│   │   ├── lib.rs
│   │   └── main.rs
│   ├── icons/
│   ├── capabilities/
│   └── tauri.conf.json
│
├── static/
│
├── tests/
│   ├── unit/
│   └── e2e/
│
├── docs/
│   ├── architecture/
│   └── api/
│
├── scripts/
│
├── .github/
│   └── workflows/
│
├── package.json
├── svelte.config.js
├── vite.config.js
├── tsconfig.json
└── .gitignore
'''

Note: This folder structure is provisional while the project is under development.
