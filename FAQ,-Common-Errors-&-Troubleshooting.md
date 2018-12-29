`SMTPAuthenticationError at /accounts/signup/
(535, b'5.7.8 Username and Password not accepted. Learn more at\n5.7.8  https://support.google.com/mail/?p=BadCredentials m10sm2029656qtg.39 - gsmtp')`

This means you have the incorrect credentials to send things like the account verification emails.

## Docker Errors

### Cannot connect to the Docker daemon

`ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?`

`If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.`

Try running again with sudo, or ensuring that you have docker setup as a systemd service.

## Postgres Errors

### Error: connection terminated (fatal)

This type of error means usually occurs when running the `./scripts/postgres_setup.sh` script. It means that the database is either not running, or, most often, you ran the script too soon after starting up the `db` container, which is online and technically accepting connections but not really ready to perform the task you've requested.

**Solution:**
Wait a few seconds and try again.

### Give a test user admin/staff permissions

By default, the testing user (`catfish`), already has staff and superuser permissions. However, if you want to grant it to another user, you can use the command below

```sql
UPDATE user_profile SET is_superuser = true, is_staff = true WHERE id = idofuser;
```

Alternatively, to revoke admin and staff permissions, you can run the command

```sql
UPDATE user_profile SET is_superuser = false, is_staff = false WHERE id = idofuser;
```