	•	Tools list: React, Firebase, Node/Flask, Tailwind, etc.
	•	Why chosen (team expertise, reliability)
	•	Architecture layers (UI → logic → API façade)
	•	Alternatives considered
	•	Tool contribution log
	•	Diagram of tool interactions or CI/CD automation example

### Table of Technologies and Tools

| Category | Tool / Library | Purpose |
|-----------|----------------|----------|
| **Frontend** | React (^19.1.1) | Core JavaScript library used for building the web client (components, state management, rendering). |
|  | React Router DOM (^6.30.1) | Enables navigation and routing between different pages. |
|  | Axios (^1.12.2) | Handles HTTP requests to communicate with the backend. |
|  | React Select (^5.10.2) | Dropdown and multi-select components for forms. |
|  | React Datepicker (^8.7.0) | Date input component for scheduling and form entries. |
|  | Lucide React (^0.545.0) | Icon library used across the dashboard and navigation bar. |
|  | React Icons (^5.5.0) | Additional icon set (Font Awesome) for general UI elements. |
|  | React Confetti (^6.4.0) | Simple confetti animation used in success screens. |
|  | @react-google-maps/api (^2.20.7) | React wrapper for Google Maps JavaScript API. |
|  | use-places-autocomplete (^4.0.1) | Adds address and place autocomplete using Google Places API. |
|  | STOMP.js (^7.2.1) | WebSocket client for real-time notifications using STOMP protocol. |
|  | SockJS Client (^1.6.1) | WebSocket fallback transport used with STOMP. |
|  | Jest (^27.5.1) | JavaScript test runner used for unit testing. |
|  | React Testing Library (^16.3.0) | Testing utilities for React components. |
| **Backend** | Spring Boot (3.5.6) | Main backend framework providing REST APIs, scheduling, and security. |
|  | Spring Data JPA | ORM (Hibernate) for database access and management. |
|  | Spring Security + JWT (io.jsonwebtoken 0.11.5) | Authentication and authorization using JSON Web Tokens. |
|  | Spring WebSocket + STOMP | Provides backend support for real-time messaging. |
|  | Spring Validation | Validates user input and API request payloads. |
|  | Flyway (core + PostgreSQL) | Manages and applies database migrations. |
|  | Micrometer Core + Prometheus Registry | Collects and exposes backend metrics. |
|  | Logback + Logstash Encoder (v7.4) | Logging framework for structured and formatted logs. |
|  | Lombok (1.18.42) | Reduces Java boilerplate with annotations like `@Data`, `@Getter`, etc. |
|  | Maven | Dependency management and build automation for the backend. |
| **Database** | PostgreSQL (image: postgres:15) | Primary relational database used for persistent storage. |
|  | H2 Database | In-memory database used for unit and integration tests. |
| **DevOps & Deployment** | Docker / Docker Compose (v3.8) | Containerization and orchestration for backend, frontend, and database. |
|  | Nginx (alpine) | Serves the production build of the React frontend. |
|  | GitHub Actions | Continuous Integration (CI) pipeline for testing and deployment. |
| **Monitoring** | Prometheus (prom/prometheus) | Monitors backend metrics via Spring Boot Actuator endpoints. |
|  | Grafana (grafana/grafana) | Displays visual dashboards for Prometheus metrics. |
| **External APIs** | Google Maps JavaScript API | Provides map rendering and geocoding. |
|  | Google Places API | Adds address autocomplete for donor and receiver forms. |
| **Project Tools** | Git & GitHub | Version control, collaboration, and issue tracking platform. |

---

### Summary

* FoodFlow is built with a **React** frontend and a **Spring Boot** backend, supported by a **PostgreSQL** database for secure and reliable data storage.  

* The application runs inside a **Docker Compose** environment, simplifying deployment and allowing all services to run together seamlessly.  

* System performance is tracked using **Prometheus** and visualized through **Grafana**, ensuring clear monitoring and insights.  

* **Google Maps** and **Google Places APIs** are integrated to provide map visualization and address autocomplete features.  

* Real-time communication between users is powered by **WebSockets** using **STOMP** and **SockJS**, enabling instant updates and notifications.  

* The development workflow relies on **GitHub Actions** for continuous integration and testing, with **Jest**, **React Testing Library**, and **Spring Boot’s** testing framework ensuring code quality and reliability.  

---