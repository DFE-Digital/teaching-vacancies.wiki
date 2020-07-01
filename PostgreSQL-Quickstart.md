You can create a user by:

* Logging into psql as Postgres:

```bash
psql -U postgres
```

* Then creating your user (and giving it superuser permissions, unless you are in a production environment):

```psql
# CREATE ROLE testjoiner LOGIN password 'secret';
# ALTER USER testjoiner WITH SUPERUSER;
```
