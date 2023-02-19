You can deploy *SnailPass-Server* using Docker containers on Windows, macOS, and Linux distributions. Use the provided terminal commands to get started. 

### Requirements

- [Docker](https://www.docker.com/community-edition#/download)
- [Docker Compose](https://docs.docker.com/compose/install/) (already included with some Docker installations)


### Development configuration
Uses Flask's development server and SQLite database which recreates every time container is started. 

```
docker-compose build
docker-compose run -d
```

### Production configuration
Uses uWSGI server, postgres database and nginx as reverse proxy.
```
docker-compose -f docker-compose-prod.yml build
docker-compose -f docker-compose-prod.yml up -d
docker-compose -f docker-compose-prod.yml exec api python manage.py recreate_db 
```
**NOTE:** Execute last command only if you starting container for the first time or if you want to **CLEAR** production database.<br>
Production config also requires `.env` file with sensitive info in the project directory. File template: 
```
PROD_POSTGRES_USER=username
PROD_POSTGRES_PASSWORD=userpassword
PROD_POSTGRES_DB=databasename
SNAILPASS_DATABASE_URI=postgresql://username:userpassword@postgres/databasename
SNAILPASS_SECRET_KEY=secretkey
```