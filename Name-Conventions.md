We follow these naming conventions based on the technology stack being used:

## Java (Backend - Spring Boot)
- Classes: PascalCase
- Methods: camelCase
- Constants: ALL_CAPS_WITH_UNDERSCRORES
- Packages: lowercase

Reference: https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html

DTOs (Data Transfer Objects):

Request DTOs: *Request suffix (e.g., ClaimRequest, RegisterDonorRequest)
Response DTOs: *Response suffix (e.g., ClaimResponse, SurplusResponse)
Location: com.example.foodflow.model.dto package

Test Files:

- Unit test classes: `*Test.java` (e.g., `ClaimServiceTest.java`)
- Integration test classes: `*IntegrationTest.java` (e.g., `AuthIntegrationTest.java`)
- Test package structure mirrors main code structure (e.g., `src/test/java/com/example/foodflow/service/`)

Package Organization:

- Controllers: `controller/` (with specialized subpackages like `controller/admin/`)
- Services: `service/` (with subpackages for features like `service/calendar/`)
- Repositories: `repository/`
- Helper classes: `helpers/`
- Interceptors: `interceptor/`
- WebSocket handlers: `websocket/`
- Security: `security/`


## JavaScript (Frontend - React)
- Components: PascalCase
- Functions, hooks, and variables: camelCase
- Constants: ALL_CAPS_WITH_UNDERSCORES

Reference: https://github.com/airbnb/javascript

Test Files:

- Test files located in `__tests__/` directories alongside components
- Test file naming: `ComponentName.test.js` (e.g., `SurplusFormModal.test.js`)
- Mock files in `__mocks__/` directories

Component Organization:

- Feature-based folders (e.g., `components/DonorDashboard/`, `components/AdminDashboard/`)
- Shared components in `components/shared/`
- UI components in `components/ui/`
- Test files co-located with components: `ComponentName/_tests_/ComponentName.test.js`

Context & Hooks:

- Contexts: PascalCase with `Context` suffix (e.g., `AuthContext`, `TimezoneContext`)
- Custom hooks: camelCase starting with `use` prefix (e.g., `useGamification`, `useCalendarSync`)


## Branch Naming & Commit Messages

### Branch Naming
Follow this format: `name-of-branch` (should be related to the issue being worked on)

### Commit Messages Guidelines
* Reference the GitHub issue number being worked on (if there is no issue, create one).
* Include a meaningful title that describes the change in the code being worked on.

## Folder Structure Overview
FoodFlow/<br>
|---Frontend<br>
|---|src/<br>
|---|package.json<br>
|<br>
|---Backend<br>
|---|src/<br>
|---|test/<br>
|---|pom.xml<br>
|<br>
|---Monitoring<br>
|---|prometheus.yml

## ESLint & Prettier Setup
We use **ESLint** and **Prettier** to maintain code quality and consistency across all work done in the Frontend.
* **ESLint**: Analyzes the code for errors, and maintains a consistent coding style.
* **Prettier**: Formats the code to ensure a consistent look throughout the project.

### Available Scripts:
- `npm run lint         # Check for linting errors`
- `npm run lint:fix     # Automatically fix linting errors`
- `npm run format       # Format code with Prettier`
- `npm run format:fix   # Check if code is formatted correctly`
- `npm run validate     # Run both linting and format checks`

### Usage Guidelines
- Before committing: Run `npm run validate` to ensure code passes all quality checks.
- Auto-fixing issues: Use `npm run lint:fix` and `npm run format` to automatically resolve most issues.
- Editor integration: Consider installing ESLint and Prettier extensions for your IDE of choice for real-time feedback.