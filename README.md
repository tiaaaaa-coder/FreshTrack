# FreshTrack

FreshTrack is a pantry tracking web application created as an Altınbaş University Software Engineering graduation project. It helps users record food items and expiry dates, see which items may expire soon, and mark items as used.

## What works now

- Add pantry items with a name and expiry date.
- View saved items in expiry-date order.
- Remove an item or mark it as used.
- Choose the number of days used for expiry warnings.
- Store pantry items and usage events in PostgreSQL.

The current prototype does not yet include photo-based ingredient recognition, Spoonacular recipe suggestions, user accounts, or notifications. Those remain future work.

## Architecture

The React interface sends HTTP requests to the FastAPI backend. The backend validates pantry data and reads or writes it in PostgreSQL. The backend also records when an item is marked as used.

![FreshTrack pantry interface](freshtrack-pantry-evidence.png)

Figure 1. FreshTrack pantry interface showing saved items.

The [architecture diagram](docs/design/fresh-track-architecture.png) and its [editable diagrams.net file](docs/design/fresh-track-architecture.drawio) show the planned system architecture. Some planned components in that diagram are not implemented in the current prototype yet.

## Technology stack

Versions below are the versions recorded from the development computer; they are not a claim that every operating system has been tested.

- Python 3.13.9
- FastAPI 0.162.2
- SQLAlchemy 2.1.8
- PostgreSQL 18.6
- Node.js 26.13.0 and npm 11.20.0
- React 19.3.1 and Vite 8.3.6

Backend dependencies are pinned in backend/requirements.txt. Frontend dependencies are recorded in frontend/package-lock.json.

## Prerequisites

Install Python 3, Node.js with npm, and PostgreSQL. Start the PostgreSQL server before launching the backend.

## Installation and configuration

1. Clone the repository and enter its folder.

       git clone https://github.com/tiaaaaa-coder/FreshTrack.git
       cd FreshTrack

2. Create the PostgreSQL database. On macOS, this command may ask for the local PostgreSQL password.

       createdb -h localhost -U postgres freshtrack

   If the createdb command is not on your PATH, use the path for your PostgreSQL installation.

3. Create the backend virtual environment and install its dependencies.

       cd backend
       python3 -m venv .venv
       source .venv/bin/activate
       python -m pip install -r requirements.txt

4. Create your local environment file and edit it with your own PostgreSQL settings. Do not commit backend/.env.

       cp .env.example .env

   The example file contains placeholders only. Set DB_USER, DB_PASSWORD, DB_HOST, DB_PORT, and DB_NAME in backend/.env.

## Run the application

Start the backend in one terminal from the backend folder, with its virtual environment activated:

       python -m uvicorn main:app --reload

The API is available at http://127.0.0.1:8000. Interactive API documentation is at http://127.0.0.1:8000/docs.

In a second terminal, from the repository folder, start the frontend:

       cd frontend
       npm ci
       npm run dev

Open the local URL printed by Vite, usually http://localhost:5173.

## Verify the installation

- Open http://127.0.0.1:8000/health. The expected response is {"status":"ok"}.
- Open http://127.0.0.1:8000/docs to inspect the API.
- In the frontend, add an item with a name and expiry date, refresh the page, and confirm it remains listed.
- Try marking an item as used and removing an item.
- Frontend scripts: run npm run lint or npm run build from frontend.
- This repository does not currently include an automated backend test suite. Week 6 manual test results are documented in the project report.

## Main API endpoints

- GET /health — backend health check.
- GET /items — list pantry items.
- POST /items — add a pantry item.
- DELETE /items/{item_id} — remove an item.
- POST /items/{item_id}/use — mark an item as used.

## Repository structure

       backend/       FastAPI application and dependency list
       frontend/      React and Vite application
       docs/design/   Architecture and design documents
       report/        Graduation project report chapters
       freshtrack-pantry-evidence.png

## Known limitations and future improvements

The current prototype uses a local PostgreSQL database and has no sign-in or cloud deployment. Recipe suggestions, photo classification, and notifications are not implemented. The project can be extended with those features after the current integration and reproducibility work.

## Demo

[Watch the Fresh Track pantry demo](https://github.com/tiaaaaa-coder/FreshTrack/issues/3#issuecomment-7463099621)
## Author

Aisha Jameela Abdulkadir — Altınbaş University, Software Engineering Department
