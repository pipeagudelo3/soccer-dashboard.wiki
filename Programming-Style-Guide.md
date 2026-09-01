---

## 1. Sources of Truth

All implementations must remain consistent with:

1. The approved UML class diagram.
2. The Programming Style Guide.
3. The current project architecture.
4. The approved tasks in GitHub Projects.

The UML class diagram is the source of truth for:

- Domain entities.
- Property names.
- Property types.
- Entity relationships.
- CRUD responsibilities.

If a task requires an entity or property that is not present in the UML diagram, implementation must stop until the team formally reviews and updates the model.

---

## 2. Approved Domain Model

The application will persist exactly four domain entities:

```text
User
Team
Player
MatchStats
```

The following are calculated pages or presentations and must not be persisted as separate entities:

```text
General Dashboard
Statistics
Team Comparison
```

Entities such as the following must not be introduced unless the UML diagram is formally updated:

```text
Competition
Configuration
Season
Standings
Statistics
Match
```

Properties such as the following must not be added to an entity unless the UML diagram is updated:

```text
coach
city
competition
isActive
matchStatus
referee
season
```

---

## 3. Canonical Entity Contracts

### 3.1 User

User must contain exactly the approved properties:

| Property | Type |
| --- | --- |
| `id` | `string` |
| `name` | `string` |
| `email` | `string` |
| `password` | `string` |
| `role` | `string` |
| `createdAt` | `datetime` |
| `updatedAt` | `datetime` |

### 3.2 Team

Team must contain exactly the approved properties:

| Property | Type |
| --- | --- |
| `id` | `string` |
| `name` | `string` |
| `logoURL` | `string` |
| `country` | `string` |
| `stadium` | `string` |
| `foundedDate` | `date` |
| `createdAt` | `datetime` |
| `updatedAt` | `datetime` |

### 3.3 Player

Player must contain exactly the approved properties:

| Property | Type |
| --- | --- |
| `id` | `string` |
| `name` | `string` |
| `imageURL` | `string` |
| `position` | `string` |
| `dateOfBirth` | `date` |
| `nationality` | `string` |
| `height` | `int` |
| `weight` | `int` |
| `jerseyNumber` | `int` |
| `status` | `string` |
| `team` | `Team`, nullable |
| `matchesPlayed` | `int` |
| `minutesPlayed` | `int` |
| `goals` | `int` |
| `assists` | `int` |
| `yellowCards` | `int` |
| `redCards` | `int` |
| `foulsCommitted` | `int` |
| `foulsSuffered` | `int` |
| `passes` | `int` |
| `keyPasses` | `int` |
| `shots` | `int` |
| `shotsOnTarget` | `int` |
| `tackles` | `int` |
| `interceptions` | `int` |
| `dribbles` | `int` |
| `dribblesSuccess` | `int` |
| `duelsWon` | `int` |
| `duelsLost` | `int` |
| `createdAt` | `datetime` |
| `updatedAt` | `datetime` |

### 3.4 MatchStats

MatchStats must contain exactly the approved properties:

| Property | Type |
| --- | --- |
| `id` | `string` |
| `date` | `date` |
| `homeTeam` | `Team` |
| `awayTeam` | `Team` |
| `goalsHomeTeam` | `int` |
| `goalsAwayTeam` | `int` |
| `stadium` | `string` |
| `attendance` | `int` |
| `createdAt` | `datetime` |
| `updatedAt` | `datetime` |

---

## 4. Type Mapping Rules

The UML types must be implemented as follows:

| UML type | TypeScript | LocalStorage representation |
| --- | --- | --- |
| `string` | `string` | JSON string |
| `int` | `number` | JSON number |
| `date` | `string` | ISO date: `YYYY-MM-DD` |
| `datetime` | `string` | ISO 8601 datetime |
| Nullable relationship | `Type \| null` | Object or `null` |

All entity identifiers must use `string`.

Correct:

```ts
static getUserById(id: string): UserInterface | undefined {
  return useUserStore().users.find((user) => user.id === id);
}
```

Incorrect:

```ts
static getUserById(id: number): UserInterface | undefined {
  // ...
}
```

Values defined as `int` must be represented as `number` and validated with `Number.isInteger()` when they enter the application.

