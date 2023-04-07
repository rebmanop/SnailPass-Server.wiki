## Recreate database
Note: after executing this command all data will be lost.<br>
Execute following command in "flask" container terminal:<br>
<code>flask --app manage:app recreate_db</code>

## Database migration
Execute following command in "flask" container terminal:<br>
<code>flask --app manage:app db migrate</code>

## Upgrade database schema
Execute following command in "flask" container terminal:<br>
<code>flask --app manage:app db upgrade</code>

## Downgrade database schema
Execute following command in "flask" container terminal:<br>
<code>flask --app manage:app db downgrade</code>
<br>
<br>
### P.S If want to run this commands outside of the container then use:<br>
For production configuration:<br>
<code>docker-compose -f docker-compose-prod.yml exec {container_name} {command} </code>

For development configuration:<br>
<code>docker-compose exec {container_name} {command}</code>


