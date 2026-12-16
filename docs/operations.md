# Operations

## Start the stack

On the first run, create the environment file:

```bash
cp .env.example .env
```

Start the application and database:

```bash
docker compose up -d
```

Open http://localhost:8080 in your browser.

## Stop the stack

```bash
docker compose down
```

This removes the containers but keeps the named database volume.

## Check the status

```bash
docker compose ps -a
```

This shows the status of both services, including stopped containers.

## View logs

```bash
docker compose logs app
docker compose logs db
```

The logs help us identify errors in the application or database.

## Restart a service

```bash
docker compose restart app
```

This restarts only the application service.

## Database failure

When the application uses PostgreSQL, stopping the database prevents it from reading or writing ratings. The health endpoint should report that the application is unhealthy.

To start a stopped database again, run:

```bash
docker compose start db
```
