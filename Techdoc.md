# API

## oauth

### URL

`/token` - `Post`

### Purpose

This endpoint handles the generation of the temporary access/client tokens.

### Lazer Telemetry

Lazer sends a single object of the following structure within the request body:

```json
{
  "username": "Umineko",
  "password": "Test1234!",
  "grant_type": "password",
  "client_id": "5",
  "client_secret": "shh",
  "scope": "*"
}
```

### Logic

First the Backend checks if Lazer sent us a `refresh_token` in the body. If it did not, we assume Lazer is requesting a new token for the account.

Lazer did NOT send us a `refresh_token`:

We first check with the `accounts` DB to see if the user exists. If it does, we compare the password Lazer sent us with the bcrypt in our DB.

If it matches, we generate 3 values: `access_token` of length 512, `refresh_token` of length 512 and `expires_in`, a random number between 65 and 70 thousand. We insert those three values into the `active_tokens` database.

We then return a json object to Lazer with the following structure:

```json
{
  "access_token": "access_token",
  "expires_in": "expires_in",
  "refresh_token": "refresh_token",
  "token_type": "Bearer"
}
```

This concludes the token generation.

Lazer did send us a `refresh_token`:

We first check if the `refresh_token` exists in the DB. If it does we generate the same values as we would if Lazer would not have sent us one and send them to the client. In the same process we 'invalidate' the old token by deleting the DB entry.

Both the `access_token` and the `refresh_token` are unique values.

### Limitations

- This is not solved elegantly. The login tokens are saved in clear text, its generated server side, not in the db itself. This definetly requires a rewrite of the system.
- Missing new error handling

### Failure Cases

**User does not exist**

In this case, we return a status 400 as well as info what went wrong. This info is not displayed in Lazer, I have yet to understand how exactly Lazer digests http errors client-side.

**No auth was provided**

We simply return a status 403.

**Something else went wrong**

We simply return a status 500.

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

### Limitations

- The current account creation process uses a single table for all modes. This however is not possible, hence even when playing other modes, all of the base stats will be added onto the `osu!` data.

### Failure Cases

**User/Email already exists**

In this case, we return a status 400 as well as info what went wrong. This info is not displayed in Lazer, I have yet to understand how exactly Lazer digests http errors client-side.
