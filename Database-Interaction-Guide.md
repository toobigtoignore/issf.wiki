## Working with database dumps

### Creating a database dump

1. Ensure that the `db` container is running and the changes you wish to make have been made to the data
2. Run `./scripts/postgres_create_dump.sh`

This will create a `dummydump.pgsql` file in your current working directory. You can do with this file whatever you wish, although the most common use of creating a database dump is to overwrite the existing testing database (`./data/postgres/dummy_database.pgsql`) with new changes.

### Loading a database dump

**Note:** At the moment, these instructions only work for loading the `dummy_database.pgsql` file.

To load a database dump, simply run `./scripts/postgres_setup.sh` while the `db` container is running.

## Interacting with the database

To simplify interaction with the database, we include a container for [pgAdmin](https://www.pgadmin.org/).

To use pgAdmin, first go to `<ip>:5050`, where `<ip>` is the IP that your docker containers are typically accessible from.

Next, click `Add New Server`. Set the name to whatver you want, and then go to the connection tab. Enter `db` in the field for Host name/address, and then click save.

Now, expand servers in the sidebar, and you should see the server you just added. You can now expand that and interact with the database server in whatever way you need.

To run a database query, you can right click on a database on the server and select `Query Tool`. This will allow you to do database queries and view the results in a nicely formatted table.

### Give a test user admin/staff permissions

By default, the testing user (`catfish`), already has staff and superuser permissions. However, if you want to grant it to another user, you can use the command below

```sql
UPDATE user_profile SET is_superuser = true, is_staff = true WHERE username = '<usernameofuser>';
```

Alternatively, to revoke admin and staff permissions, you can run the command

```sql
UPDATE user_profile SET is_superuser = false, is_staff = false WHERE username = '<usernameofuser>';
```