# API

## postUsers

### URL

`/` - `Post`

### Purpose

This endpoint handles the registration process of a new user.

### Lazer Telemetry

Lazer sends a single object of the following structure within the request body:

```json
{
  "user": {
    "username": "Umineko",
    "user_email": "umineko@hikaru.pw",
    "password": "Test1234!"
  }
}
```

### Logic

The script first generates a bcrypt salt with a work factor of 10. This salt is then passed to the hashing function, which generates the final bcrypt from the password and the salt.

Now `username`, `email` and `password` are written to the `accounts` table of the database, after which, if successful, the account is immediately requested from the database again to attain the `user_id`.

Finally, the `username`, `user_id` and `join_date` are written into the `users` table which contains most of the user stats. The remaining required values are filled by the database as defaults.

### Failure Cases

**User/Email already exists**

In this case, we return a status 400 as well as info what went wrong. This info is not displayed in Lazer, I have yet to understand how exactly Lazer digests http errors client-side.