---

## 5. Relationship Rules

### 5.1 Team and Player

- One Team can have zero or many Players.
- One Player can belong to zero or one Team.
- `Player.team` must allow `null`.
- A Player must not reference a Team that does not exist.

### 5.2 Team and MatchStats

- Each MatchStats record must reference one existing home Team.
- Each MatchStats record must reference one existing away Team.
- The home Team and away Team must be different.
- One Team can participate in zero or many MatchStats records.

### 5.3 Referential integrity

Before deleting a Team, the application must verify whether the Team is referenced by:

- A Player.
- A MatchStats record as home Team.
- A MatchStats record as away Team.

The application must not leave invalid relationships after create, update, or delete operations.

---

## 6. CRUD, Getters, and Setters

The UML diagram assigns CRUD, getter, and setter responsibilities to the domain classes. In the project architecture, those responsibilities must be implemented through services and Pinia stores.

| UML responsibility | Project implementation |
| --- | --- |
| Create | Service method and store action |
| Read | Service method and store getter |
| Update | Service method and store action |
| Delete | Service method and store action |
| Getters | Typed service/store access or computed values |
| Setters | Validated service/store updates |

Interfaces define the entity contracts. Views must not implement CRUD or persistence directly.

---

## 7. General Programming Rules

1. All application logic must use TypeScript.
2. The use of `any` must be avoided.
3. Composition API must be used.
4. Views and components must be Single File Components.
5. Every Vue view and component with logic must use `<script setup lang="ts">`.
6. All files must respect the Prettier configuration.
7. Existing logic must not be duplicated.
8. Every file must have a clear responsibility.
9. The Single Responsibility Principle must be applied when reasonable.
10. Views must not access LocalStorage directly.
11. New libraries must not be introduced without team approval.
12. The architecture must not be modified without team approval.
13. The UML model must not be modified implicitly through code.
14. Unapproved entities or properties must not be introduced.
15. A `push` must not be performed with compilation errors.
16. Every development task must exist in GitHub Projects before implementation begins.

---

## 8. View Rules

Views must be stored in:

```text
src/views/
```

Every navigable page must be represented by a view.

Every view must:

- Be a `.vue` Single File Component.
- Use Composition API.
- Use `<script setup lang="ts">`.
- Have a filename ending in `View`.
- Focus on presentation and user interaction.
- Delegate querying and modification to services or stores.
- Avoid direct LocalStorage access.
- Avoid unnecessary direct DOM manipulation.
- Avoid implementing reusable domain calculations directly when they belong in a service.

Incorrect:

```ts
localStorage.setItem('players', JSON.stringify(players));
```

Persistence must be handled through Pinia and the centralized LocalStorage configuration.

---

## 9. Component Rules

Reusable components must be stored in:

```text
src/components/
```

A component should be created when:

- A structure is used in multiple views.
- Visual behavior can be reused.
- A section has a clearly independent visual responsibility.
- Extraction reduces real duplication.

Components must:

- Receive data through typed props.
- Communicate with parent components through typed events when appropriate.
- Avoid modifying unrelated global state directly.
- Avoid containing persistence logic.

The project must contain at least two genuinely reusable components.

Recommended candidates:

```text
DataTable.vue
ChartCard.vue
FilterSelect.vue
```

Components must not be created only to divide files without a clear responsibility.

---

## 10. Route Rules

All routes must be defined using Vue Router in:

```text
src/router/index.ts
```

Every route must define:

- `path`.
- `name`.
- `component`.
- `meta.title`.

Authenticated routes must define:

```ts
requiresAuth: true
```

Administrator-only routes must also define:

```ts
requiresAdmin: true
```

Use `<RouterLink />` for internal navigation. Use HTML anchor elements only for external websites.

---

## 11. Approved Pages and Routes

The initial application will contain 10 functional pages.

