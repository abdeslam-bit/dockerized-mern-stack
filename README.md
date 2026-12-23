# Course Goals

A containerized full-stack application for managing course goals. It uses React for the frontend, Express and MongoDB for the backend, and Docker Compose to run the services together.

## Getting Started

Requirements: Docker Engine and Docker Compose.

Create local environment files from the examples:

```bash
cp env/mongodb.env.example env/mongodb.env
cp backend/backend.env.example backend/backend.env
```

Use matching MongoDB credentials in both files, then build and start the services:

```bash
docker compose up --build
```

Open the frontend at [http://localhost:3000](http://localhost:3000). The backend API is available at [http://localhost:8080](http://localhost:8080).

Stop the services with `docker compose down`. MongoDB data and backend logs are stored in named volumes and persist after stopping. To remove the volumes and their data, run `docker compose down -v`.
