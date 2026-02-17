## Architecture

"Sistema_Muscle" uses an architecture based on the MVC pattern (Model–View–Controller), allowing the separation of business logic, data management, and the user interface. This improves system maintainability, organization, and scalability.

***

## Model

Responsible for data management and communication with the database.
It handles queries, insertions, updates, and deletions of information.

***

## View

Responsible for the system’s visual interface.
It manages the presentation of information to the user using HTML, Tailwind CSS, and JavaScript.

***

## Controller

Responsible for processing user requests, applying system logic, and coordinating communication between the Model and the View.

## Folder Structure

`mi-app/`
`│`
`├── apps/`
`│   │`
`│   ├── backend/`
`│   │   ├── src/`
`│   │   │   ├── config/`
`│   │   │   ├── models/`
`│   │   │   ├── controllers/`
`│   │   │   ├── routes/`
`│   │   │   ├── middlewares/`
`│   │   │   ├── services/`
`│   │   │   ├── validators/`
`│   │   │   ├── utils/`
`│   │   │   ├── constants/`
`│   │   │   └── loaders/`
`│   │   │`
`│   │   ├── migrations/`
`│   │   ├── seeds/`
`│   │   ├── tests/`
`│   │   ├── logs/`
`│   │   └── docs/`
`│   │`
`│   ├── frontend/`
`│   │   ├── src/`
`│   │   │   ├── app/`
`│   │   │   ├── views/`
`│   │   │   ├── components/`
`│   │   │   │   ├── ui/`
`│   │   │   │   └── layout/`
`│   │   │   ├── features/`
`│   │   │   ├── hooks/`
`│   │   │   ├── context/`
`│   │   │   ├── services/`
`│   │   │   ├── store/`
`│   │   │   ├── utils/`
`│   │   │   ├── constants/`
`│   │   │   ├── assets/`
`│   │   │   │   ├── images/`
`│   │   │   │   ├── icons/`
`│   │   │   │   └── fonts/`
`│   │   │   └── styles/`
`│   │   │`
`│   │   ├── public/`
`│   │   ├── tests/`
`│   │   └── docs/`
`│   │`
`│   ├── desktop/`
`│   │   ├── src/`
`│   │   │   ├── main/`
`│   │   │   │   ├── windows/`
`│   │   │   │   ├── ipc/`
`│   │   │   │   ├── menus/`
`│   │   │   │   ├── tray/`
`│   │   │   │   └── utils/`
`│   │   │   │`
`│   │   │   ├── preload/`
`│   │   │   ├── config/`
`│   │   │   └── assets/`
`│   │   │       ├── icons/`
`│   │   │       └── images/`
`│   │   │`
`│   │   ├── dist/`
`│   │   ├── build/`
`│   │   ├── installers/`
`│   │   └── logs/`
`│`
`├── packages/`
`│   ├── shared/`
`│   │   ├── types/`
`│   │   ├── constants/`
`│   │   ├── validators/`
`│   │   ├── utils/`
`│   │   ├── dto/`
`│   │   └── interfaces/`
`│   │`
`│   └── config/`
`│       ├── eslint/`
`│       ├── prettier/`
`│       └── tailwind/`
`│`
`├── infrastructure/`
`│   ├── docker/`
`│   │   ├── backend/`
`│   │   ├── mysql/`
`│   │   └── desktop/`
`│   │`
`│   ├── nginx/`
`│   └── scripts/`
`│`
`├── scripts/`
`│   ├── dev/`
`│   ├── build/`
`│   ├── database/`
`│   └── release/`
`│`
`├── tests/`
`│   ├── e2e/`
`│   ├── integration/`
`│   └── unit/`
`│`
`├── .github/`
`│   └── workflows/`
`│`
`├── .husky/`
`│`
`├── docs/`
`│   ├── architecture/`
`│   ├── api/`
`│   └── diagrams/`
`│`
`└── tools/`
    `├── generators/`
    `└── cli/`




Note: This folder structure is provisional while the project is under development.
