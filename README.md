# GETTING STARTED
## Requirements
- Docker
## How to run this?
1. Go to folder you want to run. For example:
```bash
cd postgresql-pgadmin
```
2. Run docker compose
```bash
docker compose up -d
```

## Access the services
- **PostgreSQL Database**: Connect using the credentials in `.env` file on port `5432`
- **pgAdmin**: Access the web interface at `http://localhost:81` (or the port specified in `PGADMIN_PORT`)
  - Email: `admin@admin.com` (or as specified in `PGADMIN_DEFAULT_EMAIL`)
  - Password: `admin` (or as specified in `PGADMIN_DEFAULT_PASSWORD`)

# FAQ
## How to run multiple version of PostgreSQL?
> [!IMPORTANT]  
> Make sure your PostgreSQL version is available in PostgreSQL Docker Hub. You can check it [here](https://hub.docker.com/_/postgres).
1. Copy folder and rename
```bash
cp -r postgresql-pgadmin postgresql16-pgadmin
```
2. Go to destination folder
```bash
cd postgresql16-pgadmin
```
3. Change the `.env` file
```env
...
CONTAINER_NAME=postgresql-16
POSTGRES_VERSION=16
...
```
4. Run docker compose
```bash
docker compose up -d
```

## How to connect to PostgreSQL from pgAdmin?
1. Open pgAdmin in your browser
2. Login with the credentials from `.env`
3. Add a new server with these settings:
   - **Host**: `postgresql-latest-postgresql` (or your container name)
   - **Port**: `5432`
   - **Database**: `postgres` (or as specified in `POSTGRES_DB`)
   - **Username**: `postgres` (or as specified in `POSTGRES_USER`)
   - **Password**: `postgres` (or as specified in `POSTGRES_PASSWORD`)
