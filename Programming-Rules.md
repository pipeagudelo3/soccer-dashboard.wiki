# Programming Rules

These rules are mandatory for all code developed within the Football Dashboard project.

## General Rules

1. The entire project will use Vue.js 3 and TypeScript.
2. The use of `any` should be avoided.
3. The Composition API will be used.
4. Views and components will be created as Single File Components.
5. Logic duplication should be avoided.
6. Each file must have a clear responsibility.
7. No libraries will be added without prior approval from the team.
8. Changes must respect the existing project architecture.

## Routes

Routes will be defined in:

`src/router/index.ts`

Every navigable page must have a corresponding route.

Each route must define at least:

* `path`
* `name`
* `component`
* `meta.title`

`RouterLink` will be used for internal navigation.

Restricted pages will use metadata and navigation guards.

## Views

Views will be located in:

`src/views/`

Every view:

* Will be a `.vue` file.
* Will use `<script setup lang="ts">`.
* Will have a name ending in `View`.
* Will focus on the user interface and user interaction.
* Will delegate data-related logic to services and stores.

## Components

Reusable components will be located in:

`src/components/`

A component should be created when there is a reusable structure or behavior.

The project must include at least two reusable components.

Possible examples:

* `DataTable.vue`
* `FilterSelect.vue`
* `ChartCard.vue`

## Services

Services will be located in:

`src/services/`

Services will handle operations such as:

* Retrieving information.
* Creating information.
* Updating information.
* Deleting information.
* Applying data-related logic.

Views should not manipulate LocalStorage directly when that responsibility can be delegated.

## Interfaces

Interfaces will be located in:

`src/interfaces/`

The main data structures must be properly typed.

## DTOs

DTOs will be located in:

`src/dtos/`

They will be used when an operation requires a data structure different from the complete entity.

## Stores

Global state will be managed using Pinia.

Stores will be located in:

`src/stores/`

Each store must manage a specific responsibility.

## LocalStorage

During this stage, LocalStorage will serve as the system's database.

When the application starts:

1. It will check whether stored data exists.
2. If data exists, it will be loaded.
3. If no data exists, the seeders will be executed.
4. The fictitious data will be stored in LocalStorage.
5. Subsequent changes will remain synchronized.

## Authentication

The initial users will be defined using fictitious data.

Protected pages must use Vue Router.

Hiding links or buttons will not be sufficient to protect a page.

At least two pages must be exclusive to administrators.

## Tables, Filters, and Charts

At least two pages must include all of the following:

* Selectors for filtering information.
* A table.
* Charts using Chart.js.

Reusable components will be created when there is a genuine need for reuse.

## Pull Requests

Team members will not merge significant changes directly into `main`.

Each feature must be developed in a separate branch.

Example:

`feature/login`

`feature/players`

`feature/matches`

Once the feature is completed, a Pull Request will be opened.

The project architect will review the code before approving its integration.

If the code does not comply with this documentation, changes will be requested before the Pull Request is merged.