| Page | Route | Access | Domain source |
| --- | --- | --- | --- |
| Home | `/` | Public | Presentation |
| Login | `/login` | Public | User |
| General Dashboard | `/dashboard` | Authenticated | User, Team, Player, MatchStats |
| Teams | `/teams` | Authenticated | Team |
| Players | `/players` | Authenticated | Player and Team |
| MatchStats | `/matches` | Authenticated | MatchStats and Team |
| Statistics | `/statistics` | Authenticated | Derived from Player and MatchStats |
| Team Comparison | `/team-comparison` | Authenticated | Derived from Team, Player, and MatchStats |
| Admin User Management | `/admin/users` | Administrator | User CRUD |
| Admin MatchStats Management | `/admin/match-stats` | Administrator | MatchStats CRUD |

The application must contain a minimum of 7 pages and a maximum of 14 pages.

Pages must not be created only to reach the minimum requirement. Every page must provide real functionality and must be implementable from the approved UML model.

---

## 12. Authentication and Authorization Rules

The application will use fictional User records initialized by the User seeder and stored in the application state.

Authentication must be managed through:

```text
AuthService.ts
authstore.ts
```

Authentication must use the canonical User properties:

```text
email
password
role
```

The `role` property determines whether the authenticated User is an administrator.

Authorization must be enforced through a global Vue Router navigation guard.

Hiding a link or button is not sufficient. Unauthorized users must be prevented from accessing restricted pages through direct URLs.

Administrator-only routes:

```text
/admin/users
/admin/match-stats
```

User passwords:

- Must only be fictional credentials used for this educational project.
- Must not be displayed in tables.
- Must not be written to logs.
- Must not represent real credentials.
- Must never be included in screenshots or public documentation.

---

## 13. Service Rules

Services must be stored in:

```text
src/services/
```

Required services:

```text
AuthService.ts
UserService.ts
TeamService.ts
PlayerService.ts
MatchStatsService.ts
```

Services must handle:

- Queries.
- Entity creation.
- Entity updates.
- Entity deletion.
- Business validation.
- Relationship validation.
- Reusable calculations.
- Controlled access to stores.

Relevant business validations include:

- Unique User email.
- Accepted User role.
- Existing referenced Teams.
- Different home Team and away Team.
- Valid dates and datetimes.
- Integer and non-negative statistical values.
- Team referential integrity.
- Protection against deleting or demoting the last administrator.

Views must not know the internal details of persistence when that responsibility can be delegated to a service.

---

## 14. Store Rules

Global state must be managed with Pinia.

Stores must be stored in:

```text
src/stores/
```

Required stores:

```text
authstore.ts
userstore.ts
teamstore.ts
playerstore.ts
matchstatsstore.ts
```

Each store must manage one specific responsibility. A single store containing the entire application must not be created.

Stores should primarily contain:

- State.
- State-specific getters.
- State-specific actions.
- Entity-specific CRUD operations.

There must not be a `productstore.ts` because Product is not part of the approved domain model.

---

## 15. LocalStorage Rules

During the first project stage, LocalStorage will act as the application database.

Pinia state must remain synchronized with LocalStorage through centralized persistence logic.

Use one clearly defined main key:

```text
piniaState
```

When the application starts:

1. Search for existing state in LocalStorage.
2. If state exists, validate and restore it into Pinia.
3. If state does not exist, execute the seeders.
4. Save the seeded state in LocalStorage.
5. Synchronize later state changes automatically.

Views must not call:

```ts
localStorage.getItem();
localStorage.setItem();
localStorage.removeItem();
```

unless the operation belongs to the centralized persistence configuration.

Only approved domain data and the required authentication session state may be persisted.

---

## 16. Seeder Rules

Initial fictional data must remain separate from views and services.

Required seeders:

```text
src/stores/userseeder.ts
src/stores/teamseeder.ts
src/stores/playerseeder.ts
src/stores/matchstatsseeder.ts
```

There must not be a `productseeder.ts` because Product is not part of the UML model.

Seeders must:

- Use only approved entities and properties.
- Use unique string identifiers.
- Use valid ISO dates and datetimes.
- Create valid Team and Player relationships.
- Create valid home Team and away Team relationships.
- Provide enough information to test all views.
- Run only when initial LocalStorage data does not exist.
- Never overwrite existing user data after a reload.

---

## 17. Form and Validation Rules

Forms must use Vue reactive functionality.

Prefer:

```vue
<input v-model="name" />
```

For numeric values:

```vue
<input v-model.number="goals" type="number" />
```

Views must construct the appropriate DTO and send it to the corresponding service.

