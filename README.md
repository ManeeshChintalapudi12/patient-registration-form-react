# Patient Registration Form (React)

The React frontend of the **Patient Registration System**, a full-stack healthcare intake application built by **Maneesh Chintalapudi**. This app renders the patient registration form and submits it to the companion ASP.NET Core API,
[PatientRegistrationService](https://github.com/ManeeshChintalapudi12/PatientRegistrationService).

In the deployed setup this frontend runs on **Azure Static Web Apps** and posts to the API hosted on **Azure App Service** (`https://mc-patient-registration-service.azurewebsites.net/api/Patient/Register`).

![Patient Registration System architecture](docs/architecture.svg)

## Features

- **Full registration form** built with Material UI: name, gender, date of birth, marital status, insurance, phone, address (street, city, state, ZIP, country), and medical-history checkboxes.
- **Inline submission feedback** — a success message after a registration goes through, and a readable error message when it doesn't, instead of failing silently in the console.
- **Single-submit guarantee** — the form's `onSubmit` is the only submit path, so one click sends exactly one request (a previous double-submit bug is covered by a regression test).
- **Non-2xx responses are treated as failures**, so server errors surface to the user rather than looking like success.

## Architecture

```mermaid
flowchart LR
    User[Patient / front-desk staff] --> UI[React registration form - this repo]
    UI -->|POST /api/Patient/Register - JSON| API[ASP.NET Core Web API]
    API -->|Add / FindAsync| EF[EF Core 9 - ApplicationDbContext]
    EF -->|SaveChangesAsync| DB[(SQL Server - Patients)]
    API -->|200 OK / patient record| UI
```

### How it talks to the API

- The form state is held in React state (`src/App.js`), one field per input.
- On submit, the app builds a patient object and sends it with `fetch` as JSON to `POST /api/Patient/Register` on the API.
- The API's CORS policy (`AllowReactApp`) allows this app's origins: `http://localhost:3000` for local development and the Azure Static Web App origin in production.
- The response status decides the UI outcome: `response.ok` shows the success message; anything else shows the error message.

## Tech stack

- React 19 with Create React App (react-scripts 5)
- Material UI 7 (`@mui/material`, Emotion)
- Jest + React Testing Library for tests

## Run locally

Prerequisites: Node.js and npm. The API must be reachable — either run
[PatientRegistrationService](https://github.com/ManeeshChintalapudi12/PatientRegistrationService)
locally or use the deployed Azure API (the endpoint URL is set in `src/App.js`).

```bash
npm install
npm start        # http://localhost:3000
```

## Tests

```bash
npm test
```

The suite (3 tests, all passing) renders the form with React Testing Library, mocks `fetch`, and verifies: the form renders, a filled form posts exactly once to the Register endpoint and shows the success message, and a failed (500) response shows the error message.

## Build and deployment

```bash
npm run build
```

GitHub Actions deploys the production build to **Azure Static Web Apps** on pushes to `main` (see `.github/workflows/azure-static-web-apps-witty-meadow-0afc0f710.yml`).

## Project structure

```text
src/App.js        Registration form, submission logic, inline status
src/App.test.js   Form tests (render, single submit + success, failure path)
src/index.js      App entry point
public/           Static assets and index.html
docs/             Architecture diagram (SVG + PNG)
```
