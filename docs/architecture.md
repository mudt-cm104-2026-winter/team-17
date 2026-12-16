# Architecture

The application consists of two services managed by Docker Compose.

## Components

- Browser: accesses the application through localhost:8080.
- App container: runs our FastAPI movie and book ratings application on port 8000.
- Database container: runs PostgreSQL on port 5432.
- Named volume: db-data stores the database files so data can survive container replacement.
- Docker Hub: stores the application image at ssedaat/team-17:stage-2.

## Communication

The browser communicates with the application through HTTP. The application is intended to communicate with PostgreSQL using the service name db. Docker Compose connects both containers through a shared network.

## Architecture diagram

```mermaid
flowchart TD
    A[Browser - localhost:8080] <-->|HTTP| B[App container - FastAPI]
    B <-->|PostgreSQL - db:5432| C[Database container]
    C <--> D[Named volume - db-data]
    E[Docker Hub - stage-2 image] -->|Pull image| B
```

[Diagram source](architecture.mmd)