Create forms must not request generated properties:

```text
id
createdAt
updatedAt
```

Forms must apply all relevant validation rules, including:

- Required fields.
- Valid email format.
- Unique User email.
- Valid and accepted role.
- Valid ISO date.
- Non-negative integer values.
- Valid Team relationships.
- Different home Team and away Team.

---

## 18. Filter Rules

At least two application pages must contain selectors that filter information reactively.

The approved filtering pages are:

```text
PlayersView.vue
MatchStatsView.vue
```

Filters must:

- Use reactive data.
- Update results without reloading the page.
- Keep the original collection separate from filtered results.
- Avoid changing the original source data.
- Avoid duplicating filtering logic when it can be reused.
- Use only fields available in the UML model.

Player filters may use:

```text
team
position
nationality
status
```

MatchStats filters may use:

```text
homeTeam
awayTeam
date
stadium
```

The approved filtering pages must also contain a table and one or more Chart.js visualizations.

---

## 19. Table Rules

Tables must be used for structured information.

When multiple views require similar table behavior, a reusable component should be created:

```text
src/components/DataTable.vue
```

Tables must:

- Receive properly typed data.
- Use stable string identifiers as keys.
- Display clear headings.
- Handle empty results.
- Remain usable on smaller screens.
- Avoid displaying sensitive information.

User tables must never display passwords.

---

## 20. Chart and Statistics Rules

Chart.js is mandatory.

Charts must represent useful information and must not be used only as decoration.

If multiple charts share structure or behavior, create a reusable component:

```text
src/components/ChartCard.vue
```

Player statistics may be derived from:

- Matches played.
- Minutes played.
- Goals.
- Assists.
- Cards.
- Fouls.
- Passes.
- Key passes.
- Shots.
- Tackles.
- Interceptions.
- Dribbles.
- Duels.

Team and match statistics may be derived from MatchStats:

- Goals by Team.
- Home, draw, and away result distribution.
- Goals over time.
- Attendance by match.
- Matches played by Team.
- Wins, draws, and losses.
- Goals for and goals against.

Every displayed statistic must be traceable to Player or MatchStats data.

A separate Statistics entity must not be created or persisted.

---

## 21. Administrator CRUD Rules

The project must contain at least two administrator-only pages.

### Admin User Management

Route:

```text
/admin/users
```

This page must implement CRUD for the canonical User model through UserService and the User store.

It must:

- Validate email uniqueness.
- Validate role values.
- Avoid displaying passwords.
- Prevent deletion or demotion of the last administrator.
- Avoid adding `isActive` or permission properties not present in the UML model.

### Admin MatchStats Management

Route:

```text
/admin/match-stats
```

This page must implement CRUD for the canonical MatchStats model through MatchStatsService and the MatchStats store.

It must:

- Select existing Teams.
- Require different home and away Teams.
- Validate non-negative integer goals and attendance.
- Validate date and stadium.
- Persist changes through Pinia.
- Avoid adding competition, season, match status, or referee fields.

---

## 22. Visual Library Rules

The project must use at least two JavaScript libraries related to visual elements.

The first library is mandatory:

```text
Chart.js
```

The second library must be selected by the team according to a real project requirement.

Before adding it, verify that:

- It provides functionality that will actually be used.
- It is compatible with Vue 3.
- It does not unnecessarily duplicate existing functionality.
- The team understands its use.
- Its installation is approved and registered.

---

## 23. Environment Variable Rules

Environment-dependent configuration must use environment variables.

Example:

```env
VITE_APP_NAME=FootballDashboard
```

Access variables through:

```ts
import.meta.env.VITE_APP_NAME
```

The repository must never contain:

- Real passwords.
- Private tokens.
- Private API keys.
- Production secrets.
- Real user credentials.

An API URL must not be introduced unless an external integration has actually been approved.

---

## 24. GitHub Projects Rules

GitHub Projects is the official tool for managing team work.

Every development task must be registered before implementation begins.

Each task must contain:

- A clear title.
- A complete description.
- An assignee.
- A status.
- A priority.
- An area.
- A work type.
- Acceptance criteria.
- A relationship to the feature being implemented.

Workflow states:

```text
Backlog
Todo
In Progress
In Review
Done
```

