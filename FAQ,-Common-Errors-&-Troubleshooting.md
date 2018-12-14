SMTPAuthenticationError at /accounts/signup/
(535, b'5.7.8 Username and Password not accepted. Learn more at\n5.7.8  https://support.google.com/mail/?p=BadCredentials m10sm2029656qtg.39 - gsmtp')

This means you have the incorrect credentials to send things like the account verification 

## Postgres Errors

### Error: connection terminated (fatal)
This type of error means usually occurs when running the `./scripts/postgres_setup.sh` script. It means that the database is either not running, or, most often, you ran the script too soon after starting up the `db` container, which is online and technically accepting connections but not really ready to perform the task you've requested.

**Solution:**
Wait a few seconds and try again.