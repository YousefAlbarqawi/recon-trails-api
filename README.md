# ReconTrails API

Backend for ReconTrails, a case management tool for OSINT and recon investigations. A team opens an operation, adds the targets they are investigating, and keeps notes, tasks and discussion threads on each one. The web client is in [recon-trails-web](https://github.com/YousefAlbarqawi/recon-trails-web).

Built in 2022 and deployed on AWS Lambda behind API Gateway, with a MySQL database on RDS.

## Stack

- Node.js and Express
- MySQL through the `mysql` driver with a connection pool of 5
- bcryptjs for password hashing, jsonwebtoken for auth
- Serverless Framework and `serverless-http` to run the Express app as one Lambda function

## Data model

| Table | What it holds |
|---|---|
| `users` | Agents. Passwords are hashed with bcrypt |
| `operations` | An investigation. Has an owner, an optional password, a state and an image |
| `members` | Which users belong to which operation |
| `targets` | A person or entity being investigated |
| `relations` | Links between targets and operations |
| `notes` | Findings attached to a target |
| `tasks` | Work items inside an operation |
| `posts`, `comments` | Discussion threads inside an operation |

## How a request works

All routes live in `routers/routes.js` and each one hands off to a function in `models/`. The models hold the SQL and write the response themselves, so there is no separate controller or service layer.

Auth is a JWT signed on login with a 24 hour expiry. The client sends it back as `Token` in the request body, and each model function runs `jwt.verify` to get the user id. Every query uses `?` placeholders, so user input never gets concatenated into SQL. Listing operations joins `operations` with `members` so a user only sees operations they belong to.

When someone creates an operation, `AddOperation` inserts it and then adds the creator as its first member.

## Deployment

`serverless.yml` defines one function, `ReconTrails`, wired to `ANY /` and `ANY /{proxy+}` on API Gateway. Express does all the routing inside the Lambda. `npm run deploy` runs `serverless deploy` to `us-east-2`.

## Running locally

```bash
npm install
# create .env with DB_HOST, DB_HOST_PORT, DB_USER, DB_PASS, DB_NAME, PORT, SECRET
npm start
```

## What i would change today

- Move credentials out of the repo and into AWS Secrets Manager or SSM, and rotate them.
- Send the JWT in an `Authorization` header and check it once in middleware instead of in every model function.
- Use proper status codes. Errors currently return 200 with an `ErrorMessage` field.
- Check membership before reading or changing an operation by id. Right now some endpoints trust any valid id.
- Move to the `mysql2` promise API. The current code `await`s callback style queries, which does nothing.
- Use full UUIDs. `Generate_Id` cuts them to 10 characters.
