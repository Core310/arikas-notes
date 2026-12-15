# Inventory Management System

Internal inventory management and tracking system developed for our CS 4273 Software Engineering Project.

> **Confidential Project**  
> This repository contains project information protected under NDA. Do not make this repository public or share project code, screenshots, documents, client information, requirements, or other materials outside of the approved project team.

---

## Project Overview

The goal of this project is to create an internal inventory management system that allows the client to:

- View current inventory information
- Enter and update inventory information
- Access the system from computers, mobile devices, and tablets
- View a dashboard containing useful inventory analytics
- Store inventory information in a centralized database
- 'Protect' access to the application with a shared password

The application is intended to be an internal tool and is **not intended for public access**.

---

## Current Development Phase [Sprint 2]

Sprint 2 is focused on building the **user interface and client-facing prototype**.

At this stage:

- Next.js is set up
- The dashboard UI is being developed
- The inventory UI is being developed
- Inventory data is currently mocked/hardcoded
- Database functionality is **not yet implemented**
- Password protection is **not yet implemented**
- Docker is **not yet implemented**
- Public hosting is **not required**

The purpose of the current version is to provide the client with a working visual prototype so that the team can gather feedback before implementing the database and application logic in Sprints 3 and 4.

---

## Planned Tech Stack

### Current

- **Next.js** — application framework and routing
- **React** — user interface components
- **TypeScript** — type-safe application development
- **Tailwind CSS** — responsive styling
- **Git / GitHub** — version control and team collaboration

### Planned Later

- **PostgreSQL** — centralized inventory database
- **Docker** — local database/development environment if needed
- Server-side Next.js functionality for database access and password protection

These technologies should not be added until they are needed for the appropriate sprint.

### Helpful Resources

- npm: https://docs.npmjs.com/
- shadcn: https://ui.shadcn.com/
- Next.js: https://nextjs.org/docs
- React: https://react.dev/learn
- TypeScript: https://www.typescriptlang.org/docs/
- Tailwind: https://tailwindcss.com/docs/installation/using-vite
- PostgreSQL: https://www.postgresql.org/docs/
- Docker: https://docs.docker.com/

---

## Project Structure

The current project structure is:

```text
src/
├── app/
│   ├── dashboard/
│   │   └── page.tsx
│   │
│   ├── inventory/
│   │   └── page.tsx
│   │
│   ├── login/
│   │   └── page.tsx
│   │
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── components/
│   ├── dashboard/
│   ├── inventory/
│   ├── layout/
│   └── ui/
│
├── data/
│   └── testdata/
│       └── inventory.ts
│
├── lib/
│
└── types/
    └── inventory.ts
```

### Folder Purposes

#### `src/app`

Contains the application's pages and routes.

The current routes include:

```text
/
/dashboard
/inventory
/login
```

- `/` is the main application landing page.
- `/dashboard` contains the inventory dashboard interface.
- `/inventory` contains the inventory viewing and management interface.
- `/login` contains the password entry interface.

The `layout.tsx` file defines shared layout behavior for the application, while `globals.css` contains global styling.

#### `src/components`

Contains reusable React components used throughout the application.

```text
components/dashboard/
```

Contains dashboard-specific components such as metric cards, inventory summaries, and charts.

```text
components/inventory/
```

Contains inventory-specific components such as inventory tables, cards, forms, and other inventory display elements.

```text
components/layout/
```

Contains shared application layout components such as navigation bars, headers, sidebars, and page layout elements.

```text
components/ui/
```

Contains general reusable UI components such as buttons, inputs, cards, dropdowns, and other common interface elements.

#### `src/data/testdata`

Contains temporary test data used while developing and demonstrating the user interface.

```text
src/data/testdata/inventory.ts
```

contains the current test inventory data used by the dashboard and inventory pages.

This test data allows the team to develop and demonstrate the application before PostgreSQL is connected. It will eventually be replaced by inventory information retrieved from the database.

#### `src/types`

Contains shared TypeScript interfaces and types used throughout the project.

For example:

```ts
export interface InventoryItem {
  id: number;
  name: string;
  tank: string;
  quantity: number;
  capacity: number;
  unit: string;
  lastUpdated: string;
}
```

Keeping shared types in this directory helps ensure that components and test data use the same data structure.

#### `src/lib`

Reserved for shared application utilities and future application logic.

This directory may eventually contain functionality such as:

- Database connection utilities
- Shared helper functions
- Data formatting functions
- Server-side application logic

Database-related utilities may be added here when PostgreSQL integration begins.

---

# Team Setup

## 1. Clone the Repository

Clone the private repository:

```bash
git clone <https://github.com/KhoiHuynh2212/innospec-inventory-system.git>
```

Move into the project directory:

```bash
cd <DIRECTORY>
```

---

## 2. Install Dependencies

Run:

```bash
npm install
```

This installs all dependencies listed in `package.json`.

We should use **npm** consistently to avoid dependency conflicts.

---

## 3. Start the Development Server

Run:

```bash
npm run dev
```

