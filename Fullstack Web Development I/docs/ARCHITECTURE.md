# Architecture — CS-465 Fullstack Web Development I (Travlr Getaways)

- **Interactive Slide Deck:** [View on Personal Site](https://uturuncuayaku.github.io/personal-gitpage-site/decks/fullstack-development.html)
- **Source:** `travlr/` (`app.js`, `app_api/`, `app_server/`, `app_admin/` — 1,383 LOC)

## MEAN Stack Dependency Map

```mermaid
graph TD
  Express["app.js (Express 4.16)"] --> SSR["app_server (Handlebars Views)"]
  Express --> API["app_api (REST Controllers)"]
  Express --> Admin["app_admin (Angular SPA at /admin)"]
  API --> JWT["express-jwt (HS256) + Passport"]
  API --> Mongoose["Mongoose Models (Trip, User)"]
  Mongoose --> Mongo["MongoDB"]
```
