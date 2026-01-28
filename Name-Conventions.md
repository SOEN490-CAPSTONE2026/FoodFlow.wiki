We follow these naming conventions based on the technology stack being used:

## Java (Backend - Spring Boot)
- Classes: PascalCase
- Methods: camelCase
- Constants: ALL_CAPS_WITH_UNDERSCRORES
- Packages: lowercase

Reference: https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html

## JavaScript (Frontend - React)
- Components: PascalCase
- Functions, hooks, and variables: camelCase
- Constants: ALL_CAPS_WITH_UNDERSCORES

Reference: https://github.com/airbnb/javascript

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