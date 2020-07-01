You can create a user by:

* Logging into psql as Postgres:

```bash
psql -U postgres
```

* Then creating your user (and giving it superuser permissions):

```psql
# CREATE ROLE testjoiner LOGIN password 'secret';
# ALTER USER testjoiner WITH SUPERUSER;
```