Then open:

```text
http://localhost:3000
```

Next.js will automatically refresh the page when most source files are changed.

Stop the development server with:

```text
Ctrl + C
```

---

## Main Development Pages

During development, the main routes include:

```text
http://localhost:3000/
```

Temporary project homepage.

```text
http://localhost:3000/login
```

Login/password UI.

```text
http://localhost:3000/dashboard
```

Inventory dashboard.

```text
http://localhost:3000/inventory
```

Inventory list.

```text
http://localhost:3000/inventory/1
```

Example individual inventory detail page.

---

# Git Workflow

Do **not** develop directly on `main`.

Before starting new work, make sure your local `main` branch is current:

```bash
git checkout main
git pull
```

Create a new branch for your task:

```bash
git checkout -b feature/your-feature-name
```

Examples:

```text
feature/dashboard-layout
feature/inventory-table
feature/login-page
feature/mobile-navigation
```

For fixes:

```text
fix/dashboard-spacing
fix/mobile-layout
```

---

## Saving Work

Check changed files:

```bash
git status
```

Stage your changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Explain what you did"
```

Push the branch:

```bash
git push -u origin feature/your-feature-name
```

Then create a Pull Request into:

```text
main
```

Do not merge another team member's work without reviewing the changes first.

---

# Before Creating a Pull Request

Make sure the project still runs:

```bash
npm run dev
```

Check for linting errors:

```bash
npm run lint
```

Check that the production build succeeds:

```bash
npm run build
```

For UI changes, also check:

- Desktop layout
- Mobile-sized layout
- Navigation
- Spacing
- Text overflow
- Console errors

Include screenshots in the Pull Request when the change significantly affects the UI.

---

# Development Guidelines

## Reuse Components

Avoid copying the same UI code into multiple pages.

For example, instead of recreating dashboard cards repeatedly, create:

```text
components/dashboard/MetricCard.tsx
```

and reuse:

```tsx
<MetricCard title="Total Inventory" value="1,170 gal" />
```

---

## Use Shared Types

If multiple parts of the project use the same type of data, define the structure once inside:

```text
src/types/
```

Avoid creating slightly different versions of the same interface in several files.

---

## Use Shared Mock Data

During the prototype phase, use:

```text
src/data/mock/
```

for fake inventory information.

Do not hardcode completely different inventory datasets inside individual pages.

Keeping mock data centralized makes it easier to replace it with PostgreSQL later.

---

## Keep Components Organized

Place components according to their purpose.

Example:

```text
InventoryTable.tsx
```

should go in:

```text
src/components/inventory/
```

A navigation component should go in:

```text
src/components/layout/
```

A generic reusable button should go in:

```text
src/components/ui/
```

---

## Keep `main` Stable

The `main` branch should represent the most stable working version of the project.

Incomplete features should remain on their feature branches until they are ready to merge.

---

# Current Prototype Expectations

The current client demonstration does **not** require:

- A running PostgreSQL database
- Real inventory persistence
- User accounts
- User roles or permissions
- Full authentication
- Docker

Mock data and temporary UI behavior are acceptable during this phase.

The priority is to demonstrate:

1. How the dashboard will look
2. How inventory will be displayed
3. How users will enter or edit inventory
4. How the application behaves on different screen sizes
5. The overall workflow of the proposed system

---

# Future Development

After the UI and workflow have been reviewed by the client, later phases may include:

- PostgreSQL database integration
- Inventory CRUD operations
- Inventory transaction/history tracking
- Dashboard calculations using real inventory data
- Search and filtering
- Responsive mobile improvements
- Local Docker development environment
- Additional client requested functionality

The implementation should remain as simple as possible and only add technologies when they solve an actual project requirement.

---

# Current UI

## Login Screen
<img width="1193" height="524" alt="Screenshot 2026-10-01 at 9 40 38 PM" src="https://github.com/user-attachments/assets/acee43b3-31c9-45f5-8b24-c9beaad5de63" />

## Dashboard
<img width="1652" height="672" alt="Screenshot 2026-10-01 at 9 40 47 PM" src="https://github.com/user-attachments/assets/b2a3521c-b9eb-4132-b3bf-a87214690935" />


## Inventory Page
<img width="1685" height="858" alt="Screenshot 2026-10-01 at 9 40 55 PM" src="https://github.com/user-attachments/assets/1debf782-b381-4ba7-aada-199417876f15" />


## Chemical Detailed Info
<img width="1370" height="827" alt="Screenshot 2026-10-01 at 9 41 02 PM" src="https://github.com/user-attachments/assets/84421f0f-71ab-4b74-a9e0-58f58c1b2543" />


---

# Confidentiality

This project is covered under an NDA.

Team members must:

- Keep the GitHub repository private
- Avoid posting project information publicly
- Avoid sharing screenshots publicly
- Avoid sharing client documents
- Avoid committing `.env` files
- Follow all confidentiality requirements established by the client and project agreement

If there is any uncertainty about whether information can be shared, treat it as confidential until confirmed otherwise.
