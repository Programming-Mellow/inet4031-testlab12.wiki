## Read and Understand docker-compose.yml

Open `docker-compose.yml`. This file is already complete, you do not need to edit it. Read through it carefully before moving on.

As you read, verify that you understand how each piece works:

1. Each service has either an `image` (db) or a `build` context (app, web)
2. All three services are on the shared named network (`app-network`)
3. Dependencies are declared using `condition: service_healthy` so services wait for the one below them to be fully ready, not just running:
   - `db` must be healthy before `app` starts
   - `app` must be healthy before `web` starts
4. The `db` service uses a named volume (`db-data`) to persist `/var/lib/mysql`
5. The `web` service maps port 80 on your VM to port 80 in the container
6. Environment variables are passed to each service from your `.env` file

For the `db` service, the environment variables MariaDB uses are:

```
MARIADB_ROOT_PASSWORD, MARIADB_DATABASE, MARIADB_USER, MARIADB_PASSWORD
```

For the `app` service, the variables Flask reads (from `app.py`) are:

```
DB_HOST, DB_NAME, DB_USER, DB_PASSWORD
```

> **Note:** `DB_HOST` is set to `db`, the service name, not an IP address. Docker's internal DNS resolves service names automatically within the shared network.

> **Questions to research, write down your answers in your group's doc:**
> - What is the difference between `docker compose down` and `docker compose down -v`? When would you use each one?
> - Why does the `db` service need a healthcheck, but the `web` service does not? What does Apache do if Flask is not ready yet? What does Flask do if MariaDB is not ready yet?