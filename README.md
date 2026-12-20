# Multi-Environment Ticket Management

A local Docker Compose deployment of a React dashboard, two Flask backends and MongoDB. Development and production tickets are stored in separate databases.

## Project layout

```text
backend/dev/       Flask development app, Dockerfile and .env
backend/prod/      Flask production app, Dockerfile and .env
frontend/          React app, Dockerfile and nginx.conf
docker-compose.yml
Screenshots/        Deployment and test evidence
```
## Project Structure

```text
multienv-deployment-Aishani/
├── docker-compose.yml
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   ├── .env
│   │   └── templates/
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       ├── .env
│       └── templates/
├── frontend/
│   ├── public/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── Screenshots/
├── LICENSE
└── README.md
```
## Prerequisites

- Docker Desktop with Docker Compose and the Linux engine running
- Git and a terminal such as Git Bash

Tested on Windows with Docker Desktop 4.77.0, Docker Engine 29.5.3 and Compose 5.1.4.

## Quick start

Clone your submitted repository and enter its folder.

```bash
git clone https://github.com/arupchakraborty7-dot/Multi_Env_Tkt_Mgmt.git multienv-deployment-Aishani
cd multienv-deployment-Aishani
```

If the environment files are missing, create them from the project root.

```bash
printf 'MONGO_URI=mongodb://mongo:27017/dev_tickets\n' > backend/dev/.env
printf 'MONGO_URI=mongodb://mongo:27017/prod_tickets\n' > backend/prod/.env
```

Validate, build and start the services.

```bash
docker compose config --quiet
docker compose up --build -d
docker ps
```

## Access

| Service | URL |
| --- | --- |
| Dashboard | http://localhost:3000 |
| Development | http://localhost:3000/dev |
| Production | http://localhost:3000/prod |
| Development backend | http://localhost:3001 |
| Production backend | http://localhost:3002 |

The browser calls the backend ports on localhost. Both backends connect to the `mongo` service on the Compose network. A named volume retains MongoDB data. This setup assumes the browser runs on the same computer as Docker.

## Testing

Add a ticket at each backend URL, then refresh its dashboard page. The development test showed `Test1`, and production showed `ProdTest1` only. Completing `ProdTest1` moved it to Completed Tickets.

Check service logs and database connectivity.

```bash
docker compose logs --tail=30 backend-dev backend-prod
docker compose exec backend-dev python -c 'from app import mongo; print(mongo.db.command("ping")["ok"])'
docker compose exec backend-prod python -c 'from app import mongo; print(mongo.db.command("ping")["ok"])'
```

Both database checks returned `1.0`. To stop the services, run `docker compose down`.

## Troubleshooting

- **Frontend build: missing `ajv/dist/compile/codegen`.** AJV 8 was added to `frontend/package.json`, then the images were rebuilt with `docker compose up --build -d`. The build succeeded.
- **Production worker timeout.** Gunicorn logged one timeout before reading a request URL, then started a replacement worker. Later ticket requests returned `200`. The underlying cause was not confirmed.
- **Empty dashboard.** Check the backend logs and database pings above, then add a ticket through the matching backend page.

## Screenshots

<details>
<summary>Project and configuration</summary>

![Project structure](Screenshots/01-project-structure.png)

![Project structure detail](Screenshots/02-project-structure.png)

![Development Dockerfile](Screenshots/Backend_Dev_Dockerfile.png)

![Production Dockerfile](Screenshots/Backend_Prod_Dockerfile.png)

![Frontend Dockerfile](Screenshots/Frondend_Dockerfile.png)

![Nginx configuration](Screenshots/Frontend_nginxconf.png)

![Compose configuration](Screenshots/docker_compose_file.png)

</details>

<details>
<summary>Build and connectivity</summary>

![Build error](Screenshots/Docker_Compose_Build_Error.png)

![Successful build](Screenshots/Compose_Buid_Successful.png)

![Running containers](Screenshots/Running_Containers.png)

![Successful ticket requests](Screenshots/service-logs.png)

![Database connectivity](Screenshots/database-connectivity.png)

</details>

<details>
<summary>Application tests</summary>

![Dashboard](Screenshots/URL_Dashboard.png)

![Development URL](Screenshots/DEV_URL_output.png)

![Development backend](Screenshots/dev-backend.png)

![Development frontend](Screenshots/dev-frontend.png)

![Production backend](Screenshots/prod-backend.png)

![Production frontend](Screenshots/prod-frontend.png)

![Completed production ticket](Screenshots/prod-completed.png)

</details>


