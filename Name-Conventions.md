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