### Backlog

Work has been identified but has not yet been approved or prioritized.

### Todo

Work has been approved and is ready to begin.

### In Progress

A team member is actively implementing the task.

### In Review

Implementation is complete and awaiting review.

### Done

The task has been implemented, reviewed, tested, and confirmed to comply with project rules.

New repository issues must be automatically added to GitHub Projects with `Backlog` as their initial status.

---

## 25. Before Starting a Task

Before programming begins, the team member must:

1. Find the task in GitHub Projects.
2. Confirm that it is consistent with the UML diagram.
3. Confirm that it is approved for development.
4. Assign themselves as responsible.
5. Change the status to `In Progress`.
6. Review the Programming Style Guide and Programming Rules.
7. Identify the files that will be modified.
8. Check whether reusable components, services, stores, or functions exist.
9. Identify the affected UML entities and relationships.
10. Confirm that no unapproved property or entity is required.

If the task contradicts the UML diagram, implementation must stop until the model is reviewed.

---

## 26. Before a Push

Before performing a `push`, verify that:

- The project runs correctly.
- There are no TypeScript compilation errors.
- There are no unused imports.
- No unnecessary `any` values remain.
- Functions have correctly typed contracts.
- Existing logic has not been duplicated.
- Views delegate logic to services and stores.
- Views do not access LocalStorage directly.
- Routes are correctly declared.
- Route guards work correctly.
- Internal navigation uses `RouterLink`.
- Naming conventions are respected.
- The implementation remains consistent with the UML model.
- No unapproved entity or property has been introduced.
- Relationships remain valid.
- Restricted pages prevent direct unauthorized access.
- Data persists after reloading.
- The corresponding GitHub task has been updated.
- Files have been formatted with Prettier.

Finally, run:

```bash
npm run format
```

Then test the application again before pushing.

---

## 27. Code Review Rules

Reviewers must use the UML diagram, Programming Style Guide, and Programming Rules as objective references.

Review comments must identify the violated rule instead of relying only on personal preference.

Example:

> This change accesses LocalStorage directly from a view. According to the LocalStorage rules, persistence must be centralized through Pinia. Please move this responsibility before integration.

Example related to the UML model:

> This change adds a `competition` property to MatchStats. That property is not part of the approved UML diagram. Please remove it or request a formal model update before continuing.

A Pull Request must not be approved when it:

- Introduces compilation errors.
- Breaks an entity relationship.
- Bypasses route authorization.
- Adds unapproved properties.
- Creates an unapproved persisted entity.
- Duplicates persistence logic.
- Exposes User passwords.
- Fails the task acceptance criteria.

---

## 28. Consistency Rule

When several solutions are technically correct, prefer:

1. The solution used in the course tutorials.
2. The solution currently used by the project.
3. The solution that preserves consistency with the UML diagram.
4. The simplest solution appropriate for the project scope.

A more complex architecture must not be introduced only because it is common in larger enterprise projects.

The priority is clean, coherent, understandable, properly typed, and UML-consistent code.

---

# Minimum Feature Completion Checklist

- [ ] A corresponding task exists in GitHub Projects.
- [ ] The task has an assignee.
- [ ] The task was marked `In Progress` during development.
- [ ] The implementation is consistent with the UML diagram.
- [ ] Only User, Team, Player, and MatchStats are persisted domain entities.
- [ ] No unapproved property was introduced.
- [ ] The code uses TypeScript.
- [ ] There is no unnecessary `any`.
- [ ] All entity identifiers use `string`.
- [ ] Dates and datetimes use the agreed ISO representation.
- [ ] Integer values are validated.
- [ ] Entity relationships remain valid.
- [ ] Views, components, services, and stores respect their responsibilities.
- [ ] Routes work correctly.
- [ ] Restricted routes enforce permissions.
- [ ] Data remains after reloading.
- [ ] Seeders do not overwrite existing information.
- [ ] Reusable components do not duplicate logic.
- [ ] Statistics are derived from Player and MatchStats.
- [ ] User passwords are not exposed.
- [ ] `npm run format` was executed.
- [ ] The application was tested before the push.
- [ ] The Pull Request was reviewed.
- [ ] The task moved to `In Review` or `Done` as appropriate.
